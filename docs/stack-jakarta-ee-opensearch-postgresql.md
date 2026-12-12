# Jakarta EE + OpenSearch + PostgreSQL sur un cloud souverain

Le socle de nombreuses applications métier : un serveur Jakarta EE, PostgreSQL pour les transactions, un moteur de recherche pour le plein texte et les journaux. bige-ops pose ce trio sur Outscale ou OVHcloud en multi-VM, avec une VM de recherche dédiée et son volume BSU.

**En bref.** Topologie multi-vm : VM app tinav6.c8r16p2 (serveur Jakarta EE) derrière un LBU, PostgreSQL 17 sur VM privée tinav6.c4r16p2, OpenSearch sur VM privée dédiée tinav6.c4r16p2 avec 200 GiB de BSU, backups OOS, NAT.

## Sur un cloud souverain français

Cet exemple est chiffré sur **Outscale**. bige-ops compose la même stack pour **OVHcloud**, en bêta ; **Scaleway** est à venir. Trois opérateurs français : tu choisis le tien au moment de déployer. [Comparer les trois clouds](https://bige.dev/pourquoi-outscale.html)

### Outscale, le cloud de cet exemple

- **Des bases rapides et stables** : Les volumes io1 garantissent jusqu’à 13 000 IOPS par volume : tes requêtes gardent des temps de réponse réguliers, même sous charge. [Volumes](https://docs.outscale.com/en/userguide/About-Volumes.html)
- **Un réseau privé et des sauvegardes sûres** : Tes bases restent dans le réseau privé de ton projet, jamais exposées à Internet. Les sauvegardes partent vers l’Object Storage, compatible S3 et répliqué entre plusieurs zones.
- **Prêt pour les clients exigeants** : Régions qualifiées SecNumCloud 3.2 pour le secteur public, certification HDS pour la santé. [Comparer les clouds](pourquoi-outscale.html) · [SecNumCloud 3.2](https://www.3ds.com/newsroom/press-releases/outscale-first-cloud-qualified-secnumcloud-32)

### OVHcloud, en bêta

- **La même architecture** : instances Public Cloud, réseau privé avec passerelle, Load Balancer, Object Storage compatible S3 ou Managed Kubernetes. La recette sur un compte réel reste à faire.
- **Une estimation sur la grille publique** : bige-ops chiffre la simulation sur le catalogue Public Cloud d’OVHcloud, ligne par ligne.
- **Prêt pour les clients exigeants** : instances Public Cloud, Managed Kubernetes et Object Storage certifiés HDS ; Bare Metal Pod qualifié SecNumCloud 3.2. [Certification HDS](https://docs.ovhcloud.com/fr/guides/account-and-service-management/account-information/hds-certification)

### Scaleway, à venir

- **Les mêmes briques** : Instances, Block Storage, Load Balancer, Object Storage compatible S3 et Kubernetes Kapsule.
- **Une intégration à venir** : la simulation et le test en local fonctionnent déjà sans cloud ; le déploiement et l’estimation Scaleway arriveront avec l’intégration.
- **Prêt pour les clients exigeants** : certifié HDS, qualification SecNumCloud en cours. [SecNumCloud chez Scaleway](https://www.scaleway.com/fr/security-and-compliance/secnumcloud/)

## Architecture

VM app tinav6.c8r16p2 (serveur Jakarta EE) derrière LBU ; PostgreSQL 17 (tinav6.c4r16p2, io1) privé ; OpenSearch sur VM privée dédiée tinav6.c4r16p2 + BSU gp2 200 GiB ; OOS backups ; NAT.

## Exemple : ce que la simulation contient

| Ligne bige-ops | Ce que c’est |
| --- | --- |
| LBU erp-web | entrée publique |
| VM erp-opensearch — tinav6.c4r16p2 | OpenSearch (VM privée dédiée) |
| Volume erp-opensearch-data — 200 GiB | index OpenSearch (BSU gp2) |
| OOS erp-backups — 100 GiB | sauvegardes PostgreSQL (100 GiB) |
| VM erp-app — tinav6.c8r16p2 | serveur Jakarta EE |
| VM erp-postgres — tinav6.c4r16p2 | PostgreSQL 17, disque io1 |
| NAT gateway | sortie du subnet privé |
| EIP VM erp-app (attachée) | IP publique de la VM app |
| EIP NAT (attachée supplémentaire) | IP publique du NAT |

L’estimation, ligne par ligne sur les tarifs publics d’Outscale, s’affiche dans l’app dès que tu ouvres cette simulation ; sur OVHcloud, elle part du catalogue Public Cloud.



```
bige-ops init -n stack-jakarta-ee-opensearch-postgresql
bige-ops add layout custom --name erp --runtime java --web none --no-worker --db postgres --topology multi-vm --lbu
bige-ops validate
bige-ops estimate --json
```

```yaml
name: stack-jakarta-ee-opensearch-postgresql
region: eu-west-2
enable_nat: true
components:
- type: stack
  name: erp
  topology: multi-vm
  services: [api, postgres]
  images: {postgres: 'postgres:17'}
  sizing: {app_vm: tinav6.c8r16p2, postgres_vm: tinav6.c4r16p2}
  service_config:
    postgres:
      backup: {enabled: true, oos_bucket: erp-backups}
- type: load_balancer
  name: erp-web
  scheme: internet-facing
  backend_vms: [erp-app]
- {type: vm, name: erp-opensearch, size: tinav6.c4r16p2, subnet: private, volume_size: 20}
- {type: volume, name: erp-opensearch-data, size: 200, volume_type: gp2, attach_vm: erp-opensearch}
- {type: oos_bucket, name: erp-backups, bucket: erp-backups, size: 100, purpose: backups}
```

## Données

| Base | Image épinglée | Backup | Failles connues |
| --- | --- | --- | --- |
| PostgreSQL | `postgres:17` | pg_dump → gzip → bucket OOS | [OpenCVE](https://app.opencve.io/cve/?vendor=postgresql&product=postgresql) |
| OpenSearch | `opensearchproject/opensearch:3.9.0` | snapshots d’index vers un dépôt compatible S3 (OOS) | [OpenCVE](https://app.opencve.io/cve/?vendor=opensearch&product=opensearch) |
| Elasticsearch (alternative) | `branche 9.x` | snapshots d’index vers un dépôt compatible S3 (OOS) | [OpenCVE](https://app.opencve.io/cve/?vendor=elastic&product=elasticsearch) |

**PostgreSQL.** PostgreSQL 18 (supporté jusqu’en novembre 2030), 17 (novembre 2029), 16 (défaut bige-ops, novembre 2028) et 15 (novembre 2027) sont maintenus ; 14 sort du support le 12 novembre 2026. La simulation épingle postgres:17. Source : politique de versions PostgreSQL. Durcissement : un rôle applicatif dédié (jamais le superutilisateur), des règles pg_hba.conf limitées au CIDR du Net en scram-sha-256, et des mises à jour mineures régulières (la majeure reste celle que tu épingles).

Backup activé (`backup.enabled` + bucket OOS protégé) ; `backup.sh` préparé.

## Exposition

- Seule entrée publique : le LBU internet-facing, listener HTTPS 443 + certificat EIM
- VM app en subnet public, ports applicatifs ouverts au seul CIDR du Net (via le LBU)
- Bases en subnet privé, sans IP publique, security group au CIDR du Net ; administration par tunnel SSH
- Security group de la VM app : SSH, 80 et 443 ouverts ; resserre SSH sur tes CIDR connus, app sur un port applicatif (3000, 8000, 8080…)
- NAT : sortie du subnet privé, aucune entrée

## Vulnérabilités

Des failles, il y en aura toujours : l’important est de voir d’abord celles qui sont exposées. Avec ta clé OpenCVE, bige-ops compare les composants de ta stack, images de tes Dockerfile et docker-compose comprises, au registre mondial des vulnérabilités (CVE), puis classe tout par urgence, l’exposé à Internet d’abord. Pourquoi le refaire toi-même ? C’est chez toi, sur ton poste, et c’est gratuit.

Avec ta clé OpenCVE, chaque composant reconnu (image, paquet installé) est rapproché de sa fiche éditeur/produit (une requête par produit). Classement : gravité notée sur 10 (CVSS), au moins haute si la faille est déjà exploitée (liste KEV de la CISA) ; puis exposition dans la simulation (Internet ou derrière le LBU : gravité pleine ; subnet privé : un cran de moins, sauf faille déjà exploitée) ; départage : déjà exploitée, puis note, puis probabilité d’exploitation (EPSS). Rapprochement au niveau du produit, pas de la version : à recouper avec ta version épinglée ; `latest` signalé comme version non épinglée.

| Composant | Fiche OpenCVE | Dans bige-ops |
| --- | --- | --- |
| PostgreSQL | [PostgreSQL](https://app.opencve.io/cve/?vendor=postgresql&product=postgresql) | reconnu automatiquement depuis l’image postgres:17 · exposition : privée |
| Docker (VM OpenSearch) | [Docker](https://app.opencve.io/cve/?vendor=docker&product=docker) | reconnu automatiquement depuis les paquets installés sur la VM dédiée |
| OpenSearch, Elasticsearch | [OpenSearch](https://app.opencve.io/cve/?vendor=opensearch&product=opensearch) · [Elasticsearch](https://app.opencve.io/cve/?vendor=elastic&product=elasticsearch) | fiche de référence (pas encore reconnu automatiquement) |
| WildFly, Payara, Open Liberty | [WildFly](https://app.opencve.io/cve/?vendor=redhat&product=wildfly) · [Payara](https://app.opencve.io/cve/?vendor=payara&product=payara) · [Open Liberty](https://app.opencve.io/cve/?vendor=ibm&product=open_liberty) | fiche de référence (pas encore reconnu automatiquement) |
| JDK, Hibernate | [OpenJDK](https://app.opencve.io/cve/?vendor=oracle&product=openjdk) · [Hibernate ORM](https://app.opencve.io/cve/?vendor=hibernate&product=hibernate_orm) | fiche de référence (pas encore reconnu automatiquement) |

L’analyse du code Java arrive ; ta stack est déjà couverte : composants et images comparés aux failles connues avec OpenCVE et classés selon leur exposition. Détail : Java sur un cloud souverain.

## Avant le deploy

- `validate` (services custom, HTTPS sans ORN EIM refusé, rappel NAT pour les VMs privées)
- `preflight` : clés du fournisseur cloud, OMI, stack, IP des hôtes, Dockerfile, secrets build/runtime, jeton GitHub, alerte backup OOS ; une erreur bloque le deploy
- `plan` : Terraform, risques de perte de données ; buckets OOS protégés
- Vulnérabilités : failles connues des composants (OpenCVE) classées selon leur exposition, `latest` signalé, dépôts relus sur ton poste, sans clé ni IA

## OpenCVE, la source des failles connues

bige-ops s’appuie sur [OpenCVE](https://www.opencve.io/) : les failles publiées dans le registre mondial des vulnérabilités (CVE) et ses sources (NVD, MITRE, liste KEV des failles déjà exploitées tenue par la CISA…), avec leur note de gravité sur 10 (CVSS) et leur probabilité d’être exploitées (EPSS), rangées par éditeur et produit ([explorateur](https://app.opencve.io/)). Projet open source, code et communauté sur [GitHub](https://github.com/opencve/opencve), installable chez toi. Merci à ses mainteneurs et contributeurs.

Docs : [Jakarta EE](https://jakarta.ee/) · [WildFly](https://docs.wildfly.org/) · [OpenSearch](https://docs.opensearch.org/) · [PostgreSQL](https://www.postgresql.org/docs/) · [Volumes BSU](https://docs.outscale.com/fr/userguide/À-propos-des-volumes.html) · [SecNumCloud](https://fr.outscale.com/secnumcloud/)

HTML : [stack-jakarta-ee-opensearch-postgresql.html](https://bige.dev/stack-jakarta-ee-opensearch-postgresql.html)
