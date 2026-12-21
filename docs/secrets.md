# Secrets, coffre & credentials

**Pas de vault SaaS bige-ops**, aucun backend à nous. Tout est local ; après deploy, les secrets d’exécution vivent côté Outscale / tes VMs.

Où vit quoi :

| Fichier | Contenu |
| --- | --- |
| `accounts/<id>/credentials.local.json` | credentials Outscale du compte (recommandé) |
| `bige-ops/credentials.local.json` | credentials propres à une simulation |
| `credentials.default.json` | credentials partagés (legacy workspace) |
| `bige-ops/vault.local.json` | secrets applicatifs — le « Coffre » |
| `bige-ops/.env` | généré depuis le coffre pour le deploy |
| `bige-ops/terraform/terraform.tfvars` | clés API + `image_id` |
| `bige-ops/**/*.pem` | clés SSH du module keypair |
| `bige-ops/kubeconfigs/` | kubeconfigs OKS |
| `bige-ops/.state/` | hosts.json, statut de deploy, snapshots |
| `~/.config/bige-ops/settings.json` | token GitHub, clés API LLM (Anthropic, OpenAI, Gemini, Mistral), chemin du workspace |
| trousseau du système | clés de coffre et tokens du coffre du cloud |

**Jamais pushé sur le config-history :** credentials, `vault.local.json`, `.env`, `terraform.tfvars`, `*.pem`, `tfstate`, inventaire, `.app-src/`, `.state/`. Le reste de `bige-ops/` est versionné.

`build.secrets` = secrets de build des images Docker, injectés au deploy depuis le coffre.

**Warn :** tes secrets = ta responsabilité. Chiffre le disque, verrouille la session.

## Partager : le coffre du cloud (`#backends`)

Un coffre par cloud, natif à ce cloud, choisi une fois. Aucun serveur à installer, aucun coffre en ligne bige-ops.

| Coffre | Où vivent les secrets | Accès | Statut |
| --- | --- | --- | --- |
| **Local** | `vault.local.json` → `.env` au deploy | ce poste seulement | Prêt |
| **Outscale** | un fichier chiffré (age) par simulation dans un bucket OOS privé et versionné | clé d’accès Outscale de chacun + sa clé de coffre | Prêt |
| **OVHcloud Secret Manager** | domaine OKMS du projet (KV2) | token IAM personnel de chacun | À valider |
| **Scaleway Secret Manager** | — | — | En conception |
| **GitHub Actions** | secrets d’environnement du dépôt du cloud, envoi seulement | — | En conception |
| **Bitwarden / 1Password** | gestionnaires perso | — | Non branché — coller les valeurs dans le coffre |

Config du cloud : `bige-ops/vault.config.json` — **où** sont les secrets, jamais de secret dedans. Clés de coffre et tokens : trousseau du système.

Outscale : chaque membre a sa clé de coffre ; le fichier est chiffré pour tous les membres (`members.json`, clés publiques seulement). Un nouveau membre dépose une demande d’accès, un membre l’accepte après avoir comparé l’empreinte, le coffre est rechiffré. À la récupération, le coffre du cloud fait foi.

```mermaid
flowchart LR
  V[Coffre local] --> E[.env]
  E --> D[Deploy VM]
  V -.exclu.-> G[config-history]
  V <-.récupérer / envoyer.-> C[Coffre du cloud<br/>Outscale chiffré · OVHcloud]
```

HTML : [secrets.html#backends](https://bige.dev/secrets.html#backends)
