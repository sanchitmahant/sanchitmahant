# Sanchit Kaushal

**Software & Applied AI Engineer · London, United Kingdom**

[Portfolio & Live API Workbenches](https://sanchitkaushal.com/) · [LinkedIn](https://www.linkedin.com/in/sanchitmahant/) · [sanchitkaushal280@gmail.com](mailto:sanchitkaushal280@gmail.com)

---

I build Python and FastAPI backend services where LLM outputs must satisfy strict software contracts: schema-validated document extraction with bounded repair retries, hybrid lexical and subword search with Stage-2 reranking and abstention, multi-provider inference routing with circuit breakers, and idempotent workflow state machines.

Currently completing my MSc in Computer Science at the University of East London following an industrial placement at **Omnitech Business Ltd**, with prior enterprise support experience at **Wipro Limited** (Dell Technologies account). Eligible to work up to 20 hrs/week in the UK during final term and full-time upon course completion in late January 2027 (2-Year UK Graduate Route).

---

## Selected Open-Source Systems

| Repository | Problem & Architecture | Verification |
| --- | --- | --- |
| **[llm-eval-and-repair-lab](https://github.com/sanchitmahant/llm-eval-and-repair-lab)**<br>[Live Workbench](https://sanchitkaushal.com/apps/eval-repair-studio/) | **Financial Invoice Extraction & Validation-Repair Pipeline** — Pre-model prompt-injection filter, Pydantic v2 line-item and VAT arithmetic reconciliation with validation-feedback retry loops (`max_retries=3`), and source-document numeric provenance checks. | `7/7` pytest · `16.7% -> 100.0%` across 24 adversarial invoice cases |
| **[hybrid-rag-fastmcp](https://github.com/sanchitmahant/hybrid-rag-fastmcp)**<br>[Live Workbench](https://sanchitkaushal.com/apps/hybrid-rag-studio/) | **Technical Runbook Search & Claim Verification** — Fuses Okapi BM25 (`k1=1.5, b=0.75`) with character-trigram TF-IDF cosine via Reciprocal Rank Fusion (`k=60`), Stage-2 ordered bigram-proximity reranking, out-of-domain abstention, and claim-level numeric verification. | `12/12` pytest · `80.0% -> 93.3%` Top-1 across 36 hard distractor queries (`0.44 ms` p50) |
| **[llm-semantic-cache-gateway](https://github.com/sanchitmahant/llm-semantic-cache-gateway)**<br>[Live Workbench](https://sanchitkaushal.com/apps/llm-gateway-studio/) | **Multi-Provider LLM Proxy, Semantic Cache & Trace Router** — Pre-egress Luhn payment-card and PII redaction, SQLite WAL semantic prompt cache, stateful `CLOSED -> OPEN -> HALF_OPEN` failover across Groq, Gemini, and local Ollama, and `/v1/traces` span telemetry. | `9/9` pytest · `50/50` paraphrase cache hits (`16.4 ms` p50) |
| **[ai-automation-dag-engine](https://github.com/sanchitmahant/ai-automation-dag-engine)**<br>[Live Workbench](https://sanchitkaushal.com/apps/ai-automation-studio/) | **Stateful Workflow Runner with Human Approval & DLQ** — SQLite WAL idempotency locking, mandatory operator pause (`AWAITING_HUMAN_APPROVAL`) before irreversible webhook/refund calls, exponential backoff, and Dead-Letter Queue replay. | `5/5` pytest · Docker Compose (`Ollama + n8n`) |
| **[voice-vad-gateway](https://github.com/sanchitmahant/voice-vad-gateway)**<br>[Live DSP Lab](https://sanchitkaushal.com/apps/voice-vad-lab/) | **Telephony G.711 Audio Stream & Voice Activity Gateway** — 8 kHz ITU-T G.711 mu-law to PCM16 decoder, RMS energy (`dBFS`) and Zero-Crossing Rate speech gating to filter line static prior to ASR/LLM calls, and Twilio HMAC-SHA1 verification. | `5/5` pytest · `0.088 ms` p50 per 20 ms frame |

### Additional Tools & Modules

- **[uk-sponsor-mcp](https://github.com/sanchitmahant/uk-sponsor-mcp)** — GOV.UK Register of Licensed Sponsors ETL (`126,718` rows) into indexed SQLite with legal-suffix normalization (`Ltd`, `Limited`, `LLP`, `PLC`) and FastMCP tools (`3/3` pytest).
- **[quant-exchange-risk-engine](https://github.com/sanchitmahant/quant-exchange-risk-engine)** — Closed-form dual-leg hedge equalization, Half-Kelly staking caps, Poisson fair-odds modeling, and pre-trade liquidity/drawdown vetoes (`5/5` pytest).
- **[agentic-browser-ats-copilot](https://github.com/sanchitmahant/agentic-browser-ats-copilot)** — Playwright Shadow-DOM form schema mapper resolving direct Ashby/Greenhouse endpoints and halting on sensitive PII or bot-verification gates (`5/5` pytest).
- **[tabpulse-mv3](https://github.com/sanchitmahant/tabpulse-mv3)** — React 18 & Vite Chrome Manifest V3 DOM diff monitor with 32-bit FNV-1a snapshot hashing and automatic HTTP 429/CAPTCHA pause (`8/8` Node tests).

---

## Engineering Notes: Measured Ablations & Failure Modes

### 1. Invoice Extraction Guardrail Ablation (`llm-eval-and-repair-lab/evals/run_ablation.py`)

| Pipeline Variant | Strict Grounded Pass | Silent Failure Leak Rate | Injection Blocked |
| --- | :---: | :---: | :---: |
| Raw Unconstrained Output | `16.7%` (`4/24`) | `83.3%` | `0%` (`0/4`) |
| JSON Syntax Check Only (`json.loads`) | `16.7%` (`4/24`) | `66.7%` | `0%` (`0/4`) |
| Schema Retry Only (No Provenance / No Firewall) | `66.7%` (`16/24`) | `33.3%` | `0%` (`0/4`) |
| **Pre-Model Firewall + Schema Retry + Numeric Provenance** | **`100.0%` (`24/24`)** | **`0.0%`** | **`100%` (`4/4`)** |

- **Key finding:** Schema validation alone still passed `33.3%` of broken cases because internally consistent hallucinations (`1 x 999.00 = 999.00`) satisfy arithmetic constraints unless cross-checked against source document numeric tokens.

### 2. Technical Retrieval Ablation on Scattered-Keyword Distractors (`hybrid-rag-fastmcp/evals/run_ablation.py`)

| Retrieval Stage | Top-1 Accuracy | MRR@3 | OOD Abstention | P50 Latency |
| --- | :---: | :---: | :---: | :---: |
| Okapi BM25 Only | `80.0%` (`24/30`) | `0.861` | `100%` | `0.20 ms` |
| Character-3-Gram Cosine Only | `86.7%` (`26/30`) | `0.933` | `100%` | `0.25 ms` |
| Hybrid BM25 + Trigram (`RRF k=60`) | `86.7%` (`26/30`) | `0.933` | `100%` | `0.28 ms` |
| **Hybrid RRF + Stage-2 Ordered Bigram Reranker** | **`93.3%` (`28/30`)** | **`0.967`** | **`100%`** | **`0.44 ms`** |

- **Remaining trade-off:** Regex word tokenization (`[a-z0-9_]+`) preserves snake_case identifiers like `journal_mode` for exact code lookups, which accounted for the remaining `2/30` misses when queries used space-separated `"journal mode"`.
