<div align="center">
  <a href="https://sanchitkaushal.com" target="_blank">
    <img src="./assets/hero-terminal.svg" alt="Sanchit Kaushal — Applied AI &amp; Backend Software Engineer" width="100%"/>
  </a>
  <br/><br/>
  <a href="https://sanchitkaushal.com"><img src="https://img.shields.io/badge/LIVE_PORTFOLIO-sanchitkaushal.com-2563eb?style=for-the-badge" alt="Live AI Portfolio"/></a>
  <a href="https://sanchitkaushal.com/assets/Sanchit_Kaushal_Resume.pdf"><img src="https://img.shields.io/badge/1--PAGE_UK_CV-Download_PDF-0f172a?style=for-the-badge" alt="Resume PDF"/></a>
  <a href="https://linkedin.com/in/sanchitmahant"><img src="https://img.shields.io/badge/LinkedIn-sanchitmahant-0a66c2?style=for-the-badge" alt="LinkedIn"/></a>
</div>

<br/>

<div align="center">
  <img src="./assets/agentic-topology.svg" alt="Fail-Closed Agentic Architecture Topology" width="100%"/>
</div>

### Engineering Focus & Ownership Boundary (London, UK)

- **Applied AI Portfolio (100% Independent MIT Open-Source):** Every repository below and every `.vercel.app` live product was designed, built, tested, and deployed independently—with **zero ownership or code overlap** with any current or past employer.
- **Employment History:** Industrial placement as Assistant AI Software Engineer @ **Omnitech Business Ltd** (UK — FastAPI input validation schemas, structured LLM JSON prompting, synthetic GDPR QA, multi-viewport QA) & prior Technical Support Engineer / Workflow Coordinator @ **Wipro Limited** (Dell Technologies Enterprise Storage, `Apr 2022 – Sep 2023`).
- **Education & UK Work Authorization:** MSc Computer Science, **University of East London** (`Jan 2025 – Jan 2027`). Eligible now for **up to 20 hrs/week** UK AI Internships / Part-Time Engineering; eligible for **40+ hrs/week full-time roles upon MSc completion from late Jan 2027** and subsequent **2-Year UK Graduate Route** (`£0` immediate employer sponsorship cost).

---

### Standalone Live Products & Open-Source Repositories

Every repository ships typed **Pydantic v2 / Zod** schemas, fail-closed boundaries, automated test suites (`51` MIT tests + `18` MSc Vitest), animated walkthrough GIFs, and dedicated **visually distinct** `.vercel.app` deployments:

| Repository | Architecture, Trade-Offs & Docker / Local Stack | Verified Tests | Dedicated Live Product |
| :--- | :--- | :--- | :--- |
| [**`hybrid-rag-fastmcp`**](https://github.com/sanchitmahant/hybrid-rag-fastmcp) | **Hybrid RAG & Faithfulness Studio:** Okapi BM25 + 3-gram cosine via RRF (`k=60`), cyclic critic state graph, Luhn PII/injection guard, numeric provenance checks (`HOLD_UNGROUNDED`), live Gemini/Groq synthesis | `9/9` pytest · `1.0` Recall@3 | [**hybrid-rag-fastmcp.vercel.app ↗**](https://hybrid-rag-fastmcp.vercel.app) |
| [**`llm-semantic-cache-gateway`**](https://github.com/sanchitmahant/llm-semantic-cache-gateway) | **LLMOps Gateway + Ollama + n8n:** SQLite WAL char-trigram semantic cache, `CLOSED`/`OPEN`/`HALF_OPEN` Groq-to-Gemini failover, **local Ollama tier**, **`docker-compose.ollama-n8n.yml`**, OpenAlex RAG | `8/8` pytest · `16.37 ms` p50 | [**llm-semantic-cache-gateway.vercel.app ↗**](https://llm-semantic-cache-gateway.vercel.app) |
| [**`ai-automation-dag-engine`**](https://github.com/sanchitmahant/ai-automation-dag-engine) | **Stateful HITL Orchestrator + n8n Docker:** Idempotency locks, SQLite WAL state checkpoints, backoff + DLQ replay, Crossref DOI checks, **`docker-compose.n8n-ollama.yml`** & n8n JSON exporter | `5/5` pytest | [**ai-automation-dag-engine.vercel.app ↗**](https://ai-automation-dag-engine.vercel.app) |
| [**`agentic-browser-ats-copilot`**](https://github.com/sanchitmahant/agentic-browser-ats-copilot) | **Multi-ATS Copilot & Shadow-DOM Simulator:** Split-screen DOM form planner, direct Ashby/Greenhouse resolver, fail-closed Turnstile/National Insurance gates, grounded Gemini bullet fit | `5/5` pytest | [**agentic-browser-ats-copilot.vercel.app ↗**](https://agentic-browser-ats-copilot.vercel.app) |
| [**`uk-sponsor-mcp`**](https://github.com/sanchitmahant/uk-sponsor-mcp) | **Full GOV.UK Licensed Sponsor Index & FastMCP:** Legal-suffix normalization (`Ltd`/`Limited`/`LLP`) across **`126,718` UK Home Office rows** via bundled `.db.gz` SQLite index & `@mcp.tool()` JSON API | `3/3` pytest · `126,718` rows | [**uk-sponsor-mcp.vercel.app ↗**](https://uk-sponsor-mcp.vercel.app) |
| [**`tabpulse-mv3`**](https://github.com/sanchitmahant/tabpulse-mv3) | **Chrome MV3 Pro Auto-Refresher & Gemini AI:** Free Screen Wake Lock (`chrome.power`), Custom Scripts, Autostart URL globs, FNV-1a DOM diffing, HTTP 429 guard & live Gemini `/api/ai-rule` | `8/8` Node tests · MV3 `v2.1` | [**tabpulse-mv3.vercel.app ↗**](https://tabpulse-mv3.vercel.app) |
| [**`voice-vad-gateway`**](https://github.com/sanchitmahant/voice-vad-gateway) | **Hardware DSP Rack & Voice VAD Gateway:** `8 kHz` G.711 mu-law ↔ PCM16 codec, RMS/dBFS/ZCR voice gating, 24-frame burst strip, odd-byte frame rejection & Twilio HMAC-SHA1 check | `5/5` pytest · `0.088 ms` p50 | [**voice-vad-gateway.vercel.app ↗**](https://voice-vad-gateway.vercel.app) |
| [**`quant-exchange-risk-engine`**](https://github.com/sanchitmahant/quant-exchange-risk-engine) | **Arbitrage & Pre-Trade OMS Terminal:** Dual-leg greenbook equalization, interactive exit-odds P&L curve, multi-way dutching, Poisson pricing, half-Kelly capping & liquidity/drawdown vetoes | `5/5` pytest · FastMCP | [**quant-exchange-risk-engine.vercel.app ↗**](https://quant-exchange-risk-engine.vercel.app) |
| [**`ai-video-demo-studio`**](https://github.com/sanchitmahant/ai-video-demo-studio) | **Programmatic Video NLE Studio:** Pydantic storyboards, `edge-tts` WordBoundary ASS karaoke captions, ambient stereo synthesis, Chromium capture & FFprobe stream checks | `3/3` pytest · `11` MP4s | [**ai-video-demo-studio.vercel.app ↗**](https://ai-video-demo-studio.vercel.app) |
| **Semantic ATS Platform *(MSc CN7000)*** | **Full-Stack Career Alignment Engine *(Private Dissertation Repo)*:** Next.js 16 + WASM MiniLM cosine scoring, subword fallback, Ashby/Greenhouse board lookup & Zod schema locks | `18/18` Vitest · `0` TS errs | [**sanchitkaushal.com/apps/novora-ats ↗**](https://sanchitkaushal.com/apps/novora-ats/) |

---

### Core Architecture Matrix

| Layer | Technologies & Patterns Used |
| :--- | :--- |
| **Contracts & Guardrails** | Python 3.12 · FastAPI · Pydantic v2 · FastMCP (`@mcp.tool()`) · TypeScript · Zod · Luhn & PII/Injection Firewalls |
| **Retrieval & LLMOps** | Okapi BM25 · Character-Trigram TF-IDF · Reciprocal Rank Fusion (`k=60`) · SQLite WAL Semantic Cache · Circuit Breakers |
| **Self-Hosted & Cloud Inference** | Docker Compose · n8n Webhook Automation · Local Ollama (`11434`) · Gemini Flash-Lite · Groq (`openai/gpt-oss-20b`) |
| **Browser, Audio, Media & CI** | Chrome Manifest V3 (`chrome.power`) · Playwright Async · ITU-T G.711 mu-law DSP · FFmpeg + Edge-TTS · Pytest / Vitest / Node Test |
