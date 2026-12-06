<div align="center">
  <img src="assets/hero-terminal.svg" alt="Sanchit Kaushal — Applied AI Systems & Reliability Engineer" width="100%" />
</div>

<p align="center">
  <a href="https://sanchitkaushal.com/"><strong>Interactive Portfolio</strong></a> ·
  <a href="https://sanchitkaushal.com/apps/interview-prep/"><strong>Architecture Defense &amp; ADRs</strong></a> ·
  <a href="https://www.linkedin.com/in/sanchitmahant/"><strong>LinkedIn</strong></a> ·
  <a href="mailto:sanchitkaushal280@gmail.com"><strong>Email</strong></a>
</p>

---

Applied **AI Software Engineer & MSc Computer Science (London)** building **eval-driven, fail-closed AI infrastructure**: self-healing structured output pipelines, Stage-2 reranked hybrid retrieval, multi-provider inference gateways (`Groq -> Gemini -> local Ollama`), OpenTelemetry-style trace spans, and hard ablation suites proving **what broke, why each layer exists, and how it was fixed**.

> **UK Work Authorization:** Right to work immediately **20 hrs/week PAYE** now; **40+ hrs/week full-time** upon MSc completion in **late January 2027** (**2-Year UK Graduate Route**, £0 immediate sponsor fee).

---

## Core Architecture Diagram & Engineering Philosophy

<div align="center">
  <img src="assets/agentic-topology.svg" alt="Agentic Fail-Closed Topology" width="100%" />
</div>

Aligned with Stanford/Anthropic/Hamel Husain/Chip Huyen production AI standards (**Evals as System Design**, **Ablations over Intuition**, and Anthropic's ***Building Effective Agents***):
- **Structured Repair + Guardrails First** (`llm-eval-and-repair-lab`): Replaces fragile `json.loads()` wrappers with Pydantic v2 business math invariants (`qty*unit_price == line_total`, `subtotal+tax == grand_total`), numeric provenance checks, pre-model injection blocking, and bounded validation-feedback retry loops.
- **Abstention & Stage-2 Retrieval Fusion** (`hybrid-rag-fastmcp`): Pairs Okapi BM25 + 3-gram cosine (`RRF k=60`) with a deterministic Stage-2 bigram-proximity reranker, numeric provenance firewall, and a **4-way hard-distractor ablation suite**.
- **Resilient Gateway Routing & Observability** (`llm-semantic-cache-gateway`): SQLite WAL L2-n-gram semantic caching, `CLOSED -> OPEN -> HALF_OPEN` failover (`Groq -> Gemini -> local Ollama`), and OpenTelemetry-style trace spans (`GET /v1/traces`).

---

## Measured Empirical Ablation Results (Proving Every Architectural Layer)

Rather than cherry-picking easy `100%` toy inputs, our top repositories ship reproducible hard-case ablation harnesses proving **why each layer is justified**:

### 1. Structured Output Guardrails (`llm-eval-and-repair-lab/evals/run_ablation.py` · 24 Adversarial Cases)

| Pipeline Configuration | Strict Grounded Pass | Silent Failure Leak Rate | Injection Block Rate |
| --- | :---: | :---: | :---: |
| **1. Raw Unconstrained LLM Output** | `16.7%` (`4/24`) | **`83.3%` leaked** | `0%` (`0/4`) |
| **2. JSON Parse Only (`json.loads`)** | `16.7%` (`4/24`) | **`66.7%` leaked** | `0%` (`0/4`) |
| **3. Pydantic Retry (No Provenance / No Firewall)** | `66.7%` (`16/24`) | **`33.3%` leaked** | `0%` (`0/4`) |
| **4. Full Guarded Pipeline (`Firewall + Retry + Provenance`)** | **`100.0%` (`24/24`)** | **`0.0%` leaked** | **`100%` (`4/4`)** |

### 2. Retrieval Ablation on Scattered-Keyword Distractors (`hybrid-rag-fastmcp/evals/run_ablation.py` · 36 Hard Queries)

| Retrieval Stage | Top-1 Accuracy | MRR@3 | Proximity Distractor Top-1 | OOD Abstention | P50 Latency |
| --- | :---: | :---: | :---: | :---: | :---: |
| **BM25-Only (Sparse Lexical)** | `80.0%` (`24/30`) | `0.861` | `60.0%` | `100%` | `0.196 ms` |
| **Subword Vector-Only** | `86.7%` (`26/30`) | `0.933` | `60.0%` | `100%` | `0.249 ms` |
| **Hybrid BM25 + Vector (`RRF k=60`)** | `86.7%` (`26/30`) | `0.933` | `60.0%` | `100%` | `0.275 ms` |
| **Hybrid RRF + Stage-2 Proximity Reranker** | **`93.3%` (`28/30`)** | **`0.967`** | **`80.0%` (+20pp)** | **`100%`** | `0.438 ms` |

---

## Production Postmortem: What Broke & What I Learned Across Iterations

1. **Why Pydantic Alone Leaks `33.3%` of Hallucinations:** A model inventing `1 x 999.00 = 999.00` reconciles internally so Pydantic passes — forcing deterministic source-document numeric provenance + verbatim `evidence_quotes` checks closed that gap.
2. **Why `BM25 > 0` Leaked OOD Prompts Until Multi-Word Overlap Gating:** An out-of-domain test (*"Baroque harpsichord temperament intervals"*) bypassed the initial vector floor solely because `"intervals"` matched once via BM25 (`cosine=0.127`). Requiring multi-word overlap + floor checks fixed OOD abstention from `80% -> 100%`.
3. **Known Open Tokenization Bottleneck (Kept Honest):** On the remaining `2/30` hard distractor failures (`sqlite journal mode`), regex tokenization `[a-z0-9_]+` kept snake_case (`journal_mode`) fused, preventing a bigram match against `"journal mode"` — motivating dual split-identifier tokenization next.

---

## Flagship Production AI Systems (Runnable on Vercel + Verified Offline Suites)

| Repository & Live Demo | Core Engineering & Pattern | Measured Verification |
| --- | --- | --- |
| **[llm-eval-and-repair-lab](https://github.com/sanchitmahant/llm-eval-and-repair-lab)** · [`Live Lab`](https://llm-eval-and-repair-lab.vercel.app/) | Self-healing Pydantic v2 validation-feedback retry loop (`Instructor` pattern), 24-case failure-taxonomy ablation, injection firewall, live Groq/Gemini LLM-as-a-Judge & postmortem export | **7/7 Pytest** · **`16.7% -> 100%` Ablation** · Live Groq Repair Verified |
| **[hybrid-rag-fastmcp](https://github.com/sanchitmahant/hybrid-rag-fastmcp)** · [`Live Studio`](https://hybrid-rag-fastmcp.vercel.app/) | Okapi BM25 + 3-gram cosine (`RRF k=60`), Stage-2 bigram-proximity reranker, `/eval/ablation` & `/eval/latest`, PII/injection firewall, bounded cyclic `max_hops` graph, FastMCP | **12/12 Pytest** · **`80.0% -> 93.3%` Top-1 Ablation** · `100%` OOD Abstention |
| **[llm-semantic-cache-gateway](https://github.com/sanchitmahant/llm-semantic-cache-gateway)** · [`Live Gateway`](https://llm-semantic-cache-gateway.vercel.app/) | SQLite WAL L2-n-gram semantic cache, Groq -> Gemini -> local **Ollama** circuit breakers, OpenTelemetry-style `/v1/traces`, `n8n` + Ollama Docker Compose | **9/9 Pytest** · **50/50 Semantic Cache Probe Hits** (`35.85ms` p50) |
| **[ai-automation-dag-engine](https://github.com/sanchitmahant/ai-automation-dag-engine)** · [`Live DAG`](https://ai-automation-dag-engine.vercel.app/) | 5-node stateful orchestrator (`HITL` pause/approve/reject gates, DLQ exponential backoff, Crossref DOI grounding, `n8n` webhook export + Docker) | **5/5 Pytest** · Idempotent State Machine + DLQ Replay |
| **[agentic-browser-ats-copilot](https://github.com/sanchitmahant/agentic-browser-ats-copilot)** · [`Live Copilot`](https://agentic-browser-ats-copilot.vercel.app/) | Autonomous Playwright Shadow-DOM portal resolver (`Greenhouse`/`Lever`/`Ashby`), human-verification fail-closed halts, PII egress gate, grounded bullet fit | **5/5 Pytest** · Zero unverified submission claims (`SIZED_NOT_PLACED`) |
| **[quant-exchange-risk-engine](https://github.com/sanchitmahant/quant-exchange-risk-engine)** · [`Live Risk Desk`](https://quant-exchange-risk-engine.vercel.app/) | Pre-trade liquidity & exposure checks, two-account opposite-back greenbook hedging, Kelly sizing, bivariate Poisson engine | **5/5 Pytest** · Strict Pydantic order boundaries |

### Specialized Systems & Applied Tooling

| Repository & Live Demo | Focus Domain | Verification |
| --- | --- | --- |
| **[voice-vad-gateway](https://github.com/sanchitmahant/voice-vad-gateway)** · [`Live DSP Rack`](https://voice-vad-gateway.vercel.app/) | 8 kHz G.711 mu-law -> PCM decoder, RMS energy (`dBFS`) & ZCR Voice Activity Detection, Twilio HMAC-SHA1 WebSocket gate | **5/5 Pytest** · `0.0875ms` p50 frame latency |
| **[tabpulse-mv3](https://github.com/sanchitmahant/tabpulse-mv3)** · [`Live Console`](https://tabpulse-mv3.vercel.app/) | Manifest V3 DOM monitor & FNV-1a diffing, Wake Lock keep-awake, autostart globs, CAPTCHA/429 circuit halts, Gemini rule compiler | **8/8 Node Tests** · Clean Vite production bundle |
| **[ai-video-demo-studio](https://github.com/sanchitmahant/ai-video-demo-studio)** · [`Live NLE Timeline`](https://ai-video-demo-studio.vercel.app/) | Scene-locked Chromium screenshot orchestration, neural TTS pacing, FFmpeg video storyboard validator | **3/3 Pytest** · Timeline duration & asset schema checks |

<sub>Secondary MCP data module: [uk-sponsor-mcp](https://github.com/sanchitmahant/uk-sponsor-mcp) (compressed GOV.UK CSV ETL + SQLite FastMCP utility, 3/3 Pytest).</sub>

---

## Live System Walkthroughs (`assets/demo.gif`)

| LLM Eval & Repair Lab | Hybrid RAG + 4-Way Ablation | LLM Semantic Cache + `/v1/traces` |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/sanchitmahant/llm-eval-and-repair-lab/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/hybrid-rag-fastmcp/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/llm-semantic-cache-gateway/main/assets/demo.gif" width="270" /> |

| Agentic Workflow DAG + n8n | Agentic Browser Copilot | Quant Exchange Risk Desk |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/sanchitmahant/ai-automation-dag-engine/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/agentic-browser-ats-copilot/main/assets/demo.gif" width="270" /> | <img src="https://raw.githubusercontent.com/sanchitmahant/quant-exchange-risk-engine/main/assets/demo.gif" width="270" /> |
