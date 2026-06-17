# AI Sales Pipeline Bot

An end-to-end AI agent-based sales automation pipeline built with **n8n**, integrating a **Telegram bot** for real-time approvals and a **Groq-hosted LLM (LLaMA 3.3)** for intelligent email parsing and automated quotation generation.

## What it does

This workflow automates the full lifecycle of a B2B sales inquiry, from inbox to client quotation, with human approval checkpoints at every critical step:

1. **Email monitoring** — watches an Outlook inbox for new unread client inquiries every minute.
2. **Smart filtering** — automatically excludes irrelevant emails (internal replies, already-processed quotations) to prevent automation loops.
3. **AI-powered data extraction** — uses an LLM to parse unstructured email text into structured fields: client name, service type, bandwidth, route, urgency, and more.
4. **Telegram bot notifications** — sends real-time, formatted alerts to the sales team with one-click Approve/Reject actions.
5. **Human-in-the-loop pricing workflow** — pauses execution (using webhooks, with zero resource usage while waiting) until pricing is confirmed by the relevant team.
6. **Automated quotation drafting** — a second LLM call writes a polished, client-facing quotation email, explicitly instructed to never reveal internal pricing logic or supplier details.
7. **Outcome tracking** — follow-up reminders and won/lost deal logging, closing the sales loop.

## Architecture

```
Email Trigger → Filter → LLM Extraction → Telegram Approval (webhook pause)
   → Pricing Request → Telegram Approval (webhook pause)
   → LLM Quotation Drafting → Send Email → Reply Tracking → Won/Lost Logging
```

## Tech stack

- **n8n** — workflow orchestration engine
- **Groq AI (LLaMA 3.3 70B)** — LLM inference for data extraction and email generation
- **Microsoft Outlook API** — email trigger and sending (OAuth2)
- **Telegram Bot API** — team notifications and human approval steps
- **JavaScript** — custom data transformation and validation logic
- **Webhooks** — event-driven human-in-the-loop pausing/resuming

## Key engineering decisions

- **Loop prevention**: a dedicated filter node excludes the bot's own sent emails and already-quoted threads from re-triggering the pipeline.
- **Human-in-the-loop design over full autonomy**: rather than a fully autonomous agent, this uses a deterministic, auditable chain with mandatory human approval at every business-critical decision point — appropriate for a sales process involving real client commitments and pricing.
- **Structured LLM output**: the extraction prompt enforces strict JSON-only output with explicit fallback values, reducing parsing failures in the downstream code step.

## Note on this repository

This is a sanitized, generalized version of a production workflow. All credentials, chat IDs, and company-identifying details have been replaced with placeholders (`ADD_YOUR_...`). To use this workflow, import the JSON into your own n8n instance and configure your own credentials for Outlook, Telegram, and Groq.

## Possible extensions

- Replace the JavaScript JSON-cleaning logic with LangChain's structured output binding for more robust parsing.
- Add a SQL database layer to track win/loss rates and historical pricing.
- Expand into a more general-purpose AI agent capable of dynamically deciding next steps rather than following a fixed sequence.

---

Built by [Najeemur Rahman](https://github.com/YOUR_USERNAME) — AI Automation Engineer focused on LLM-powered workflows, AI agents, and applied deep learning.
