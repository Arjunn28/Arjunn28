# Hey, I'm Arjun 👋

I'm a Data Analyst with 3 years in production AI and data systems at Target Corporation, transitioning into AI Engineering. I build things that actually run: autonomous agents, hybrid RAG pipelines, multimodal document tools, all deployed on real infrastructure, all at zero cost.

---

## What I've built

### 🤖 [Sentinel AI](https://github.com/Arjunn28/retail-agent) — Autonomous Retail Intelligence Agent
An agent that wakes up every hour, queries a retail database, runs z-score anomaly detection across 10 products and sends formatted HTML email alerts. No user trigger. No manual input. It just runs.

Key design decision: Python pre-computes all metrics before the LLM ever sees the data. The LLM writes the narrative, Python does the arithmetic. Zero hallucination.

`FastAPI` `APScheduler` `Groq (Llama 3.3 70B)` `SQLite` `React` `Recharts` `Render` `Vercel`

→ [Live Demo](https://sentinel-ai-agent.vercel.app/)

---

### 📄 [DocCypher](https://github.com/Arjunn28/doc-cypher) — Hybrid RAG Document Intelligence
Not your standard RAG. Combines BM25 keyword search with dense vector retrieval, merges results using Reciprocal Rank Fusion and re-ranks with a lightweight keyword overlap scorer. Runs under 200MB RAM on Render's free tier.

`FastAPI` `ChromaDB` `BM25` `HuggingFace Inference API` `RRF` `React`

→ [Live Demo](https://doc-cypher.vercel.app)

---

### 🧾 [SnapIQ](https://github.com/Arjunn28/snap-iq) — Multimodal Vision Document Tool
Upload a receipt or invoice, get back structured JSON and a plain-English summary. Uses OpenRouter's auto-routing to pick the best available vision model at runtime.

`FastAPI` `OpenRouter` `Multimodal LLM` `React` `Vercel`

→ [Live Demo](https://snap-iq.vercel.app)

---

### 📊 [RetailIQ Copilot](https://github.com/Arjunn28/retail-iq-copilot) — Natural Language to SQL
Ask a retail analytics question in plain English, get back SQL, results and a summary. The project that started the portfolio.

`FastAPI` `MySQL` `LLM` `React`

---

## Stack

**Languages:** Python, JavaScript, TypeScript, SQL

**AI/ML:** LLM orchestration, RAG pipelines, agentic systems, anomaly detection, prompt engineering

**Backend:** FastAPI, SQLAlchemy, SQLite, MySQL, APScheduler

**Frontend:** React, Next.js 14, Vite, Recharts, Framer Motion

**Infrastructure:** Render, Vercel, HuggingFace Inference API, Groq, OpenRouter, ChromaDB

---

## Currently

- Wrapping up loose ends on the portfolio before the UT Austin MS program starts
- Exploring multi-agent orchestration patterns
- Open to **AI Engineer, ML Engineer and SWE roles** in the US (available from Summer 2026)

---

## Let's connect

[🌐 Portfolio](https://ai-with-arjun.vercel.app) &nbsp;|&nbsp; [💼 LinkedIn](https://www.linkedin.com/in/arjun-an/) &nbsp;|&nbsp; [📬 Email](mailto:arjunan28@gmail.com)
