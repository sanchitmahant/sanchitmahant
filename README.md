### Hi, I'm Sanchit Kaushal (`@sanchitmahant`)

**Applied AI & Backend Systems Engineer** focused on **Agentic AI Orchestration, Hybrid RAG, Model Context Protocol (`FastMCP`) Tooling, Automated AI Evals, and Low-Latency Voice/Automation Pipelines** (**Python · FastAPI · Pydantic v2 · TypeScript · SQLite**).

- **Current Role:** Assistant AI Software Engineer (Industrial Placement) @ **Omnitech Business Ltd** (UK, Jun 2026 – Jan 2027)
- **Prior Experience:** Technical Support Engineer & Workflow Coordinator @ **Wipro Limited** (Dell Technologies Enterprise Storage Account, Apr 2022 – Sep 2023)
- **Education:** MSc Computer Science (with Industrial Placement), **University of East London** (CAS course end: **22 Jan 2027**)
- **Availability:** **20 hrs/week UK AI Internships / Part-Time Engineering now** (during MSc studies), eligible for **40+ hrs/week Full-Time work after CAS course end (22 January 2027)** and subsequent **2-Year UK Graduate Route** (&pound;0 immediate employer sponsorship fee), plus India & Global Remote
- **Live Interactive Portfolio:** [sanchitkaushal.com](https://sanchitkaushal.com) · **Semantic ATS & Job Copilot:** [novoracareer.vercel.app](https://novoracareer.vercel.app)

---

### Pinned Engineering Systems (Tested, Verified & Runnable Web UIs)

| Repository | Architecture Focus | Verification & Live Surface |
| :--- | :--- | :--- |
| [`hybrid-rag-fastmcp`](https://github.com/sanchitmahant/hybrid-rag-fastmcp) | **Agentic RAG, Faithfulness Evals & FastMCP:** Okapi BM25 + subword TF-IDF RRF (`k=60`), bounded cyclic state graph, Luhn PII & injection firewall, numeric fidelity check, SLA model router & SSE | `8/8` pytest · `1.0` Recall@3 benchmark · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/hybrid-rag-studio/) |
| [`llm-semantic-cache-gateway`](https://github.com/sanchitmahant/llm-semantic-cache-gateway) | **Semantic Cache & Multi-Provider Failover Gateway:** L2 char-trigram SQLite WAL semantic caching, Luhn PII redaction, `CLOSED`/`OPEN`/`HALF_OPEN` Groq-to-Gemini circuit breaker, OpenAlex grounding & FastMCP tools | `7/7` pytest · `50/50` paraphrase hits (`16.373 ms` p50) · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/llm-gateway-studio/) |
| [`ai-automation-dag-engine`](https://github.com/sanchitmahant/ai-automation-dag-engine) | **AI Automation Orchestrator & HITL Gate:** Stateful SQLite WAL DAG runner, idempotency locks, exponential retry backoff, Dead-Letter Queue (DLQ) replay, HITL pause/approve on irreversible actions & Crossref verifier | `5/5` pytest · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/ai-automation-studio/) |
| [`agentic-browser-ats-copilot`](https://github.com/sanchitmahant/agentic-browser-ats-copilot) | **Multi-ATS Browser Copilot *(Active Prototype)*:** Context-engineered form planner across Shadow-DOM inputs/selects/button groups, fail-closed sensitive PII & Turnstile halt gates, direct Ashby/Greenhouse resolver & verified bullet re-ranking | `4/4` pytest · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/browser-agent-studio/) |
| [`ai-video-demo-studio`](https://github.com/sanchitmahant/ai-video-demo-studio) | **Programmatic Video & Narration Studio:** Pydantic storyboards, `edge-tts` WordBoundary millisecond ASS subtitles, stereo chord synthesis, live UI screenshot compositing, FFmpeg H.264/AAC encoding & FFprobe verification | `3/3` pytest · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/video-demo-studio/) |
| [`voice-vad-gateway`](https://github.com/sanchitmahant/voice-vad-gateway) | **Voice AI Telephony & VAD DSP Gateway:** Real-time 8 kHz G.711 mu-law <-> PCM16 codec, RMS/dBFS/ZCR speech gating, odd-byte rejection, WebSocket `/media` stream & fail-closed Twilio HMAC auth | `5/5` pytest · WebSocket Lab on [sanchitkaushal.com](https://sanchitkaushal.com/apps/voice-vad-lab/) |
| [`uk-sponsor-mcp`](https://github.com/sanchitmahant/uk-sponsor-mcp) | **Production FastMCP Tool Server & Normalized ETL:** GOV.UK Licensed Sponsors CSV ETL, legal-suffix normalization (`Ltd`/`Limited`/`LLP`/`PLC`), indexed SQLite store & `@mcp.tool()` verification | `3/3` pytest · Live `126,718`-row demo on [sanchitkaushal.com](https://sanchitkaushal.com/apps/uk-sponsor-explorer/) |
| [`tabpulse-mv3`](https://github.com/sanchitmahant/tabpulse-mv3) | **Chrome MV3 Telemetry & DOM Change Extension:** FNV-1a structural DOM hashing, exponential cooldown floors, CAPTCHA/429 anomaly halt & React/Vite alert UI | `5/5` Node tests · Live on [sanchitkaushal.com](https://sanchitkaushal.com/apps/tabpulse-studio/) |

---

### Core Engineering Principles
- **Fail-Closed Design:** Unverified claims abstain (`NO_GROUNDED_MATCH`), ungrounded metrics block (`HOLD_UNGROUNDED`), irreversible external actions park for human sign-off (`AWAITING_HUMAN_APPROVAL`), and malformed audio/webhooks fail cleanly before model invocation.
- **Measurable Reliability:** Every pinned repository ships typed Pydantic v2 contracts, automated `pytest` verification, CI workflows, a `Dockerfile`, and an interactive local/Vercel web interface.
