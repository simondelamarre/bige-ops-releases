# Ce que bige-ops sait

Simple comme un PaaS ou un BaaS, flexible pour ton IaaS : bige-ops est une app desktop gratuite qui simule ta stack, la teste en local, puis la déploie sur **ton** compte cloud : Outscale ou OVHcloud en bêta, Scaleway à venir. Elle embarque les catalogues publics d’Outscale et d’OVHcloud, les topologies de référence et tout ce qu’il faut pour générer puis déployer.

- **Topologies** : mono-VM, multi-VM, OKS, avec volumes BSU, Object Storage et LBU. Config et Visual synchronisés par un seul Apply atomique.
- **Estimation** : coût mensuel hors taxes estimé sur le catalogue public d’Outscale ou d’OVHcloud, synchronisable via l’API ; Scaleway à venir.
- **Tests en local** : Docker Compose ou Kubernetes local (kind), depuis un brouillon, sans compte cloud.
- **Materialization** : Terraform et manifests Kubernetes générés, plan relu avant apply, puis deploy sur ton compte.
- **Données** : Storage Explorer (S3, R2, OOS) avec migration reprenable ; panneau Données par base : dump, restauration, migration.
- **Analyses** : contrôles avant déploiement, risques sur les données, routes exposées et failles (CWE, CVE avec ta clé OpenCVE) classées par exposition.

**Chez ton fournisseur cloud** (Outscale, OVHcloud, Scaleway) : ta facture et tes offres commerciales (l’estimation repose sur la grille publique), et les nouveautés de l’offre, intégrées au fil des versions.

Une suggestion : [ouvre une issue](https://github.com/simondelamarre/bige-ops-releases/issues/new/choose).

HTML : [savoir.html](https://bige.dev/savoir.html)
