# Agents & modèles : réglages LLM et MCP

Tout se règle dans **Réglages → Agents / LLM & MCP**. L’IA reste optionnelle : composer, simuler, déployer et opérer fonctionnent sans clé.

**Fournisseurs de modèles**, dans l’ordre des cartes et du sélecteur du chat :

- **Modèle local** : Qwen3 1.7B sur ton processeur, sans clé ni donnée envoyée hors de la machine.
- **OpenRouter** : une clé pour de nombreux modèles, ou l’Auto Router.
- **Crosstensor** (bêta) : jeton `ctc_…` et adresse de l’API (`https://api.crosstensor.ai/gateway/v1` par défaut, HTTPS seulement). Passerelle hébergée en France chez OVHcloud qui pseudonymise avant le modèle : `crosstensor/auto`, GPT, Gemini, Mistral, GLM et Claude (route Anthropic), facturés en crédits Crosstensor.
- **Mistral** : Mistral Large, Small, Codestral.
- **Anthropic** : Claude Sonnet, Opus, Haiku, avec un budget de dépense local en option.
- **OpenAI** : les modèles GPT.
- **Google Gemini** : les modèles Gemini.

**Clés** : réglages locaux de l’app, à part du coffre ; appels envoyés par la partie native de l’app, sans serveur bige-ops ; un agent MCP voit seulement qu’une clé est configurée.

**MCP** : `bige-ops mcp` (stdio). Codex : `[mcp_servers.bige-ops]` dans `~/.codex/config.toml` ; Claude Code : `claude mcp add bige-ops` ; Cursor : `.cursor/mcp.json`. Variable `BIGE_OPS_WORKSPACE` pour le workspace. Lecture et écritures locales libres ; actions cloud après ton accord explicite ; coffre et identifiants refusés. Client MCP hébergé de Crosstensor vers bige-ops : en conception.

HTML : [agents-modeles.html](https://bige.dev/agents-modeles.html)
