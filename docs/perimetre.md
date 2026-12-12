# Périmètre

Simple comme un PaaS ou un BaaS, flexible pour ton IaaS : bige-ops simule ta stack, la teste en local, la déploie sur ton compte cloud (Outscale ou OVHcloud en bêta, Scaleway à venir), migre tes données et analyse tes failles. Il pose une stack propre sur ton compte ; **ensuite, tu pilotes l’exploitation.**

```mermaid
flowchart LR
  A[Idée] --> B[Simulation]
  B --> C[Test en local]
  C --> D[Generate + plan]
  D --> E[Apply]
  E --> F[Tu pilotes le run]
```

HTML : [perimetre.html](https://bige.dev/perimetre.html)
