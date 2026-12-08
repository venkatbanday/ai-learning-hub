# n8n workflow library

16 importable workflows for the AI Learning Hub. Every personal email, API key, credential, sheet ID and calendar ID has been replaced with `TYPE_YOUR_...` placeholders.

## How to import
1. Open n8n (n8n Cloud, or locally: `docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n`).
2. Open a `.json` file, copy all of it, click an empty canvas in n8n and paste (Ctrl+V or Cmd+V). Or use the workflow menu, Import from file.
3. Open each AI, Gmail, Sheets or Telegram node and choose or create **your own credential**.
4. Replace every `TYPE_YOUR_...` placeholder (email id, Google Sheet ID, calendar ID, API token, model ID).
5. Click Execute workflow with test data. Activate only after testing.

## Workflows
| Level | Workflow | Area | Time | You need |
|---|---|---|---|---|
| Beginner | [AI chatbot webhook (starter)](ai-chatbot-webhook.json) | Chatbot API | ~10 min | An AI provider API key |
| Beginner | [Daily news summary agent](daily-news-summary-agent.json) | Agent + tools | ~15 min | An AI provider credential |
| Beginner | [Daily AI news digest draft (starter)](daily-ai-news-digest.json) | News digest | ~15 min | AI API key, Gmail |
| Beginner | [LinkedIn post drafter](linkedin-post-drafter.json) | Content | ~15 min | AI credential, Gmail |
| Beginner | [Weekly content ideas to Google Sheets](weekly-content-ideas-to-sheets.json) | Content | ~15 min | AI credential, Google Sheets |
| Beginner | [Expense tracker chat agent](expense-tracker-chat-agent.json) | Agents | ~20 min | AI credential, Google Sheets, Gmail |
| Beginner | [Telegram AI assistant](telegram-ai-assistant.json) | Bots | ~20 min | Telegram bot token (from BotFather), AI credential |
| Beginner | [Lead form AI spam filter to Google Sheets](lead-form-spam-filter-google-sheets.json) | Forms and data | ~25 min | AI credential, Google Sheets |
| Intermediate | [AI news research agent](ai-news-research-agent.json) | Agents | ~20 min | AI credential, Gmail |
| Intermediate | [Job description and CV matcher](job-description-matcher.json) | Career | ~20 min | AI credential, Gmail |
| Intermediate | [Expense tracker webhook agent](expense-tracker-webhook-agent.json) | Agents | ~25 min | AI credential, Google Sheets, Gmail |
| Intermediate | [Meeting notes to action items](meeting-notes-to-actions.json) | Productivity | ~25 min | AI credential, Gmail |
| Intermediate | [Cold outreach email drafts (human review)](cold-outreach-email-drafts.json) | Sales | ~30 min | Apify account, AI credential, Gmail |
| Intermediate | [Customer support FAQ agent](customer-support-faq-agent.json) | Agents | ~30 min | AI credential, Google Sheets, Gmail |
| Advanced | [Gmail assistant MCP server](gmail-mcp-server.json) | MCP | ~30 min | Gmail |
| Advanced | [Multi-agent personal assistant (email, calendar, meetings)](multi-agent-personal-assistant.json) | Agents | ~60 min | AI credential, Gmail, Google Calendar, Fireflies (optional) |

## Safety
- Never put live keys in a workflow you share; use n8n credentials (for example Header Auth).
- Workflows that send or delete email, or change calendars, can cause real harm. Test on a spare account and keep a human approval step.
- Follow UK PECR and GDPR for any outreach. Review every AI draft before it is sent or published.
- Node versions and model names change. If n8n warns about a node, update it. These templates have been checked as valid JSON; check them in your own n8n before relying on them.
