<a href="https://vaibhav-kaul.web.app">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.png" />
    <img alt="Vaibhav Kaul, full stack software developer: I build products end to end." src="./assets/banner-light.png" width="100%" />
  </picture>
</a>

### Full stack software developer · React, Next.js, Node.js, TypeScript, Python, AWS

I've spent 2+ years shipping delivery, e-commerce and real-time voice products to production, from React and Next.js front ends down to the APIs, databases and AWS infrastructure behind them. Most of that code lives in private company repositories, so the evidence is summarised below and the full case studies, with architecture diagrams, are on my portfolio.

**[Portfolio](https://vaibhav-kaul.web.app)** · [LinkedIn](https://www.linkedin.com/in/vaibhav-kaul-448889246/) · [Resume](https://vaibhav-kaul.web.app/resume.pdf) · [Email](mailto:shivamkaul11@gmail.com)

## What I've shipped

| Result | Project | How |
| :--- | :--- | :--- |
| **~2s → ~200ms**<br>catalog APIs, 10× faster | Easy Cater | Removed redundant database calls from the request path. No new infrastructure. |
| **Minutes → under 5s**<br>bulk imports, ~90% less time | ProtectALL | Validated CSV ingestion feeding one warranty-pricing core for Shopify, BigCommerce and WooCommerce. |
| **Real-time voice**<br>two-way, over WebSockets | VoiceNow | VAD → STT → LLM → TTS streaming pipeline, RAG on PGVector, and a private TypeScript SDK for embedding it. |
| **4 channels, 1 layer** | XUnified | WhatsApp, Facebook, Instagram and Telegram behind one channel layer, routed to GPT, Gemini or Dialogflow agents. |

## Now

Full stack software developer at **Easy Cater**: the delivery platform, GIS routing, live driver tracking and the order state machine shared by the User, Merchant and Delivery apps.

## Own projects

- **Burrow**: a self-hosted pipeline that turns PDFs, Word files and spreadsheets into vector data with local models, so documents never leave your servers. FastAPI, Redis Streams, Postgres with pgvector, Docling, and a React dashboard with live progress.
- **Voxia**: self-hosted voice agents on open models. Browser calls over WebRTC, turn detection, speech to text, LLM and text to speech, with workspaces, API keys, call transcripts, signed webhooks and a Next.js dashboard.
- **MessPilot**: an offline Android app for mess and tiffin owners: 1-tap meal marking, automatic monthly bills as PDFs, WhatsApp dues reminders with a UPI link, in English, Hindi and Gujarati.
- **ingest-ai**: a TypeScript library that turns PDF, Word, HTML, Markdown, CSV and JSON files into clean chunks for RAG, with page numbers, heading paths and stable ids.
- **serverless-eventbridge-scheduler-local**: a Serverless Framework plugin that runs AWS EventBridge Scheduler jobs on your own machine, with retries and a local Scheduler API.

- **[WebMemoir](https://chromewebstore.google.com/detail/webmemoir/kfipipfcamkmcghbbaendjaohmlnfcmc)**: a Chrome extension to capture and organise your web browsing memories.
- **[Customer data ingestion pipeline](https://github.com/SVK04/customer-data-ingestion-pipeline)**: Flask → FastAPI → PostgreSQL, with paginated fetching and idempotent upserts, all in Docker.
- **Society Sync**: a multi-tenant society management platform with role-based access and an immutable billing ledger.

## Stack

- **APIs & services:** Node.js · TypeScript · Python · FastAPI · Express · REST · WebSockets
- **Data:** PostgreSQL · PGVector · Redis · Prisma
- **Cloud:** AWS Lambda · API Gateway · S3 · RDS · EventBridge · Docker · GitHub Actions
- **AI:** LangChain · RAG · GPT-4o · Gemini · STT / TTS
- **Frontend:** React · Next.js · Tailwind CSS
