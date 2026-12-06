<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=210&color=0:0F172A,55:1E3A8A,100:3C78C8&text=Antonio%20Cavalcante&fontColor=ffffff&fontSize=50&fontAlignY=36&desc=Software%20Engineer%20%C2%B7%20Full%20Stack%20%C2%B7%20Data%20%C2%B7%20Applied%20AI&descAlignY=58&descSize=18&animation=fadeIn"/>

<div align="center">

<a href="https://portfolio2026-nine-zeta.vercel.app/"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=3C78C8&center=true&vCenter=true&width=640&lines=Software+Engineer+%E2%80%94+NestJS+%C2%B7+Next.js+%C2%B7+React+Native;Python+for+data%2C+optimization+%26+process+mining;Applied+AI+agents+and+multi-agent+delivery+pipelines;Architecture%2C+ERP+integrations+and+tech+leadership" alt="Software Engineer — Full Stack, Data and Applied AI" /></a>

**Software Engineer at Souv** · Recife, Brazil<br>
<sub>Technical owner of end-to-end systems across product, data and applied AI — from architecture to production deploy.</sub>

<br>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/antonio-dev-)
[![Portfolio](https://img.shields.io/badge/Portfolio-0F172A?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio2026-nine-zeta.vercel.app/)
[![Email](https://img.shields.io/badge/Email-3C78C8?style=for-the-badge&logo=icloud&logoColor=white)](mailto:antonio.developer@icloud.com)

</div>

<br>

<table align="center">
  <tr>
    <td align="center" width="200"><h2>0</h2><sub>defects &amp; rework in A/B test<br>with my AI delivery pipeline</sub></td>
    <td align="center" width="200"><h2>~96k</h2><sub>factory events analyzed<br>via Python &amp; process mining</sub></td>
    <td align="center" width="200"><h2>70%+</h2><sub>reduction in material losses<br>with a unified ops system</sub></td>
    <td align="center" width="200"><h2>+35%</h2><sub>operational efficiency<br>on the same system</sub></td>
  </tr>
</table>

## What I do

<table>
  <tr>
    <td width="50%" valign="top">

**Product & Backend Architecture**
- Production APIs in **NestJS / Node.js** with PostgreSQL, Prisma, Redis and Firebase
- Web and mobile apps with **Next.js, React and React Native**
- Transactional integrity, concurrency safety and ERP integrations (**SAP, Protheus, MV/Oracle**)

</td>
    <td width="50%" valign="top">

**Data & Optimization**
- **APS (Advanced Planning & Scheduling)** platforms for manufacturing plants
- **Python / pandas ETL** with versioned snapshots from ERP and DW sources
- **Genetic-algorithm** production scheduling and **process mining (PM4Py)**

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

**Applied AI & Agentic Systems**
- Production **LLM & agent** systems (OpenAI, Gemini function calling, **Claude Code**) with code-enforced guardrails (RBAC, OTP)
- **Multi-agent delivery pipeline** used daily by the team
- Controlled A/B benchmarks measuring AI pipeline defects, rework and token cost

</td>
    <td width="50%" valign="top">

**Platform & Tech Leadership**
- CI/CD with **GitHub Actions + Docker**, integration tests on real PostgreSQL, deploys on Vercel & Linux VMs (Nginx, SSL)
- Architecture standards, security audits, code reviews and junior mentoring
- Developer hiring workflow built on a custom anti-cheat recruiting platform

</td>
  </tr>
</table>

## Featured Projects

### [pipeline-Claude](https://github.com/Carloscavalcante97/pipeline-Claude) · Multi-agent delivery pipeline

One command (`/pipeline "<feature>"`) turns a feature request into test-first, independently verified code using **Claude Code** subagents with gates between stages. Used daily in production. In a controlled A/B benchmark on `flash-sales` against a standalone agent: **0 high/medium defects and 0 post-delivery rework** (vs 1 defect and 27 lines of rework) at ~1% token overhead.

```mermaid
flowchart LR
    T([Triage]) --> P([Planner<br/>if needed])
    P --> B([Builder<br/>test-first code])
    B --> E([E2E<br/>Playwright · API · Maestro])
    E --> V{Verifier<br/>clean context · hostile tests}
    V -- SHIP + human approval --> K([Committer & PR<br/>gitflow])
    V -- NEEDS WORK --> B
```

- **Spec & triage first** — ambiguous requests stop until a human answers.
- **Adversarial verification** — the Verifier starts with a clean context, writes hostile tests against the running system and issues `SHIP` · `NEEDS WORK` · `BLOCK`.
- **Human in control** — nothing is committed, pushed or merged without explicit approval.

[![Repo](https://img.shields.io/badge/View_repository-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Carloscavalcante97/pipeline-Claude)

### [flash-sales](https://github.com/Carloscavalcante97/flash-sales) · High-concurrency backend & AI pipeline benchmark

Backend built around hard distributed-systems invariants (atomic stock reservation via single-statement PostgreSQL CTE, `Idempotency-Key`, TTL expiry, transactional outbox) tested with **200 concurrent orders against real Postgres 17** — zero mocks. Also serves as the controlled A/B lab comparing multi-agent `pipeline-Claude` runs against standalone Claude Code.

[![Repo](https://img.shields.io/badge/View_repository-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Carloscavalcante97/flash-sales)

### [stack-cli](https://github.com/Carloscavalcante97/stack-cli) · Production-ready full-stack generator

CLI that scaffolds production-minded full-stack projects: **NestJS, Express or FastAPI** backends with JWT auth, validation, error handling, health check and DI wiring; **Next.js or Vite + React** frontends; optional **PostgreSQL** (Prisma / SQLAlchemy) and **Redis** via Docker Compose.

[![Repo](https://img.shields.io/badge/View_repository-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Carloscavalcante97/stack-cli)

## Tech Stack

<table>
  <tr>
    <td><b>Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=ts,js,py" alt="TypeScript, JavaScript, Python" />
      <img src="https://img.shields.io/badge/SQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="SQL" />
    </td>
  </tr>
  <tr>
    <td><b>Backend</b></td>
    <td><img src="https://skillicons.dev/icons?i=nodejs,nestjs,express" alt="Node.js, NestJS, Express" /></td>
  </tr>
  <tr>
    <td><b>Frontend & Mobile</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind" alt="React, Next.js, Tailwind CSS" />
      <img src="https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" />
    </td>
  </tr>
  <tr>
    <td><b>Databases</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,prisma,redis,firebase" alt="PostgreSQL, Prisma, Redis, Firebase" />
      <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square&logo=sqlserver&logoColor=white" alt="SQL Server" />
      <img src="https://img.shields.io/badge/Oracle-F80000?style=flat-square&logo=oracle&logoColor=white" alt="Oracle" />
    </td>
  </tr>
  <tr>
    <td><b>Data & Optimization</b></td>
    <td>
      <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" alt="pandas" />
      <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy" />
      <img src="https://img.shields.io/badge/PM4Py-process_mining-0B7A75?style=flat-square&logo=python&logoColor=white" alt="PM4Py" />
      <img src="https://img.shields.io/badge/Genetic_Algorithms-scheduling-6A1B9A?style=flat-square" alt="Genetic Algorithms" />
      <img src="https://img.shields.io/badge/ERP_ETL-SAP_·_Protheus_·_MV-0FAAFF?style=flat-square" alt="ERP ETL" />
    </td>
  </tr>
  <tr>
    <td><b>AI & Automation</b></td>
    <td>
      <img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" />
      <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI API" />
      <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
      <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" />
      <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" alt="n8n" />
      <img src="https://img.shields.io/badge/WhatsApp_API-25D366?style=flat-square&logo=whatsapp&logoColor=white" alt="WhatsApp API" />
    </td>
  </tr>
  <tr>
    <td><b>DevOps & Cloud</b></td>
    <td><img src="https://skillicons.dev/icons?i=docker,githubactions,vercel,azure,nginx,linux,git,sentry" alt="Docker, GitHub Actions, Vercel, Azure, Nginx, Linux, Git, Sentry" /></td>
  </tr>
</table>

<sub>Also: C# / .NET · Java / Spring Boot · MySQL · Salesforce</sub>

## Experience

- **Souv** · Software Engineer · `Jul 2026 – Present` — technical owner of end-to-end web, mobile, data and applied AI systems; architecture, CI/CD, security audits, hiring and mentoring.
- **Souv** · Junior Software Engineer · `Oct 2025 – Jun 2026` — REST APIs (NestJS, Prisma, Firebase) and web/mobile apps (Next.js, React Native) for healthcare and B2B marketplaces.
- **Denzel Eventos** · Full-Stack Engineer (Contract) · `Jan 2025 – May 2025` — unified ops system that **cut material losses by 70%+** and **raised efficiency by 35%**.
- **Pontes Hotéis & Resorts** · Software Engineering Intern · `Jan 2025 – Oct 2025` — support chatbots (**+15% CSAT**), Salesforce integrations, .NET maintenance and SQL Server tuning.

<sub>B.Tech in Systems Analysis and Development · Estácio · expected Dec 2027 · Portuguese (native) · English (advanced) · Full history on [LinkedIn](https://linkedin.com/in/antonio-dev-)</sub>

<div align="center">
  <br>
  <img height="165" src="https://github-readme-streak-stats.herokuapp.com?user=Carloscavalcante97&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=110&color=0:3C78C8,45:1E3A8A,100:0F172A&section=footer"/>
