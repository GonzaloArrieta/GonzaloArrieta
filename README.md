# Hi, I'm Gonzalo Arrieta
 
**AI Automation Engineer** · LLM agents, n8n and Supabase · 4 years running operations and e-commerce before writing code
 
I build automations for small businesses that sell through WhatsApp and Mercado Libre. I start from the owner's problem (messages piling up, buyer questions answered at midnight, stock that runs out without anyone noticing) and ship the agent, the panel and the guardrails around it.
 
---
 
## What I've built
 
### Velia: AI agent and client panel for small businesses
- **The problem:** owners answer WhatsApp and Mercado Libre questions by hand, often after hours, and lose sales while they do.
- **What I built:** a WhatsApp agent in n8n that sorts each message (new lead, customer, spam), scores leads with an LLM and hands the qualified ones to a CRM; and a multi-tenant panel (Next.js + Supabase with row-level security) where each business sees its own numbers, AI-suggested answers to buyer questions and stock alerts.
- **Kept it running:** fixed duplicate messages, changes in the WhatsApp API format and a model retired by its provider.
- **Live:** [app.veliapp.com.ar](https://app.veliapp.com.ar) (demo data)
 
### [velia-core](https://github.com/GonzaloArrieta/velia-core)
Python core for Velia: FastAPI webhook that drops duplicate messages with a unique constraint in PostgreSQL; an LLM classifier (lead, customer, spam) that gets 20 out of 20 on a set of real cases; semantic search with pgvector (hit@3 evaluation); pytest, Docker, and CI on GitHub Actions against a temporary database on every push.
 
### [ticket-router](https://github.com/GonzaloArrieta/ticket-router)
Classifies and routes e-commerce support tickets with an LLM. The business rules live in one file the team can edit, and 21 test cases check every change.
 
### Job-search pipeline (n8n)
- **The problem:** about 100 listings per run, most of them irrelevant.
- **What I built:** a pipeline that scores each listing with the Claude API and sends only the good ones to Telegram.
- **Result:** about 100 down to 12 per run, and a code pre-filter cut API cost by 88%.
 
---
 
## How I work
- **Spec first.** I write what needs to happen, then build it with Claude Code one step at a time and review every change before it ships.
- **Data protected by default.** Row-level security on every table, secrets kept on the server, rate limits on AI endpoints. I audited my own stack and closed what was exposed.
- **Measured, not assumed.** Classification sets, hit@3 and test cases before I say something works.
 
## Stack
Python (FastAPI, pytest) · TypeScript / Next.js · Supabase / PostgreSQL · pgvector · n8n · Claude / Anthropic API · Groq · Docker · GitHub Actions · Vercel
 
## Contact
[LinkedIn](https://linkedin.com/in/pablo-gonzalo-arrieta) · pablogonzaloarrieta7@gmail.com · Buenos Aires, Argentina (UTC-3)
 
