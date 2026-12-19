# Sanchit Kaushal — Applied AI & Agentic Systems Engineer

**London, United Kingdom** · [**Portfolio (`sanchitkaushal.com`)**](https://sanchitkaushal.com/) · [**LinkedIn**](https://www.linkedin.com/in/sanchitmahant/) · [sanchitmahant@gmail.com](mailto:sanchitmahant@gmail.com)

![Python](https://img.shields.io/badge/Python_3.12+-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph_StateGraph-D97706?style=flat-square)
![MCP](https://img.shields.io/badge/Model_Context_Protocol_(FastMCP)-4F46E5?style=flat-square)
![Google ADK / Gemini](https://img.shields.io/badge/Google_ADK_%26_Gemini-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock_Converse-232F3E?style=flat-square)
![Azure AI Foundry](https://img.shields.io/badge/Azure_AI_Foundry-0078D4?style=flat-square)
![Vercel](https://img.shields.io/badge/9_Live_Deployments-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

Applied AI & Agentic Systems Engineer building backend LLM infrastructure across orchestration (LangGraph), tool protocols (FastMCP), hybrid retrieval, multi-cloud inference routing, and reproducible evaluation suites. Every public repository below includes automated tests (`pytest` / Node) and a live deployment on Vercel.

MSc Computer Science candidate at the University of East London (industrial placement at **Omnitech Business Ltd**, prior enterprise systems support at **Wipro Limited**, Dell Technologies account). Available up to 20 hrs/week during term time and full-time from late January 2027 (**2-Year UK Graduate Route**).

---

## Core Systems

<table>
  <tr>
    <td width="33%" valign="top">
      <strong>LLM Eval &amp; Repair Lab</strong><br>
      <sub>Document AI &amp; Structured Outputs</sub><br><br>
      <a href="https://llm-eval-and-repair-lab.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/llm-eval-and-repair-lab/main/assets/demo.gif" alt="LLM Eval and Repair Lab Demo" width="100%"></a><br>
      Bounded Pydantic v2 validation-feedback retry loops with provenance checks (<code>16.7% &rarr; 100%</code> across 24 cases).<br>
      <a href="https://llm-eval-and-repair-lab.vercel.app/"><strong>Live Deployment &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/llm-eval-and-repair-lab"><strong>Repository</strong></a>
    </td>
    <td width="33%" valign="top">
      <strong>Hybrid RAG &amp; FastMCP</strong><br>
      <sub>Enterprise Search &amp; Retrieval</sub><br><br>
      <a href="https://hybrid-rag-fastmcp.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/hybrid-rag-fastmcp/main/assets/demo.gif" alt="Hybrid RAG FastMCP Demo" width="100%"></a><br>
      Okapi BM25 + subword RRF with proximity reranking and OOD abstention (<code>80.0% &rarr; 93.3%</code> Top-1 across 36 queries).<br>
      <a href="https://hybrid-rag-fastmcp.vercel.app/"><strong>Live Deployment &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/hybrid-rag-fastmcp"><strong>Repository</strong></a>
    </td>
    <td width="33%" valign="top">
      <strong>Agentic Workflow Engine</strong><br>
      <sub>Orchestration &amp; HITL State</sub><br><br>
      <a href="https://ai-automation-dag-engine.vercel.app/"><img src="https://raw.githubusercontent.com/sanchitmahant/ai-automation-dag-engine/main/assets/demo.gif" alt="Agentic Workflow Engine Demo" width="100%"></a><br>
      LangGraph <code>StateGraph</code> with SQLite WAL checkpoints, <code>interrupt_before</code> approval gates, idempotency locks, and DLQ replay.<br>
      <a href="https://ai-automation-dag-engine.vercel.app/"><strong>Live Deployment &nearr;</strong></a> &middot; <a href="https://github.com/sanchitmahant/ai-automation-dag-engine"><strong>Repository</strong></a>
    </td>
  </tr>
</table>

---

## Repository Directory (63 Automated Tests)

| System & Links | Scope | Industry Category | Verified Proof |
| --- | --- | --- | --- |
| **LLM Eval &amp; Repair Lab**<br>[Vercel](https://llm-eval-and-repair-lab.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/eval-repair-studio/) · [Repo](https://github.com/sanchitmahant/llm-eval-and-repair-lab) | Structured invoice extraction with VAT/date verification | Document AI (Rossum, Docsumo) | `16.7% -> 100.0%` (`24/24` cases, `0%` leaks) · `7` pytest |
| **Hybrid RAG &amp; FastMCP**<br>[Vercel](https://hybrid-rag-fastmcp.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/hybrid-rag-studio/) · [Repo](https://github.com/sanchitmahant/hybrid-rag-fastmcp) | Document-grounded policy Q&amp;A with exact citations | Enterprise Search (Glean, Guru) | `80.0% -> 93.3%` Top-1 (`0.44 ms` p50) · `100%` OOD abstention · `12` pytest |
| **Semantic Cache &amp; LLM Gateway**<br>[Vercel](https://llm-semantic-cache-gateway.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/llm-gateway-studio/) · [Repo](https://github.com/sanchitmahant/llm-semantic-cache-gateway) | Semantic cache, PII redaction, multi-cloud failover | AI Gateway (Cloudflare, Portkey) | `50/50` paraphrase hits · ADK/Bedrock/Azure adapters · `12` pytest |
| **Agentic Workflow &amp; HITL Engine**<br>[Vercel](https://ai-automation-dag-engine.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/ai-automation-studio/) · [Repo](https://github.com/sanchitmahant/ai-automation-dag-engine) | Checkpointed LangGraph DAGs, approval gates, DLQ replay | Workflow Engine (Temporal, Retool) | `StateGraph` + SQLite WAL + idempotency · `8` pytest |
| **Voice VAD Telephony Gateway**<br>[Vercel](https://voice-vad-gateway.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/voice-vad-lab/) · [Repo](https://github.com/sanchitmahant/voice-vad-gateway) | 8 kHz G.711 / PCM16 acoustic speech classification | Voice AI (Vapi, Bland.ai) | `0.088 ms` p50 per 20 ms frame · Twilio HMAC · `5` pytest |
| **UK Licensed Sponsor Explorer**<br>[Vercel](https://uk-sponsor-mcp.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/uk-sponsor-explorer/) · [Repo](https://github.com/sanchitmahant/uk-sponsor-mcp) | GOV.UK Skilled Worker license lookup &amp; FastMCP server | Public Data / MCP (UKTierSponsors) | `126,718` official records indexed (`<10 ms`) · `3` pytest |
| **Agentic Browser &amp; ATS Copilot**<br>[Vercel](https://agentic-browser-ats-copilot.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/novora-ats/) · [Repo](https://github.com/sanchitmahant/agentic-browser-ats-copilot) | Semantic CV-to-JD alignment &amp; fail-closed form planner | Recruiting / Automation (Jobscan, Simplify) | MSc CN7000 research · `5` Playwright pytest |
| **TabPulse MV3**<br>[Vercel](https://tabpulse-mv3.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/tabpulse-studio/) · [Repo](https://github.com/sanchitmahant/tabpulse-mv3) | Chrome MV3 page monitor with FNV-1a DOM diffing | Web Monitoring (Visualping, Distill) | Chrome Manifest V3 + React 18 · `8` Node tests |
| **AI Video Demo Studio**<br>[Vercel](https://ai-video-demo-studio.vercel.app/) · [Demo](https://sanchitkaushal.com/apps/video-demo-studio/) · [Repo](https://github.com/sanchitmahant/ai-video-demo-studio) | Storyboard-to-MP4 narration &amp; caption compiler | Media Automation (Arcade, Remotion) | `11` H.264/AAC MP4s FFprobe-verified · `3` pytest |
