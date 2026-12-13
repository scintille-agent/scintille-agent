# Scintille Agent

> **L'usine logicielle locale pour vos équipes de développement.**
> Un agent autonome qui développe, modifie, migre et documente vos applications —
> **100 % on-premise, compatible RGPD, connecté directement au provider IA de votre entreprise.**

[![Licence: AGPL-3.0](https://img.shields.io/badge/licence-AGPL--3.0-blue.svg)](./LICENSE)
[![RGPD](https://img.shields.io/badge/RGPD-compatible-green.svg)](./docs/security.md)
[![Local-first](https://img.shields.io/badge/agent-100%25_local-purple.svg)](./docs/execution-locale.md)

Scintille Agent est une **usine logicielle** : un agent autonome qui développe,
modifie, migre et documente des applications, avec un support quotidien par chat
(sessions agentiques, outils, mémoire, revue de code).

Cette documentation décrit le **runtime de l'agent** tel qu'il est implémenté
dans ce dépôt (`scintille/`), et non les interfaces graphiques (`scintille-ui/`).

> 🇬🇧 English version: [README.en.md](./README.en.md).

---

## Pourquoi Scintille Agent ?

| Argument | Ce que ça change |
|---|---|
| **100 % local** | L'agent tourne sur votre infrastructure. Aucune donnée de code ne quitte votre périmètre sans que vous l'ayez décidé. |
| **Compatible RGPD** | Les données d'entreprise restent maîtrisées : pas de sous-traitant IA imposé, pas de fuite de code vers un tiers. |
| **Provider de votre choix** | L'agent se connecte **directement au provider IA de l'entreprise** — pas de proxy Scintille. |
| **Formats ouverts** | Compatible **OpenAI, Ollama et toute API** exposant un format de type OpenAI. |
| **Observable de bout en bout** | Chaque phase émet des événements SSE persistés et rejouables. Rien n'est muet. |

## Compatibilité providers IA

Scintille Agent résout le modèle **par tour** et supporte nativement :

- **API compatible OpenAI** (`/v1/chat/completions`) — vLLM, LiteLLM, Azure OpenAI, Mistral, etc. ;
- **Ollama** (local ou serveur dédié) ;
- **API custom** via le catalogue de providers ([models-and-providers.md](./docs/models-and-providers.md)).

> Le choix du modèle se fait dans `.scintille/` — voir [configuration.md](./docs/configuration.md)
> et [models-and-providers.md](./docs/models-and-providers.md).

---

## Démarrage rapide

```bash
git clone https://github.com/scintille-agent/scintille-agent.git
cd scintille-agent
cp .env.example .env      # renseigner SECRET_KEY, LLM_PROVIDER, clés API
docker compose up -d --build
docker compose run --rm migrate
curl http://localhost:8000/health
