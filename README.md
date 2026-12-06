<div align="center">
  <img src="assets/hero-terminal.svg" alt="Sanchit Kaushal — Applied AI Systems Engineer" width="100%" />
</div>

<p align="center">
  <a href="https://sanchitkaushal.com/"><strong>Interactive Portfolio</strong></a> ·
  <a href="https://sanchitkaushal.com/apps/interview-prep/"><strong>Architecture Defense Playbook</strong></a> ·
  <a href="https://www.linkedin.com/in/sanchitmahant/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:sanchitkaushal280@gmail.com"><strong>Email</strong></a>
</p>

---

Applied **AI Software Engineer & MSc Computer Science (London)** focused on **grounded retrieval (`BM25 + RRF k=60 + Stage-2 Reranker`)**, **multi-provider inference gateways (`Groq -> Gemini -> local Ollama`)**, **OpenTelemetry-style tracing**, and **fail-closed Pydantic v2 tool contracts**.

> **UK Work Authorization:** Right to work immediately **20 hrs/week PAYE** now; **40+ hrs/week full-time** upon MSc completion in **late January 2027** (**2-Year UK Graduate Route**, £0 immediate visa sponsor fee).

---

## Core Architecture Diagram

<div align="center">
  <img src="assets/agentic-topology.svg" alt="Agentic Fail-Closed Topology" width="100%" />
</div>

Aligned to Anthropic's ***Building Effective Agents*** production engineering practices:
- **Deterministic Routing & Circuit Breakers** (`llm-semantic-cache-gateway`) with SQLite WAL L2-trigram caching, Luhn PII scrubbing, local Ollama fallback, and `/v1/traces` telemetry spans.
- **Evaluator-Optimizer Retrieval & Abstention** (`hybrid-rag-fastmcp`) pairing Okapi BM25 + char-trigram RRF (`k=60`), Stage-2 bigram-proximity reranking, numeric provenance gates, and **32-case golden evaluations** (`1.00` Recall@3, `1.00` OOD Abstention).
- **Stateful Workflows with Human Oversight** (`ai-automation-dag-engine`) enforcing HITL pause/resume gates, Dead Letter Queue exponential backoff, Crossref DOI grounding, and self-hosted **n8n + Ollama Docker Compose**.

---

## Flagship Production AI Systems (Runnable on Vercel + Verified Offline Suites)

| Repository & Live Demo | Core Engineering & Anthropic Pattern | Measured Verification |
| --- | --- | --- |
| **[hybrid-rag-fastmcp](https://github.com/sanchitmahant/hybrid-rag-fastmcp)** · [`Live Studio`](https://hybrid-rag-fastmcp.vercel.app/) | Okapi BM25 + 3-gram cosine (`RRF k=60`), Stage-2 cross-signal reranker, PII/injection firewall, cyclic `max_hops` graph, FastMCP stdio/SSE | **11/11 Pytest** · **32-Case Golden Eval (`1.00` Recall@3 / `1.00` OOD)** · `1.42ms` p50 |
| **[llm-semantic-cache-gateway](https://github.com/sanchitmahant/llm-semantic-cache-gateway)** · [`Live Gateway`](https://llm-semantic-cache-gateway.vercel.app/) | SQLite WAL semantic cache, Groq -> Gemini -> local **Ollama** circuit-breaker chain, OpenTelemetry-style `/v1/traces`, n8n + Ollama Docker Compose | **9/9 Pytest** · **50/50 Semantic Cache Probe Hits** (`35.85ms` p50) |
| **[ai-automation-dag-engine](https://github.com/sanchitmahant/ai-automation-dag-engine)** · [`Live DAG`](https://ai-automation-dag-engine.vercel.app/) | 5-node stateful orchestrator (`HITL` pause/approve/reject gates, DLQ exponential backoff, Crossref grounding, `n8n` webhook export) | **5/5 Pytest** · Self-Hosted n8n + Ollama `docker-compose.n8n-ollama.yml` |
| **[agentic-browser-ats-copilot](https://github.com/sanchitmahant/agentic-browser-ats-copilot)** · [`Live Copilot`](https://agentic-browser-ats-copilot.vercel.app/) | Autonomous Playwright Shadow-DOM portal resolver (`Greenhouse`/`Lever`/`Ashby`), anti-bot/Turnstile fail-closed halts, PII egress gate | **5/5 Pytest** · Zero unverified submission claims (`SIZED_NOT_PLACED`) |

### Specialized Systems & Applied Tooling

| Repository & Live Demo | Focus Domain | Verification |
| --- | --- | --- |
| **[voice-vad-gateway](https://github.com/sanchitmahant/voice-vad-gateway)** · [`Live DSP Rack`](https://voice-vad-gateway.vercel.app/) | 8 kHz G.711 mu-law -> PCM decoder, RMS energy (`dBFS`) & ZCR Voice Activity Detection, Twilio HMAC-SHA1 WebSocket gate | **5/5 Pytest** · `0.0875ms` p50 frame latency |
| **[quant-exchange-risk-engine](https://github.com/sanchitmahant/quant-exchange-risk-engine)** · [`Live Risk Desk`](https://quant-exchange-risk-engine.vercel.app/) | Pre-trade liquidity & exposure checks, two-account opposite-back greenbook hedging, Kelly sizing, bivariate Poisson engine | **5/5 Pytest** · Strict Pydantic order boundaries |
| **[tabpulse-mv3](https://github.com/sanchitmahant/tabpulse-mv3)** · [`Live Console`](https://tabpulse-mv3.vercel.app/) | Manifest V3 DOM monitor & FNV-1a diffing, Wake Lock keep-awake, autostart globs, CAPTCHA/429 circuit halts, Gemini rule compiler | **8/8 Node Tests** · Clean Vite production bundle |
| **[ai-video-demo-studio](https://github.com/sanchitmahant/ai-video-demo-studio)** · [`Live NLE Timeline`](https://ai-video-demo-studio.vercel.app/) | Scene-locked Chromium screenshot orchestration, neural TTS pacing, FFmpeg video storyboard validator | **3/3 Pytest** · Timeline duration & asset schema checks |

<sub>Secondary MCP data module: [uk-sponsor-mcp](https://github.com/sanchitmahant/uk-sponsor-mcp) (compressed GOV.UK Skilled Worker SQLite + FastMCP search module, 3/3 Pytest).</sub>

---

## Visual System Walkthroughs (`assets/demo.gif`)

| Hybrid RAG + Stage-2 Reranker | LLM Semantic Cache + `/v1/traces` | Agentic Workflow DAG + n8n |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/sanchitmahant/hybrid-rag-fastmcp/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/llm-semantic-cache-gateway/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/ai-automation-dag-engine/main/assets/demo.gif" width="270" /> |

| Agentic Browser Copilot | Voice VAD Telephony DSP | Quant Exchange Risk Desk |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/sanchitmahant/agentic-browser-ats-copilot/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/voice-vad-gateway/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/quant-exchange-risk-engine/main/assets/demo.gif" width="270" /> |

---

## Core Engineering Stack

- **LLM & Retrieval:** Okapi BM25, Character N-Gram Embeddings, Reciprocal Rank Fusion (`k=60`), Stage-2 Proximity Reranking, Groq (`gpt-oss-20b`), Google Gemini (`gemini-flash-lite`), Local Ollama, FastMCP (`stdio` / SSE), Golden Regression Evals, OpenTelemetry-style Trace Spans
- **Backends & Orchestration:** Python 3.12+, FastAPI, Pydantic v2, SQLite WAL, n8n + Docker Compose, Node.js, Playwright, Chrome Manifest V3
- **Safety & Reliability:** Prompt-Injection Scanning, Luhn/UK-Phone PII Firewall, Circuit Breakers (`CLOSED / OPEN / HALF_OPEN`), Numeric Provenance Verification, Fail-Closed Trading & ATS Halts
