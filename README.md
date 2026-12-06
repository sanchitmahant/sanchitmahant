<div align="center">
  <a href="https://sanchitkaushal.com" target="_blank">
    <img src="./assets/hero-terminal.svg" alt="Sanchit Kaushal — Applied AI & Quantitative Backend Software Engineer" width="100%"/>
  </a>
  <br/><br/>
  <a href="https://sanchitkaushal.com"><img src="https://img.shields.io/badge/LIVE_AI_PORTFOLIO-sanchitkaushal.com-10b981?style=for-the-badge&logo=vercel&logoColor=white" alt="Live AI Portfolio"/></a>
  <a href="https://novoracareer.vercel.app"><img src="https://img.shields.io/badge/NEXT.JS_16_+_WASM-novoracareer.vercel.app-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="NovoraCareer AI"/></a>
  <a href="https://sanchitkaushal.com/assets/Sanchit_Kaushal_Resume.pdf"><img src="https://img.shields.io/badge/1--PAGE_UK_CV-Download_PDF-2563eb?style=for-the-badge&logo=readthedocs&logoColor=white" alt="Resume PDF"/></a>
  <a href="https://linkedin.com/in/sanchitmahant"><img src="https://img.shields.io/badge/LinkedIn-Connect-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</div>

<br/>

<div align="center">
  <img src="./assets/agentic-topology.svg" alt="Fail-Closed Agentic Architecture Topology" width="100%"/>
</div>

### Engineering Focus (London, UK)

- **Current Role:** Assistant AI Software Engineer @ **Omnitech Business Ltd** (MSc Industrial Placement, UK — FastAPI schema validation, structured LLM workflows, synthetic GDPR QA)
- **Prior Enterprise Foundation:** Technical Support Engineer & Workflow Coordinator @ **Wipro Limited** (Dell Technologies Enterprise Storage Account, `Apr 2022 – Sep 2023`)
- **Education:** MSc Computer Science (with Industrial Placement), **University of East London** (`Jan 2025 – Jan 2027`)
- **UK Work Authorization:** Available now for **up to 20 hrs/week** AI Internships & Part-Time Software Engineering; eligible for **40+ hrs/week full-time work after MSc completion (late Jan 2027)** and subsequent **2-Year UK Graduate Route** (`£0` employer visa sponsorship cost).

---

### Interactive Systems & Live Runnable Demonstrations

Every repository ships typed **Pydantic v2 / Zod** schemas, fail-closed validation gates, **FastMCP** (`@mcp.tool()`) servers where applicable, automated test suites (`pytest`, `Vitest`, `Node`), animated demos, and live web interfaces:

| System Repository | Architecture & Engineering Trade-offs | Verified Checks | Dedicated Live App |
| :--- | :--- | :--- | :--- |
| [**`quant-exchange-risk-engine`**](https://github.com/sanchitmahant/quant-exchange-risk-engine) | **Cross-Exchange Arbitrage & Risk OMS:** Closed-form dual-leg greenbook equalization, opposite-back hedging, multi-way dutching edge, Poisson pricing, half-Kelly capping & liquidity/underdog vetoes | `5/5` pytest · FastMCP | [**quant-exchange-risk-engine.vercel.app ↗**](https://quant-exchange-risk-engine.vercel.app) |
| [**`hybrid-rag-fastmcp`**](https://github.com/sanchitmahant/hybrid-rag-fastmcp) | **Agentic Hybrid RAG & Eval Gate:** Okapi BM25 + 3-gram cosine via RRF (`k=60`), bounded cyclic state graph, Luhn PII/injection scanner, numeric provenance guard, SLA router | `8/8` pytest · `1.0` Recall@3 | [**hybrid-rag-fastmcp.vercel.app ↗**](https://hybrid-rag-fastmcp.vercel.app) |
| [**`llm-semantic-cache-gateway`**](https://github.com/sanchitmahant/llm-semantic-cache-gateway) | **LLMOps Cost/Latency Gateway:** SQLite WAL L2 char-trigram semantic cache, `CLOSED`/`OPEN`/`HALF_OPEN` Groq-to-Gemini circuit breaker, OpenAlex grounding & FastMCP tools | `7/7` pytest · `16.37 ms` p50 | [**llm-semantic-cache-gateway.vercel.app ↗**](https://llm-semantic-cache-gateway.vercel.app) |
| [**`ai-automation-dag-engine`**](https://github.com/sanchitmahant/ai-automation-dag-engine) | **Stateful HITL Orchestrator:** Idempotency locks, SQLite WAL state persistence, exponential backoff + Dead-Letter Queue (DLQ) replay, human sign-off on external side-effects | `5/5` pytest | [**ai-automation-dag-engine.vercel.app ↗**](https://ai-automation-dag-engine.vercel.app) |
| [**`NovoraCareer AI`**](https://novoracareer.vercel.app) | **Semantic ATS & Multi-Board Copilot *(MSc CN7000)*:** Next.js 16 + WASM MiniLM cosine vector matching, pure-TS subword fallback, Ashby/Greenhouse direct API resolver, fail-closed PII guards | `18/18` Vitest · `0` TS errs | [**novoracareer.vercel.app ↗**](https://novoracareer.vercel.app/job-copilot) |
| [**`agentic-browser-ats-copilot`**](https://github.com/sanchitmahant/agentic-browser-ats-copilot) | **Shared-Context Browser Copilot *(Active Prototype)*:** Open Shadow-DOM control extraction, value-aware wizard fingerprinting, Turnstile/OTP & sensitive-PII fail-closed halts | `4/4` pytest | [**agentic-browser-ats-copilot.vercel.app ↗**](https://agentic-browser-ats-copilot.vercel.app) |
| [**`voice-vad-gateway`**](https://github.com/sanchitmahant/voice-vad-gateway) | **Real-Time Voice DSP Gateway:** 8 kHz G.711 mu-law ↔ PCM16 codec, RMS/dBFS/ZCR VAD gating, odd-byte frame rejection, WebSocket streaming & Twilio HMAC auth | `5/5` pytest · `0.088 ms` p50 | [**voice-vad-gateway.vercel.app ↗**](https://voice-vad-gateway.vercel.app) |
| [**`uk-sponsor-mcp`**](https://github.com/sanchitmahant/uk-sponsor-mcp) | **GOV.UK Licensed Sponsor Index & FastMCP:** Normalized SQLite ETL (`Ltd`/`Limited`/`LLP`) across `126,718` UK Home Office sponsors with deterministic fuzzy fallback | `3/3` pytest · `126k` rows | [**uk-sponsor-mcp.vercel.app ↗**](https://uk-sponsor-mcp.vercel.app) |
| [**`ai-video-demo-studio`**](https://github.com/sanchitmahant/ai-video-demo-studio) | **Programmatic Video Pipeline:** Pydantic storyboards, `edge-tts` WordBoundary ASS captions, ambient chord synthesis, UI screenshot compositing & FFmpeg H.264/AAC encoding | `3/3` pytest · MP4 Studio | [**ai-video-demo-studio.vercel.app ↗**](https://ai-video-demo-studio.vercel.app) |
| [**`tabpulse-mv3`**](https://github.com/sanchitmahant/tabpulse-mv3) | **Chrome MV3 DOM Diff & Rate-Limit Shield:** FNV-1a structural hashing, minimum cooldown enforcement & fail-closed CAPTCHA/429 circuit breaker | `5/5` Node tests | [**tabpulse-mv3.vercel.app ↗**](https://tabpulse-mv3.vercel.app) |

---

### Core Stack

<p>
  <img src="https://img.shields.io/badge/Python_3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/FastMCP-111827?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="FastMCP"/>
  <img src="https://img.shields.io/badge/Pydantic_v2-E92063?style=flat-square&logo=pydantic&logoColor=white" alt="Pydantic"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js"/>
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright"/>
  <img src="https://img.shields.io/badge/SQLite_WAL-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg"/>
</p>
