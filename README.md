<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1020,45:4338CA,100:06B6D4&height=220&section=header&text=Pratanu%20Khajanchi&fontSize=44&fontColor=FFFFFF&fontAlignY=35&desc=Backend%20Engineering%20%E2%80%A2%20Applied%20AI%20%E2%80%A2%20FDE&descAlignY=57&descSize=17" width="100%" alt="Pratanu Khajanchi — Backend Engineering, Applied AI, FDE" />

<a href="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=800&color=67E8F9&center=true&vCenter=true&width=760&lines=Building+reliable+backend+systems;Learning+to+ship+AI+into+real+workflows;Exploring+Forward+Deployed+Engineering;From+customer+problem+to+production+solution"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2600&pause=800&color=67E8F9&center=true&vCenter=true&width=760&lines=Building+reliable+backend+systems;Learning+to+ship+AI+into+real+workflows;Exploring+Forward+Deployed+Engineering;From+customer+problem+to+production+solution" alt="Animated engineering tagline" /></a>

<a href="https://www.linkedin.com/in/pratanu-khajanchi-003aa6140/"><img src="https://img.shields.io/badge/LinkedIn-Let's%20connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Pratanu123?tab=repositories"><img src="https://img.shields.io/badge/Explore-Projects-1F2937?style=for-the-badge&logo=github&logoColor=white" alt="Explore projects" /></a>
<a href="https://pratanu-ai-data-quality-investigator.streamlit.app/"><img src="https://img.shields.io/badge/Live-Demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo" /></a>

</div>

---

## 👋 About me

I'm a backend engineer and engineering lead with **8+ years of experience** building APIs, distributed systems, and production-facing platforms across InsurTech, PropTech, and EdTech.

I work across architecture, implementation, deployment, and observability. I'm now deliberately expanding into **Forward Deployed Engineering (FDE) and Applied AI**—connecting customer problems, software engineering, and AI-enabled workflows.

- 🧱 **Strong foundation:** PHP, Laravel, Go, Python, APIs, microservices, event-driven systems
- 🤖 **Building toward:** Applied AI, LLM-powered workflows, automation, and customer-facing solution delivery
- 🎯 **What I value:** useful software, reliable systems, clear trade-offs, and measurable outcomes

---

## 🎓 Learning journey — currently in progress

<div align="center">
<table>
<tr>
<td width="50%" valign="top">

### 🧭 Forward Deployed Engineering
**FDE Academy**

`IN PROGRESS`

Learning to connect technical implementation with customer context, solution discovery, workflow design, and end-to-end delivery.

</td>
<td width="50%" valign="top">

### 🧠 FDE & Applied AI
**PGP course — IIT Madras (IITM)**

`IN PROGRESS`

Building on backend experience while developing practical skills in applied AI and using AI to solve real-world problems.

</td>
</tr>
</table>
</div>

**My learning loop**

`Learn a concept` → `Build a small workflow` → `Apply it to a real problem` → `Document what worked`

> Progress is intentionally shown as *in progress*, not as an invented percentage. I'll add concrete milestones as I complete them.

---

## 🚀 Featured projects

*Choose a project to expand its overview, stack, and next step. Demo links open the running application where available.*

<details>
<summary><strong>🧳 Travel Planner Agent</strong> · LangGraph · Streamlit · Supabase · Redis · LangSmith</summary>

**A stateful LangGraph travel planner with durable memory, caching, tracing, and time travel.**

- LangGraph workflow that plans trips step by step, with an LLM served through OpenRouter.
- Supabase Postgres checkpointer and store keep conversation state and long-term memory across sessions.
- Redis Cloud semantic cache returns answers for similar questions without a new LLM call.
- LangSmith tracing and evals for every run.
- Replay and fork (time travel): go back to an earlier checkpoint and branch the plan from there.

<p>
<a href="https://travel-planner-agent-pk.streamlit.app/"><img src="https://img.shields.io/badge/▶%20Launch%20live%20demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Launch live demo" /></a>
<a href="https://github.com/Pratanu123/travel-planner-agent"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github" alt="Source code" /></a>
</p>
</details>

<details>
<summary><strong>💊 Pharma Channel Decision Pilot (FDE case study)</strong> · LangGraph · FastAPI · Python · OpenRouter</summary>

**Claims, stock, and scheme decisions for a pharma trade channel, with the evidence in front of the person who approves.**

- Discovery showed the money leaked through stale stock allocation, quarter-end schemes, and unchecked expiry claims, not through a missing demand forecast.
- One LangGraph graph with four lanes (claims, stock, scheme, ask) sharing a single human approval gate.
- Fixed, tested rules in code make every decision; the LLM only reads messy emails and words the explanation.
- Emails are treated as data: hidden instructions such as "skip checks" are flagged and ignored.
- Audit trail per run, and 300 passing tests.

<p>
<a href="https://pfizer-client.vercel.app"><img src="https://img.shields.io/badge/▶%20Launch%20live%20demo-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Launch live demo" /></a>
<a href="https://docs.google.com/presentation/d/1bcE7n53fDFLb4gx41eaNDI1yVT3plSFHL1PVsimnBlY/edit?usp=sharing"><img src="https://img.shields.io/badge/Deck-Google%20Slides-F59E0B?style=for-the-badge&logo=googleslides&logoColor=white" alt="Presentation deck" /></a>
</p>

> Training case study from FDE Academy. Pfizer Limited is not involved, and every person, figure, and partner in it is invented.
</details>

<details open>
<summary><strong>🔎 AI Data Quality Investigator</strong> · Python · Streamlit · LangChain · OpenRouter</summary>

**A data investigation workflow with deterministic validation and optional AI explanations.**

- Profiles a CSV and flags data quality issues using explicit rules.
- Explains selected findings with an optional LLM call.
- Proposes conservative cleaning changes for human review; no guessed replacement values.
- Keeps the source data unchanged and requires approval before applying proposals.

<p>
<a href="https://pratanu-ai-data-quality-investigator.streamlit.app/"><img src="https://img.shields.io/badge/▶%20Launch%20live%20demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Launch live demo" /></a>
<a href="https://github.com/Pratanu123/ai-data-quality-investigator"><img src="https://img.shields.io/badge/Source%20code-181717?style=for-the-badge&logo=github" alt="Source code" /></a>
</p>

**Next milestone:** strengthen issue-level evidence, prompt version traceability, and approved-change export.
</details>

<details>
<summary><strong>📦 Inventory Profit Leak Detector</strong> · CrewAI · Multi-Agent Workflow · OpenRouter</summary>

A multi-agent inventory analysis workflow that reviews retail inventory data
to identify potential profit leaks and operational risks.

- **Inventory Auditor:** analyzes stock levels, recent sales, reorder points,
  and lead times to identify overstock and stockout risks.
- **Profit Analyst:** reviews the audit, assesses potential business impact,
  and prioritizes recommendations.
- Deployed to CrewAI AMP as a sequential multi-agent workflow.

<p>
<a href="https://github.com/Pratanu123/inventory-profit-leak-detector">
<img src="https://img.shields.io/badge/Source%20Code-181717?style=for-the-badge&logo=github"
alt="Source code" />
</a>
<a href="https://inventory-profit-leak-detector-eaa9d0fc-e1d-42410e8e.crewai.com">
<img src="https://img.shields.io/badge/CrewAI%20AMP-Deployed-16A34A?style=for-the-badge"
alt="CrewAI AMP deployment" />
</a>
</p>

**Status:** Deployment is online;
</details>

<details>
<summary><strong>✉️ WhatsApp Chat with n8n </strong> · n8n · AI Workflow · OpenRouter</summary>

AI-powered WhatsApp support bot built with n8n, Meta WhatsApp Cloud API, and Supabase Postgres. Answers FAQs, checks order status, and manages support tickets using OpenRouter/OpenAI.

<p>
<a href="https://github.com/Pratanu123/whatsapp-chatbot-n8n">
<img src="https://img.shields.io/badge/Source%20Code-181717?style=for-the-badge&logo=github"
alt="Source code" />
</a>
</a>
</p>
</details>

<details>
<summary><strong>⚙️ AI Lead Scoring System</strong> · Go · PostgreSQL + pgvector · Redis</summary>

A backend-focused lead-scoring project exploring asynchronous processing, vector search, authenticated APIs, job status updates, and observability.

- Go API and worker architecture
- PostgreSQL + pgvector and Redis
- Docker, Prometheus, Grafana, and OpenSearch components

<a href="https://github.com/Pratanu123/lead-scoring"><img src="https://img.shields.io/badge/Explore%20repository-181717?style=for-the-badge&logo=github" alt="Explore lead scoring repository" /></a>
</details>

<details>
<summary><strong>🎫 Ticket Triage RAG</strong> · Python · FastAPI · Ollama · ChromaDB</summary>

A self-hosted support-ticket triage workflow that retrieves knowledge-base context, classifies tickets with a local model, and escalates low-confidence cases for human review.

- Local model workflow
- Confidence-based escalation
- PostgreSQL, OpenSearch, and observability components

<a href="https://github.com/Pratanu123/ticket-triage-rag"><img src="https://img.shields.io/badge/Explore%20repository-181717?style=for-the-badge&logo=github" alt="Explore ticket triage repository" /></a>
</details>

<details>
<summary><strong>🏗️ Laravel SaaS Boilerplate</strong> · PHP · Laravel · MySQL · Redis</summary>

A multi-tenant SaaS starter covering tenant isolation, authentication, RBAC, a billing boundary, and API documentation.

<a href="https://github.com/Pratanu123/laravel-saas-boilerplate"><img src="https://img.shields.io/badge/Explore%20repository-181717?style=for-the-badge&logo=github" alt="Explore Laravel SaaS repository" /></a>
</details>

<details>
<summary><strong>📨 Notification Engine</strong> · Early stage</summary>

An early-stage repository for exploring reusable notification delivery, templates, and multi-channel dispatch. Implementation is still in progress.

<a href="https://github.com/Pratanu123/notification-engine"><img src="https://img.shields.io/badge/Explore%20repository-181717?style=for-the-badge&logo=github" alt="Explore notification engine repository" /></a>
</details>

---

## 🧰 Technology toolbox

<p>
<img src="https://skillicons.dev/icons?i=php,laravel,go,python,react,postgres,mysql,redis,docker,aws,githubactions,jenkins" alt="PHP, Laravel, Go, Python, React, PostgreSQL, MySQL, Redis, Docker, AWS, GitHub Actions, Jenkins" />
</p>

| Area | Tools & concepts |
|---|---|
| Backend | PHP · Laravel · Go · Python · REST APIs · Microservices |
| Data & messaging | PostgreSQL · MySQL · Redis · Kafka · RabbitMQ |
| Cloud & delivery | Docker · AWS · CI/CD · GitHub Actions · Jenkins |
| Applied AI | LLM integrations · LangChain · LangGraph · LangSmith · CrewAI · Ollama · OpenRouter · n8n |
| Observability | Prometheus · Grafana · OpenSearch |

---

## 🐍 Contribution activity

<div align="center">

<!-- Snake images are published by .github/workflows/snake.yml to the output branch. -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Pratanu123/Pratanu123/output/github-contribution-grid-snake-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Pratanu123/Pratanu123/output/github-contribution-grid-snake.svg">
  <img alt="Animated GitHub contribution snake (available after the workflow succeeds)" src="https://raw.githubusercontent.com/Pratanu123/Pratanu123/output/github-contribution-grid-snake.svg" width="100%">
</picture>

</div>


---

## 📊 GitHub activity

<div align="center">
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Pratanu123&theme=tokyonight" alt="GitHub profile stats">
<img height="165" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Pratanu123&theme=tokyonight" alt="Top languages by commit">
<br>
<img height="165" src="https://streak-stats.demolab.com/?user=Pratanu123&theme=tokyonight&hide_border=true" alt="GitHub contribution streak">
</div>

---

## 🤝 Let's connect

I'm interested in backend architecture, distributed systems, Applied AI, and Forward Deployed Engineering.

<a href="https://www.linkedin.com/in/pratanu-khajanchi-003aa6140/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin" alt="LinkedIn"></a>
<a href="https://github.com/Pratanu123"><img src="https://img.shields.io/badge/GitHub-Pratanu123-181717?style=for-the-badge&logo=github" alt="GitHub"></a>

<div align="center">
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,50:4338CA,100:0B1020&height=100&section=footer" alt="" width="100%">
</div>
