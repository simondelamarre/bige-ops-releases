# Assistant IA (agent)

Chat intégré sur la **config** de la simulation. Modèle par défaut : **Claude Sonnet 5.5** ; aussi OpenRouter, Crosstensor (bêta), Mistral, OpenAI, Gemini ou le modèle local. Réglages détaillés : [agents-modeles.html](https://bige.dev/agents-modeles.html). Clé API : **la tienne** (Settings, en local). Pas de backend bige-ops.

**Il peut :** simulations, contexte, estimation, fichiers, patch `project.yaml`, stacks, CLI en lecture (`validate`, `generate`, `estimate`, `status`…), doc, Dockerfile + PR.

**Audit approfondi des failles (option, bige-ops advanced) :** avec ta propre clé d’IA, un agent relit les pistes que bige-ops a repérées sur ton poste (pages ou API accessibles sans être connecté, code à risque, pièges du framework), confirme les vraies failles, écarte les fausses alertes et classe chacune par type de faille, selon le catalogue de référence (CWE), avec son urgence (P0 à P3). Chaque faille peut devenir un ticket GitHub que tu ouvres toi-même. Seuls des extraits ciblés de ton code partent chez le fournisseur d’IA ; rien n’est appliqué, aucun secret n’est lu.

**MCP local :** `bige-ops mcp` (stdio) pour Codex, Claude Code ou Cursor — Réglages → Agents / LLM & MCP. Lecture et écritures locales libres ; actions sur le cloud (déploiement, pause, redémarrage, sauvegarde) seulement après ton accord explicite, en job suivi visible dans l’app ; notes, bilans PDF et slides ; coffre et identifiants jamais.

**Traces :** `chats/traces/*.jsonl` (hors repo).

**L’assistant intégré ne fait jamais :** `apply`, `deploy`, `github push`, `auth login/logout`, `import selection`, `init --force`. Pas de secrets. HTTPS : ORN du certificat serveur EIM dans `project.yaml` (listener LBU ou `expose.tls` OKS).

**Bon usage :** co-pilote de configuration — relis avant `plan` / `apply`.

HTML : [agent.html](https://bige.dev/agent.html)
