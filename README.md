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

## Full AI handbook (new)

- `course.html` — 20-chapter handbook readable online (concepts, worked examples, code, real cases, links).
- `AI-Learning-Hub-Handbook.pdf` and `AI-Learning-Hub-Handbook.docx` — the same handbook for offline study.
- A new **Full handbook** tab in `index.html` links to all three.
- `assets/ai-learning-hub-banner.png` — copy of the banner used by the hero section.

## Restored features (December 2026 update)

- Daily streak with badges (3, 7, 14, 30 days) and a rotating tip of the day (stored in the browser).
- Programming roadmap (5 levels, with progress tracking) and ten job-specific prompts (tab: Programming roadmap & job prompts).
- Certificate wording now matches `certificate-preview.png` and includes a certificate ID.
- Fixed the LinkedIn link typo in the footer.

## Banner and n8n files (latest update)

- Home-page hero now uses the dark brain-and-globe banner: `assets/ai-learning-hub-banner.jpg` (fast-loading copy) with the original PNG kept alongside it. The purple `banner.png` (1280x640) is the GitHub social-preview and link-share image.
- Added `assets/n8n-workflows/ai-chatbot-webhook.json` and `assets/n8n-workflows/daily-ai-news-digest.json`.
- Anthropic does not publish an official RSS feed, so the digest workflow points to a community-maintained feed (Olshansk/rss-feeds). Replace it with any feed you trust, and review the digest before sending it anywhere.

## Detailed lessons update (7 December 2026)

Every learning card now opens a real lesson instead of a generic note. All 229 topic cards were checked in a headless browser: none fall back to the old placeholder text.

**What each lesson contains**
- 🧠 A plain-English explanation (or an analogy for glossary terms)
- 🔎 A worked example
- ✍️ Something to try
- ✅ Three self-check questions
- 📚 Go deeper: the matching handbook chapter (online, PDF and Word), videos, and official docs or courses
- 📝 A personal notes box, saved on the device and included in **Save & restore** backups

**Coverage:** learning paths, AI foundations, generative AI, AI engineering, agents, the 8-stage project lifecycle and its prompts, 10 sectors, 8 career roles, 8 governance topics, the engineering masterclass, n8n workflows, MCP, Grok, programming levels, the 7-day challenge, glossary terms (analogies), the 8 code labs (what each part does), the 20 handbook chapters, resources, videos, prompts and case studies (how to study each).

**New controls:** *Open all lessons* and *Close all* in the toolbar; notes included in the progress export and import.

**Files added or refreshed:** `assets/ai-learning-hub-banner.jpg` (fast hero copy), `assets/n8n-workflows/ai-chatbot-webhook.json`, `assets/n8n-workflows/daily-ai-news-digest.json`, `.nojekyll`.

**Notes**
- Video links go to channels or YouTube searches, not individual video IDs, apart from one Karpathy talk. This avoids broken links as videos move.
- The n8n templates use the placeholder `REPLACE_WITH_CURRENT_MODEL_ID`. Add your API key through n8n credentials, never in the workflow. The digest points to a general news feed (hnrss.org); replace it with any feed you trust, and check node versions in your n8n.
- Check every external link and model name against the provider's current documentation.

## n8n workflow library (December 2026)

- The **n8n workflows** tab is now a library of **16 workflows** with Beginner, Intermediate and Advanced filters, a build-progress bar, step-by-step lessons, **Copy workflow JSON** and **Download .json** buttons. The same files are in `assets/n8n-workflows/` (see the README there).
- Added from your own work (cleaned): daily news summary agent, AI news research agent, cold outreach drafts, expense tracker (chat and webhook versions), lead-form spam filter to Google Sheets, multi-agent personal assistant, Gmail MCP server.
- Added new for beginners: Telegram AI assistant, customer support FAQ agent, LinkedIn post drafter, meeting notes to actions, weekly content ideas to Sheets, CV and job matcher.
- **Privacy:** all personal emails, API tokens, credential references, Google Sheet IDs and calendar IDs were removed and replaced with `TYPE_YOUR_...` placeholders.
- Also new: *Share this app* button and a back-to-top button.

## Banner files (December 2026)

- `assets/ai-learning-hub-banner.png` and `.jpg` (2048x768): the corrected master banner, now shown at the top of `index.html`. The "22+ Learning Paths" claim became "200+ Lessons", which matches the app (243 topic cards, 8 code labs, 16 workflows).
- `assets/ai-learning-hub-linkedin-1200x627.png`: LinkedIn post size with a credit strip (free, no sign-up, counts, author, open to work).
- `banner.png` (1280x640): GitHub social preview and link-share image, same design.

- The home page now opens with this banner image (`assets/ai-learning-hub-banner.jpg`) followed by the quick-start buttons.

## Final release: complete feature list

**Design:** one polished dark theme (no light/dark toggle), responsive on phone, tablet and desktop, with the new banner at the top.

**Learn (279 cards, every one with a lesson):** 8 learning paths, AI foundations, generative AI, AI engineering, agents and automation, MCP, Grok and Grok Bot, the AI project lab (8 stages and prompts), 10 sector playbooks, 12 company case studies, 8 career pathways, 8 governance topics, the engineering masterclass (RAG, Docker, CI/CD, microservices, bots), programming roadmap, prompt library, job prompts and glossary.

**Every lesson has:** plain-English explanation, worked example, something to try, three self-check questions, links to the handbook chapter (online, PDF, Word), videos and docs, and a personal notes box.

**Practise:** 8 code labs with explanations, 16 importable n8n workflows (Beginner to Advanced, with filters and build progress), a 7-day challenge, a knowledge quiz and AI project scenarios.

**Plan and keep learning:** a 12-week study plan with weekly deliverables, and a Latest AI updates tab (official news, changelogs, research, newsletters, podcasts, safe-use habits).

**Save and resume:** progress, streaks and notes save automatically on the device; export and import a JSON backup to continue another day or on another device.

**Reward and share:** daily streak and badges, tip of the day, completion certificate, Share this app and back-to-top buttons.

**Library:** the 20-chapter handbook online (`course.html`), as PDF and as Word.
