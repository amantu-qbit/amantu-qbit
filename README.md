# Hi, I'm Amantu Khan 👋

**Backend, DevOps and AI engineer.** I build AI-integrated backends, multi-tenant SaaS platforms and WhatsApp / SMS messaging infrastructure, all self-hosted on Docker. I mostly work in Python, FastAPI, Node.js and TypeScript.

**Open to freelance and contract work.** Email [amantu.khan2013@gmail.com](mailto:amantu.khan2013@gmail.com) · [amantukhan.com](https://amantukhan.com) · [Portfolio](https://amantu-qbit.github.io)

## 🔬 Research

### [Do LLM essay graders pay for words that say nothing?](experiments/llm-grader-length-bias)

A reproducible LLM-as-a-judge experiment: 11 graders, 120 human-scored essays, 15,840 grades. Small graders **raise** the grade when an essay is padded with sentences that say nothing. Claude, GPT, Gemini, DeepSeek and others **lower** it by 0.7–1.4 points, which is 2–9× what they take off for deleting 40% of the essay's argument. Telling the grader to ignore length barely helps.

<a href="experiments/llm-grader-length-bias"><img src="experiments/llm-grader-length-bias/figure.png" width="100%" alt="Two charts. Small graders give padded essays a higher grade. Strong graders give them a lower grade, and deduct more for padding than for cutting 40% of the essay."></a>

## 🛠️ Open source

- **[Palworld Server Manager](https://github.com/amantu-qbit/palworld-server-manager)**: desktop control panel for Palworld dedicated servers. Live dashboard, world map, player management, command console and save-file tools that back up before every change. *Tauri v2, React, TypeScript, Rust.*
- **[LingoLens](https://github.com/amantu-qbit/LingoLens)**: offline screen-translation overlay for Windows. On-device OCR finds Chinese text in any window and draws the English translation in place, in about 35–85 ms. *C#, .NET 10, WPF, ONNX Runtime.*
- **[Discord Server Stats Bot](https://github.com/amantu-qbit/discord-server-stats-bot)**: live server statistics with charts, moderation tools, music playback and a web control panel. *Node.js, discord.js 14, Socket.IO.*

<a href="https://github.com/amantu-qbit/palworld-server-manager"><img src="https://raw.githubusercontent.com/amantu-qbit/palworld-server-manager/main/docs/screenshots/dashboard.png" width="100%" alt="Palworld Server Manager dashboard: server FPS, uptime, players online and frame time"></a>

## 💼 Selected work (closed source)

- **[Maatha Khulo](https://maathakhulo.com)**: a browser game that teaches Python, SQL, Rust, hardware and MATLAB-compatible code, with a checked exercise behind every step. *Next.js, Express, SQLite, Docker.*
- **SalesLeon**: multi-tenant AI commerce platform. Conversational AI takes orders and answers customers on WhatsApp, TikTok, Facebook and the web, and one backend serves many brands. *Python 3.12, FastAPI, OpenAI, Claude, Gemini.*
- **AmirusSMS**: bulk SMS platform with campaigns, provider failover, queueing and delivery analytics. *Next.js, Node.js, Twilio, Docker.*
- **Amirus Studio**: studio website and brand system. A runtime theme engine swaps colour palettes and logos without a rebuild. *SvelteKit 2, Svelte 5.*
- **Game Account Manager**: web app for managing shared game accounts (credentials, skins, battle passes, ban status) with an audit trail. *Next.js, TypeScript, PostgreSQL.*

## 🎮 FiveM scripts

Commercial Lua scripts for QBCore, ESX and standalone servers, sold on Tebex at **[fivemscripthub.com](https://fivemscripthub.com/)**. They all run on one shared `fsh-lib` bridge that detects the framework and 9+ inventory systems, so one codebase works on any server. The catalog covers crafting, weapon tuning, vehicle stashes and roleplay economy systems.

## 🧰 Stack

- **Backend:** Python, FastAPI, Node.js, TypeScript, PostgreSQL, Redis, BullMQ, Prisma
- **AI:** OpenAI, Anthropic Claude, Google Gemini, RAG, LLM-as-a-judge evaluation, PyTorch, Hugging Face
- **DevOps:** Docker, Coolify, Traefik, GitHub Actions, Cloudflare, Grafana, Loki, Prometheus, Sentry
- **Messaging and payments:** WhatsApp Cloud API, Meta Graph API, TikTok, Twilio, Stripe
- **Also:** Rust and Tauri, C# and .NET, Next.js, SvelteKit, Lua

<details>
<summary><b>How I architect a multi-tenant AI backend</b></summary>

<br>

Tenants are isolated at every layer, LLM calls go through a policy gate, and messages fan out to channels through a durable queue.

```mermaid
flowchart LR
    A([Client / Channel]) --> B[API Gateway]
    B --> C{{Tenant Router}}
    C --> D[(Postgres · RLS)]
    C --> E[LLM Orchestrator]
    E --> F[OpenAI]
    E --> G[Anthropic]
    E --> M[Gemini]
    C --> H[[Queue]]
    H --> I[Webhook Dispatch]
    H --> J[Provider Fanout]
    C --> K[Billing · Stripe]
    L[Observability] -.-> B
    L -.-> C
    L -.-> E
    L -.-> H
```

</details>
