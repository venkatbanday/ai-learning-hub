# AI Learning Hub — GitHub Pages edition

A free, responsive, multi-sector AI academy combining the expanded professional AI curriculum with the original AI Learning Hub's practical learning features.

## Publish with GitHub Pages

1. Create a GitHub repository (for example, `ai-learning-hub`).
2. Upload **all files and folders** from this package, preserving the folder structure.
3. Ensure `index.html` is in the repository root.
4. Open **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site.

## What's included

- Beginner-to-advanced professional learning paths, AI foundations, generative AI, LLMs, RAG, embeddings, fine-tuning, multimodal AI, evaluation and LLMOps/MLOps.
- Agentic AI, MCP, A2A concepts, tool use, orchestration and human-in-the-loop controls.
- Dedicated engineering masterclass: RAG engineering roadmap, prompt engineering for RAG, Docker, API gateways, microservices, CI/CD and bots/agents.
- Eight practical code labs: LLM API, chatbot memory, RAG with Chroma, FastAPI, MCP server, Docker, GitHub Actions and Streamlit.
- Dedicated n8n automation learning, use-case patterns and two importable workflow JSON templates under `assets/n8n-workflows/`.
- AI model and tools directory, reusable prompt library, MCP deep dive, video library, glossary and seven-day challenge.
- Multi-sector playbooks, published company case studies, AI project management lifecycle simulation, career pathways and responsible AI.
- Knowledge quiz, activity tracking, local progress saving, JSON export/import and a downloadable completion certificate.
- Responsive layout, search, no sign-up requirement and no API key required to browse the learning hub.

## Important implementation notes

- The code labs are educational starter examples. Replace `REPLACE_WITH_CURRENT_MODEL_ID` with a model identifier currently supported by your chosen provider. Model names, SDKs, APIs, pricing and provider terms change; check the linked official documentation before running code.
- Never put API keys in source code, exported workflows, screenshots or GitHub commits. Use environment variables, n8n credentials or a managed secret store.
- The n8n templates are starting points. Configure credentials securely, verify node versions and expressions in your n8n version, test with synthetic data, and require human review before external messages or business-system changes.
- The AI project lab uses an explicitly fictional scenario and fictional budget. Company examples link to published customer stories; reported outcomes are attributed to those sources. Project-management learning notes are educational interpretations, not claims that each company uses AI across every project lifecycle stage.
- The certificate is a self-issued learning-completion certificate, not an accredited qualification. It unlocks after all eight learning-path activities are marked complete.
- Learning progress is stored in the browser on the current device. Export the JSON backup before changing devices or clearing browser data. There is no cloud account or central learner database.
- The static site can be browsed without an AI provider key. Running API-based labs requires your own provider account, credentials and any applicable usage charges.

## Files

- `index.html` — complete application.
- `assets/ai-learning-hub-banner.png` — hero banner.
- `assets/n8n-workflows/ai-chatbot-webhook.json` — webhook-to-AI starter workflow.
- `assets/n8n-workflows/daily-ai-news-digest.json` — scheduled RSS-to-AI digest draft workflow.

## Licence and attribution

The learning content is educational. Third-party logos, products, model names and linked resources belong to their respective owners. Review the terms of each linked provider before use.

## Latest content and navigation update

- Fixed the top quick links so they open the corresponding learning sections rather than only changing the URL fragment. Direct links such as `#learning`, `#sectors`, `#projects`, `#resources` and `#grokbot` now open the matching section.
- Added expandable “Learn this topic properly” study notes, practical learning sequences and evidence-of-learning guidance to topic cards.
- Added a dedicated Grok & Grok Bot curriculum covering Grok chat, prompting, bot skills, connectors, computer use, team bots, proactivity, voice, API integration, evaluation and governance.
- Added a PMO meeting-assistant practice scenario and official Grok links.
