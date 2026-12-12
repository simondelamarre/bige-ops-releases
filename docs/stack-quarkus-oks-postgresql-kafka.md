# Quarkus sur OKS + PostgreSQL + Kafka

Quarkus démarre en millisecondes et consomme peu de mémoire : sur Kubernetes, ça veut dire plus de pods par nœud et un HPA qui réagit vite. Avec Kafka pour les événements et PostgreSQL pour les données, c’est une base cloud-native solide ; bige-ops la pose sur OKS.

**En bref.** Topologie oks : control plane cp.3.masters.small, nodepool de 3 nœuds tinav6.c4r8p2. API Quarkus (512 MiB, HPA de 2 à 8), consumers Kafka, Kafka et PostgreSQL en Deployments. Le Service api crée son LBU.

## Sur un cloud souverain français

Cet exemple est chiffré sur **Outscale**. bige-ops compose la même stack pour **OVHcloud**, en bêta ; **Scaleway** est à venir. Trois opérateurs français : tu choisis le tien au moment de déployer. [Comparer les trois clouds](https://bige.dev/pourquoi-outscale.html)

### Outscale, le cloud de cet exemple

- **Kubernetes managé, rien qu’à toi** : OKS te donne un cluster dédié, avec son control plane isolé et sans partage de ressources. Tu déploies tes services, Outscale opère le cluster. [OKS](https://docs.outscale.com/fr/userguide/%C3%80-propos-d-OKS.html)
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

OKS cp.3.masters.small, nodepool 3 × tinav6.c4r8p2 ; api Quarkus (512 MiB, HPA 2→8), worker consumers Kafka ; Kafka 4.3.1 (custom, KRaft) et PostgreSQL 17 internes ; backup OOS.

## Exemple : ce que la simulation contient

| Ligne bige-ops | Ce que c’est |
| --- | --- |
| OOS quarkus-backups — 50 GiB | sauvegardes PostgreSQL |
| OKS control plane — cp.3.masters.small | control plane HA (3 masters) |
| Nodepool default — tinav6.c4r8p2 × 3 | 3 nœuds : 12 vCPU, 24 GiB, disques inclus |

L’estimation, ligne par ligne sur les tarifs publics d’Outscale, s’affiche dans l’app dès que tu ouvres cette simulation ; sur OVHcloud, elle part du catalogue Public Cloud.

Le Service api crée un LBU, en plus des lignes ci-dessus.

```
bige-ops init -n stack-quarkus-oks-postgresql-kafka
bige-ops add layout custom --name quarkus --runtime java --web none --worker --db postgres --topology oks --lbu
bige-ops validate
bige-ops estimate --json
```

```yaml
name: stack-quarkus-oks-postgresql-kafka
region: eu-west-2
components:
- type: stack
  name: quarkus
  topology: oks
  services: [api, worker, postgres, kafka]
  images: {postgres: 'postgres:17'}
  control_plane: cp.3.masters.small
  nodepools:
  - {name: default, type: tinav6.c4r8p2, count: 3}
  service_config:
    postgres:
      backup: {enabled: true, oos_bucket: quarkus-backups}
    api:
      hpa: {enabled: true, min: 2, max: 8, target_cpu: 70}
    kafka: {kind: custom, image: 'apache/kafka:4.3.1', port: 9092, memory_mb: 2048}
- {type: oos_bucket, name: quarkus-backups, bucket: quarkus-backups, size: 50, purpose: backups}
```

## Données

| Base | Image épinglée | Backup | Failles connues |
| --- | --- | --- | --- |
| PostgreSQL | `postgres:17` | pg_dump → gzip → bucket OOS | [OpenCVE](https://app.opencve.io/cve/?vendor=postgresql&product=postgresql) |
| Apache Kafka | `apache/kafka:4.3.1` | réplication et rétention Kafka | [OpenCVE](https://app.opencve.io/cve/?vendor=apache&product=kafka) |

**PostgreSQL.** PostgreSQL 18 (supporté jusqu’en novembre 2030), 17 (novembre 2029), 16 (défaut bige-ops, novembre 2028) et 15 (novembre 2027) sont maintenus ; 14 sort du support le 12 novembre 2026. La simulation épingle postgres:17. Source : politique de versions PostgreSQL. Durcissement : un rôle applicatif dédié (jamais le superutilisateur), des règles pg_hba.conf limitées au CIDR du Net en scram-sha-256, et des mises à jour mineures régulières (la majeure reste celle que tu épingles).

Backup activé (`backup.enabled` + bucket OOS protégé) ; `backup.sh` préparé.

## Exposition

- Entrées publiques = Services LoadBalancer → LBU, HTTPS via `expose.tls.server_certificate_id` (ORN EIM)
- Bases et brokers en ClusterIP, jamais de LoadBalancer ni NodePort vers une base
- API Kubernetes restreinte à ton IP (`/32`) ou `OKS_ADMIN_CIDR`

## Vulnérabilités

Des failles, il y en aura toujours : l’important est de voir d’abord celles qui sont exposées. Avec ta clé OpenCVE, bige-ops compare les composants de ta stack, images de tes Dockerfile et docker-compose comprises, au registre mondial des vulnérabilités (CVE), puis classe tout par urgence, l’exposé à Internet d’abord. Pourquoi le refaire toi-même ? C’est chez toi, sur ton poste, et c’est gratuit.

Avec ta clé OpenCVE, chaque composant reconnu (image, paquet installé) est rapproché de sa fiche éditeur/produit (une requête par produit). Classement : gravité notée sur 10 (CVSS), au moins haute si la faille est déjà exploitée (liste KEV de la CISA) ; puis exposition dans la simulation (Internet ou derrière le LBU : gravité pleine ; subnet privé : un cran de moins, sauf faille déjà exploitée) ; départage : déjà exploitée, puis note, puis probabilité d’exploitation (EPSS). Rapprochement au niveau du produit, pas de la version : à recouper avec ta version épinglée ; `latest` signalé comme version non épinglée.

| Composant | Fiche OpenCVE | Dans bige-ops |
| --- | --- | --- |
| PostgreSQL | [PostgreSQL](https://app.opencve.io/cve/?vendor=postgresql&product=postgresql) | reconnu automatiquement depuis l’image postgres:17 · exposition : privée (pod interne) |
| Kubernetes (OKS) | [Kubernetes](https://app.opencve.io/cve/?vendor=kubernetes&product=kubernetes) | reconnu automatiquement (topologie oks) · exposé par les LBU |
| Apache Kafka | [Apache Kafka](https://app.opencve.io/cve/?vendor=apache&product=kafka) | fiche de référence (pas encore reconnu automatiquement) |
| Quarkus, Hibernate ORM | [Quarkus](https://app.opencve.io/cve/?vendor=redhat&product=quarkus) · [Hibernate ORM](https://app.opencve.io/cve/?vendor=hibernate&product=hibernate_orm) | fiche de référence (pas encore reconnu automatiquement) |
| JDK | [OpenJDK](https://app.opencve.io/cve/?vendor=oracle&product=openjdk) | fiche de référence (pas encore reconnu automatiquement) |

L’analyse du code Java arrive ; ta stack est déjà couverte : composants et images comparés aux failles connues avec OpenCVE, classés selon leur exposition sur OKS. Détail : Java sur un cloud souverain.

## Avant le deploy

- `validate` (image requise pour un pod, HTTPS via `expose.tls`)
- `preflight` : clés du fournisseur cloud, OMI, stack, IP des hôtes, Dockerfile, secrets build/runtime, jeton GitHub, alerte backup OOS ; une erreur bloque le deploy
- `plan` : Terraform + specs OKS, risques de perte de données ; buckets OOS protégés
- Vulnérabilités : failles connues des composants (OpenCVE) classées selon leur exposition, `latest` signalé, dépôts relus sur ton poste, sans clé ni IA

## OpenCVE, la source des failles connues

bige-ops s’appuie sur [OpenCVE](https://www.opencve.io/) : les failles publiées dans le registre mondial des vulnérabilités (CVE) et ses sources (NVD, MITRE, liste KEV des failles déjà exploitées tenue par la CISA…), avec leur note de gravité sur 10 (CVSS) et leur probabilité d’être exploitées (EPSS), rangées par éditeur et produit ([explorateur](https://app.opencve.io/)). Projet open source, code et communauté sur [GitHub](https://github.com/opencve/opencve), installable chez toi. Merci à ses mainteneurs et contributeurs.

Docs : [Quarkus](https://quarkus.io/guides/) · [Quarkus + Kafka](https://quarkus.io/guides/kafka) · [Apache Kafka](https://kafka.apache.org/documentation/) · [PostgreSQL](https://www.postgresql.org/docs/) · [OKS](https://docs.outscale.com/fr/userguide/À-propos-d-OKS.html)

HTML : [stack-quarkus-oks-postgresql-kafka.html](https://bige.dev/stack-quarkus-oks-postgresql-kafka.html)
