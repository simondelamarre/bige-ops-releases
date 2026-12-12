# Pourquoi des clouds souverains et français

bige-ops déploie ta stack sur ton propre compte, chez un opérateur français : **Outscale** et **OVHcloud** sont intégrés en bêta, **Scaleway** est à venir. Les trois peuvent héberger tes données en France, publient leurs tarifs et répondent aux exigences de la santé. bige-ops est indépendant de ces trois fournisseurs : il ne vend ni machine ni service, c’est toi qui choisis.

## L’humain d’abord

Quand tu choisis un cloud, tu ne paies pas que des VMs : tu paies surtout les équipes qui construisent et font vivre ton produit. Les garder concentrées sur ce qui compte est la priorité numéro un d’un dirigeant. Un cloud bien conçu et un outillage simple leur rendent ce temps.

Trois opérateurs français, trois histoires : Outscale conçoit et opère son cloud depuis 2010 à Saint-Cloud ; OVHcloud, fondé en 1999 à Roubaix, fabrique ses serveurs et exploite ses propres datacenters ; Scaleway, filiale du groupe iliad, opère ses datacenters en région parisienne.

## Trois clouds, côte à côte

| Cloud | Dans bige-ops | Confiance |
| --- | --- | --- |
| **Outscale** | Bêta : VM, OKS, Object Storage, estimation | SecNumCloud 3.2 (cloud public), HDS |
| **OVHcloud** | Bêta : instances Public Cloud, Load Balancer, Managed Kubernetes, Object Storage, estimation | HDS sur le Public Cloud ; SecNumCloud 3.2 sur Bare Metal Pod |
| **Scaleway** | À venir | HDS ; qualification SecNumCloud en cours |

La bêta OVHcloud est générée et testée en automatique ; sa recette sur un compte réel reste à faire. Le détail est dans le [périmètre](https://bige.dev/perimetre.html). La simulation et le test en local ne dépendent d’aucun cloud : tu peux composer ta stack dès aujourd’hui et choisir ton fournisseur au moment de déployer.

## Outscale

- **Un cloud complet, une API unique** : VMs, volumes BSU jusqu’à 13 000 IOPS provisionnées en io1, Object Storage, load balancers (LBU), réseau privé (Net). [Documentation Outscale](https://docs.outscale.com/)
- **Kubernetes managé (OKS)** : un cluster dédié par client, avec un control plane isolé. [À propos d’OKS](https://docs.outscale.com/fr/userguide/À-propos-d-OKS.html)
- **SecNumCloud 3.2** : premier opérateur à recevoir le visa ANSSI SecNumCloud 3.2 pour ses services cloud public, en décembre 2023 ; certifié HDS, ISO 27001 et TISAX. [Communiqué](https://www.3ds.com/newsroom/press-releases/outscale-first-cloud-qualified-secnumcloud-32)
- **Une offre qui avance** : marque de Dassault Systèmes, Outscale a annoncé en juin 2026 des bases de données managées et des AI Factories. [OUTSCALE Experiences 2026](https://www.3ds.com/fr/newsroom/press-releases/outscale-experiences-2026-outscale-strengthens-its-sovereign-cloud-and-ai-foundation-critical-organizations)

## OVHcloud

- **Un Public Cloud complet** : instances, Block Storage, Object Storage compatible S3, Load Balancer, réseau privé vRack. [Public Cloud OVHcloud](https://www.ovhcloud.com/fr/public-cloud/)
- **Kubernetes managé** : Managed Kubernetes Service, avec un control plane opéré par OVHcloud et des nœuds que tu dimensionnes.
- **Données de santé** : les instances Public Cloud, Managed Kubernetes et l’Object Storage figurent dans le périmètre certifié HDS. [Certification HDS](https://docs.ovhcloud.com/fr/guides/account-and-service-management/account-information/hds-certification)
- **SecNumCloud 3.2** : Bare Metal Pod est qualifié depuis mars 2025. C’est une offre distincte du Public Cloud que bige-ops pilote. [Bare Metal Pod qualifié SecNumCloud](https://www.ovhcloud.com/fr/bare-metal/secnumcloud/)

## Scaleway

- **Un cloud européen complet** : Instances, Block Storage, Object Storage compatible S3, Load Balancer, réseau privé, en France, aux Pays-Bas et en Pologne. [Documentation Scaleway](https://www.scaleway.com/en/docs/)
- **Kubernetes managé** : Kubernetes Kapsule, avec un control plane opéré par Scaleway.
- **Données de santé** : certifié HDS ; Scaleway a été retenu en 2026 pour accueillir le Health Data Hub. [Annonce](https://www.scaleway.com/en/scaleway-selected-to-support-frances-health-data-hub-in-its-transition-to-a-sovereign-cloud/)
- **SecNumCloud** : qualification engagée, pas encore obtenue. [SecNumCloud chez Scaleway](https://www.scaleway.com/fr/security-and-compliance/secnumcloud/) · [Scaleway et la chaleur des serveurs](https://bige.dev/blog/06-scaleway-qarnot-chaleur-serveurs.html)

## Des grilles publiques

Les trois publient leur grille tarifaire. bige-ops embarque celles d’Outscale et d’OVHcloud : l’estimation de ta simulation part de la grille publique, ligne par ligne ; les engagements et les remises négociées s’appliquent ensuite sur ta facture. Le catalogue Scaleway arrivera avec son intégration. [Tarifs Outscale](https://fr.outscale.com/tarifs/) · [Tarifs OVHcloud](https://www.ovhcloud.com/fr/public-cloud/prices/) · [Tarifs Scaleway](https://www.scaleway.com/en/pricing/)

## Ce que ça change pour toi

- **Tu sais où sont tes données** : en France, chez un opérateur français, dans la région que tu choisis.
- **Tu lis l’estimation avant de déployer** : la grille publique, ligne par ligne ; les remises d’engagement viennent en plus.
- **Tu n’es pas enfermé** : ta configuration reste dans ton Git et le Terraform généré dans ton projet. bige-ops n’appartient à aucun des trois fournisseurs.
- **Tu réponds aux exigences de tes clients** : HDS chez les trois ; pour SecNumCloud, vérifie la qualification de l’offre précise que tu utilises. [Les questions à poser](https://bige.dev/blog/18-souverainete-cloud-questions.html)

HTML : [pourquoi-outscale.html](https://bige.dev/pourquoi-outscale.html)
