# Sanchit Kaushal — AI Product & Agentic Systems Engineer

**London, United Kingdom** · [**Live Portfolio & 10 Cloud Apps (`sanchitkaushal.com`)**](https://sanchitkaushal.com/) · [**LinkedIn**](https://www.linkedin.com/in/sanchitmahant/) · [sanchitmahant@gmail.com](mailto:sanchitmahant@gmail.com)

![Python](https://img.shields.io/badge/Python_3.12+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph_StateGraph-D97706?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol_(FastMCP)-4F46E5?style=flat-square)
![Google ADK / Gemini](https://img.shields.io/badge/Google_ADK_%26_Gemini-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock_Converse-232F3E?style=flat-square)
![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=flat-square)
![Vercel](https://img.shields.io/badge/10_Live_Apps-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

I design and build **production AI agents and SaaS tools — not toy chatbot wrappers**. Every repository below solves a concrete business problem, compares transparently against a well-known commercial SaaS platform, ships with automated evaluation benchmarks (`pytest` / `Vitest`), and runs live on **Vercel**.

Currently completing my MSc in Computer Science in London following an industrial placement at **Omnitech Business Ltd**, with prior enterprise support experience at **Wipro Limited** (Dell Technologies account). Available up to 20 hrs/week during final term and full-time from late January 2027 (**2-Year UK Graduate Route** — zero initial sponsor cost).

---

## Top 3 Flagship Production Agent Systems (Live Animated Previews)

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>1. ClearLedger Invoice Agent</strong><br>
      <sub><em>Like Rossum.ai &amp; Docsumo</em></sub><br><br>
      <a href="https://llm-eval-and-repair-lab.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/llm-eval-and-repair-lab/main/assets/demo.gif" alt="ClearLedger Invoice Repair Demo" width="100%"></a><br>
      Self-healing Pydantic v2 VAT &amp; date repair loop + prompt-injection firewall (<code>16.7% &rarr; 100%</code> across 24 invoice cases).<br>
      <a href="https://llm-eval-and-repair-lab.vercel.app/"><strong>Live Vercel &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/llm-eval-and-repair-lab"><strong>Code</strong></a>
    </td>
    <td width="33%" valign="top">
      <strong>2. CiteSearch Enterprise RAG</strong><br>
      <sub><em>Like Glean &amp; Perplexity Teams</em></sub><br><br>
      <a href="https://hybrid-rag-fastmcp.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/hybrid-rag-fastmcp/main/assets/demo.gif" alt="CiteSearch Hybrid RAG Demo" width="100%"></a><br>
      Hybrid BM25 + subword RRF + Stage-2 phrase reranker + OOD abstention (<code>80.0% &rarr; 93.3%</code> Top-1 across 36 hard distractors).<br>
      <a href="https://hybrid-rag-fastmcp.vercel.app/"><strong>Live Vercel &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/hybrid-rag-fastmcp"><strong>Code</strong></a>
    </td>
    <td width="33%" valign="top">
      <strong>3. FlowGate LangGraph &amp; HITL</strong><br>
      <sub><em>Like Zapier HITL &amp; Retool</em></sub><br><br>
      <a href="https://ai-automation-dag-engine.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/ai-automation-dag-engine/main/assets/demo.gif" alt="FlowGate HITL Workflow Demo" width="100%"></a><br>
      <code>StateGraph</code> with SQLite WAL checkpoints, <code>interrupt_before</code> manager approval, idempotency locks &amp; DLQ replay.<br>
      <a href="https://ai-automation-dag-engine.vercel.app/"><strong>Live Vercel &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/ai-automation-dag-engine"><strong>Code</strong></a>
    </td>
  </tr>
</table>

---

## Complete 10-Product Suite (Plain English + Commercial SaaS Equivalents + Vercel Links)

| Product & Live Links | Everyday Problem Solved | Similar Commercial SaaS | Engineering & Eval Proof |
| --- | --- | --- | --- |
| **1. ClearLedger AI**<br>[Vercel](https://llm-eval-and-repair-lab.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/eval-repair-studio/) · [Repo](https://github.com/sanchitmahant/llm-eval-and-repair-lab) | Reads supplier invoices without wrong VAT math or fake line items | **Rossum.ai · Docsumo · Dext** | `16.7% -> 100.0%` (`24/24` cases, `0%` leaks) · FastMCP · `7/7` pytest |
| **2. CiteSearch AI**<br>[Vercel](https://hybrid-rag-fastmcp.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/hybrid-rag-studio/) · [Repo](https://github.com/sanchitmahant/hybrid-rag-fastmcp) | Answers staff/customer questions from company docs with exact quotes | **Glean · Perplexity Teams · Guru** | `80.0% -> 93.3%` Top-1 (`0.44 ms` p50) · `100%` OOD refusal · `12/12` pytest |
| **3. Switchboard AI**<br>[Vercel](https://llm-semantic-cache-gateway.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/llm-gateway-studio/) · [Repo](https://github.com/sanchitmahant/llm-semantic-cache-gateway) | Caches repeat questions at `$0`, masks cards, routes Gemini/Bedrock/Azure/Groq | **Cloudflare AI Gateway · Helicone · Portkey** | `50/50` paraphrase hits · Google ADK + AWS Bedrock + Azure translators · `12/12` pytest |
| **4. FlowGate AI**<br>[Vercel](https://ai-automation-dag-engine.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/ai-automation-studio/) · [Repo](https://github.com/sanchitmahant/ai-automation-dag-engine) | Runs safe automations, pauses refunds `> £50` for manager approval | **Zapier HITL · Retool Workflows · LangGraph** | `StateGraph` (`interrupt_before`) + SQLite checkpoints + DLQ · `8/8` pytest |
| **5. VoicePulse AI**<br>[Vercel](https://voice-vad-gateway.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/voice-vad-lab/) · [Repo](https://github.com/sanchitmahant/voice-vad-gateway) | Detects in `<0.1 ms` when a phone caller starts or stops speaking | **Vapi.ai · Bland.ai · Krisp** | `0.09 ms` per 20 ms telephony chunk · Twilio HMAC · `5/5` pytest |
| **6. SponsorScout UK**<br>[Vercel](https://uk-sponsor-mcp.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/uk-sponsor-explorer/) · [Repo](https://github.com/sanchitmahant/uk-sponsor-mcp) | Checks if any UK company holds a Home Office Skilled Worker license | **Otta Visa Filter · UKTierSponsors.co.uk** | `126,718` official GOV.UK companies indexed in `<10 ms` · `3/3` pytest |
| **7. ResumeMatch Copilot**<br>[Vercel](https://agentic-browser-ats-copilot.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/novora-ats/) · [Repo](https://github.com/sanchitmahant/agentic-browser-ats-copilot) | Scores CV-to-job match honestly & maps Greenhouse/Ashby forms | **Jobscan.co · Teal HQ · Simplify.jobs** | `18/18` MSc dissertation Vitest + `5/5` Playwright pytest |
| **8. TabPulse Pro**<br>[Vercel](https://tabpulse-mv3.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/tabpulse-studio/) · [Repo](https://github.com/sanchitmahant/tabpulse-mv3) | Chrome extension watching webpages for restocks/price drops | **Visualping.io · Distill Web Monitor** | Chrome Manifest V3 + React 18 · `8/8` automated Node tests |
| **9. EdgeHedge Quant**<br>[Vercel](https://quant-exchange-risk-engine.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/quant-risk-engine/) · [Repo](https://github.com/sanchitmahant/quant-exchange-risk-engine) | Calculates exact fee-adjusted hedge sizes & bankroll risk limits | **OddsJam · TradingView Risk Calculator** | Closed-form fee-adjusted math + liquidity vetoes · `5/5` pytest |
| **10. DemoReel Studio**<br>[Vercel](https://ai-video-demo-studio.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/video-demo-studio/) · [Repo](https://github.com/sanchitmahant/ai-video-demo-studio) | Generates narrated 720p HD product tour MP4s with synced captions | **Arcade.software · Guidde · Remotion** | `11` narrated H.264/AAC MP4 demos verified · `3/3` pytest |
