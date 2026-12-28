# Repos, VMs & Dockerfiles

- **Config-history** (`*-infra`) : la simulation — **commits / push via l’app** (GitHub).
- **Repo applicatif** : code cloné au deploy — bige-ops n’y commite pas.
- **VM** Outscale (ce que beaucoup appellent un VPS) : exécution après apply ; mono-VM / multi-VM.
- **Dockerfile** : dans le repo app **ou** chemin imposé par `service_config.*.git.dockerfile`.
- Si le build ou le deploy échoue → vérifier d’abord le setup Dockerfile (path, contexte) du repo app.

HTML : [repos-vms-docker.html](https://bige.dev/repos-vms-docker.html)

## bige-ops ouvre une pull request, il ne pousse pas sur ta branche

Branche `bige-ops/…`, jamais ta branche de base. Fichiers limités à `Dockerfile`, `.dockerignore`, `.bige-ops/` et `.github/workflows/bige-ops-*.yml`. Les workflows construisent et scannent chaque PR, puis publient après le merge des images épinglées par commit dans ton GHCR privé. Tu relis, tu merges : `bige-ops app open-pr --stack <stack> --title "…"`.

## Préparer une fois, déployer au quotidien

**Préparer le code**, **Préparer CI + GHCR** et **Ouvrir la PR GitHub** installent le Dockerfile et les workflows dans le dépôt applicatif. Une fois la PR fusionnée, le déploiement quotidien se fait depuis Inventaire ou Visual : branche, service, puis build sur la VM ou dans GitHub Actions + GHCR.

Seules les clés déclarées dans `build.secrets` sont envoyées à GitHub Actions et montées par BuildKit. Les secrets runtime — MongoDB, Redis, API — restent dans le coffre bige-ops et ne sont pas nécessaires au build.

Le rollback affiche avant confirmation l’image saine précédente, sa date, sa référence et son commit. L’historique local conserve la version courante et la précédente ; le nettoyage distant de GHCR reste désactivé tant que les références des autres workspaces ne peuvent pas être protégées.

Le scale d’une VM est une opération IaaS : génération et performance CPU, vCPU, RAM, GPU, taille/type du volume et IOPS sont réglés séparément, puis relus dans le plan Terraform. Une réduction de disque ou un plan qui recrée ou détruit une ressource est bloqué.

## Un service sur sa propre VM (multi-VM Outscale)

Un service `custom` qui ne doit pas partager la VM applicative — un runner d’agents, un worker gourmand — reçoit sa VM privée :

```yaml
service_config:
  agent-runner:
    kind: custom
    dedicated_vm: true      # VM <stack>-agent-runner, sous-réseau privé, sortie NAT
    storage_gib: 20         # disque de la VM (défaut 20 Gio)
sizing:
  agent-runner_vm: tinav6.c1r2p3   # défaut tinav6.c2r4p3
```

`vm_names.<service>_vm` renomme la VM. Le service sort du compose de la VM applicative ; `deploy --stack <stack> --service <service>` ne touche que sa VM, joignable par la VM applicative, et un deploy complet la passe après la VM applicative. La mise en veille la réveille après l’app et l’arrête avant. Réservé aux stacks multi-VM avec `enable_nat: true`, un seul replica.

Pour créer cette VM sans rien appliquer d’autre de la stack : **Déploiements → bloc de la VM → Créer la VM**. Le plan ne vise que le module de la VM ; il s’affiche, et la création est refusée s’il modifie ou détruit quoi que ce soit, ou crée autre chose que cette VM. En ligne de commande :

```bash
bige-ops service-vm plan --stack prod --service agent-runner
bige-ops service-vm create --stack prod --service agent-runner --yes
```

Une fois la VM créée, `hosts.json` la liste et le bloc déploie le service seul, sur sa branche.

Avant de proposer la création, bige-ops lit les quotas du compte Outscale (ReadQuotas) : une VM, ses cœurs et sa mémoire. Si un quota serait dépassé, la création est refusée et l’app dit lequel, avec l’usage, le maximum et le besoin ; demande alors une hausse à Outscale ou choisis un type plus petit. Si les quotas ne peuvent pas être lus, l’app l’indique sans bloquer.
