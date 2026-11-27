<div align="center">
  <img src="./assets/vladson-banner.svg" alt="Vladson Santos Bezerra — Software Development, Systems Engineering, Architecture, Data and AI" width="100%" />
</div>

<div align="center">

  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vladsonbezerra/)
  [![GitHub](https://img.shields.io/badge/GitHub-bvladson-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bvladson)
  ![Based in Fortaleza](https://img.shields.io/badge/Based_in-Fortaleza%2C_Brazil-087E8B?style=for-the-badge)

  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3400&pause=1300&color=00C7D9&center=true&vCenter=true&width=780&height=54&lines=Software+Developer+%7C+Systems+Engineering;Full-Stack+Development+%7C+Architecture;Data+Engineering+%7C+Automation+%7C+AI" alt="Software development, systems engineering, full-stack development, data and AI" />

  **Engineering software that makes complex operations simpler.**

</div>

---

## 👨‍💻 About me

I'm **Vladson Santos Bezerra**, a software developer based in Fortaleza, Brazil. I design, build, integrate, and operate business-focused applications — from customer-facing experiences and internal platforms to data pipelines, enterprise integrations, and production infrastructure.

My work brings together **software architecture, full-stack development, automation, business intelligence, and AI**. I enjoy connecting the technical details to the real problem: reliable systems, trustworthy data, and practical results for the people who use them.

- 🧩 **Build:** Web platforms, back-end services, internal tools, and modular software systems.
- 🔗 **Connect:** ERP/CRM ecosystems, REST APIs, business workflows, and external services.
- 📊 **Understand:** Operational data, analytics, data quality, dashboards, and forecasting.
- 🛠️ **Operate:** Linux servers, containers, deployment workflows, monitoring, and recovery.
- 🤖 **Explore:** Local language models, AI integrations, and intelligent automation.

> **What guides my work:** clear architecture, data integrity, security by design, maintainability, and safe deployments.

---

## 📍 Running in production

Not demos. These systems are used daily, by real teams, with real data.

| | |
|:--|:--|
| **9 systems** sharing one 2-vCPU / 7.75 GiB Ubuntu VPS — web apps, two databases, an ERP, a CMS, automations and a local LLM | **5 companies** analysed by the BI platform, sourced from a single ERP |
| **119/119 tables · 2,670,587 rows** verified identical in a restore drill *before* the legacy system was switched off | **3.5 GB** was the lowest free memory across 17 days of 5-minute samples — no outage from memory pressure |

Every release goes through the same gate: a snapshot of production's own numbers before the change and another after. If they disagree, it rolls back.

---

## ⚡ Technology landscape

<div align="center">

**Languages & interfaces**

<img src="https://skillicons.dev/icons?i=py,php,ts,js,react,html,css,tailwind&theme=dark&perline=8" alt="Python, PHP, TypeScript, JavaScript, React, HTML, CSS, Tailwind CSS" />

**Services, data & infrastructure**

<img src="https://skillicons.dev/icons?i=nodejs,postgres,sqlite,docker,nginx,ubuntu,bash,git&theme=dark&perline=8" alt="Node.js, PostgreSQL, SQLite, Docker, Nginx, Ubuntu, Bash, Git" />

</div>

**Also working with:** TanStack Start · MariaDB · SQL · REST APIs · PostgREST · n8n · ERPNext / Frappe · Omie ERP · Ollama · LLM integrations · WordPress (headless CMS)

---

## 🚀 Vladson Labs — Technology Ecosystem

**Vladson Labs** is the independent initiative under which I organize my technology projects.
Each product has its own identity; the companies that use them keep theirs.

These repositories document **real engineering work**: product implementation, systems
integration, technical decisions, and operating software long after the first deployment.

| Enterprise platforms | Infrastructure, automation & integrations |
|:--|:--|
| **[📊 Alvorumo BI](https://github.com/bvladson/alvorumo-v2)**<br/>Business intelligence platform for multiple companies, with analytics, inventory intelligence, financial views, and Python services.<br/>`TypeScript` `React` `PostgreSQL` `Python` | **[⚙️ Fortearco Infra](https://github.com/bvladson/fortearco-infrastructure)**<br/>Production infrastructure patterns, container operations, secure deployments, health checks, backups, and rollback procedures.<br/>`Linux` `Docker` `Nginx` `Bash` |
| **[🌐 Elofarol CRM](https://github.com/bvladson/elofarol-web)**<br/>Corporate website and commercial workspace: catalog, CRM, sales workflows, proposals, and ERP/WhatsApp integration.<br/>`React` `TypeScript` `SQLite` | **[🤖 Sabelar AI](https://github.com/bvladson/sabelar-ai)**<br/>Local language model infrastructure, internal gateway, isolation, validation, and enterprise AI integration.<br/>`Ollama` `Node.js` `Docker` |
| **[🏗️ Alvorumo BI v1 — Legacy Edition](https://github.com/bvladson/alvorumo-v1)**<br/>First-generation PHP business intelligence system, with modular application layers, integration contracts, and data governance.<br/>`PHP 8` `MariaDB` `Nginx` | **[🔧 Docalume DMS](https://github.com/bvladson/docalume-ptbr)**<br/>Portuguese (Brazil) document and print templates, with validation of real PDF output.<br/>`ERPNext` `Frappe` `Jinja` |
| **[🗂️ Pautelo PM](https://github.com/bvladson/pautelo)**<br/>Enterprise task management customization, localization, scripted releases, and validation.<br/>`PHP` `MariaDB` `Python` | **[🏢 Vitracora CMS](https://github.com/bvladson/vitracora-web)**<br/>Business site with headless content management, lead capture, and automated production audits.<br/>`TypeScript` `React` `WordPress` |
| **[📱 Elofarol CRM Mobile](https://github.com/bvladson/elofarol-mobile)**<br/>Native Android app for the sales team: WhatsApp inbox with photos, PDFs and voice notes, deal pipeline, proposals and catalog, over a dedicated CRM API. [Download 1.0.0](https://github.com/bvladson/elofarol-mobile/releases/latest).<br/>`React Native` `Expo` `TypeScript` | |

<div align="center">

**[📑 Vladson Labs — full project index](https://github.com/bvladson/vladson-labs-portfolio)** — what each system solves, the stack,
the architectural decisions and the incidents that shaped them.

**[Explore all repositories →](https://github.com/bvladson?tab=repositories)**

</div>

---

## 🧠 How I approach systems

Across my projects, I work with patterns like this. **This is an illustrative view of my technical areas, not a deployment diagram of one application.**

```mermaid
flowchart TB
  UI["Product interfaces<br/>React · TanStack Start"] --> APP["Application services<br/>TypeScript · PHP · Node.js"]
  APP --> INT["Enterprise integrations<br/>Omie ERP · ERPNext · CRM · APIs"]
  APP --> DB["Data & persistence<br/>PostgreSQL · MariaDB · SQLite"]
  DB --> ANALYTICS["Analytics & intelligence<br/>Python · BI · AI services"]
  OPS["Operations & delivery<br/>Ubuntu · Docker · Nginx"] -.-> APP
  OPS -.-> DB
  classDef surface fill:#0b2536,color:#edfaff,stroke:#19bccc,stroke-width:1.5px;
  classDef emphasis fill:#064b5c,color:#ffffff,stroke:#4ae2e8,stroke-width:2px;
  class UI,INT,DB,ANALYTICS,OPS surface;
  class APP emphasis;
```

### Engineering principles

`Security by design` · `Reliable data` · `Automation-first operations` · `Observable systems` · `Safe release processes` · `Maintainable architecture`

---

## 🎓 Education

| Qualification | Institution | Focus |
|:--|:--|:--|
| **Undergraduate degree — Business Intelligence** | University of Fortaleza (UNIFOR), Brazil | Data analysis, analytics, and decision intelligence |
| **Degree — Marketing** | Estácio University, Brazil | Business strategy, market analysis, and digital business |
| **Executive MBA — Marketing** | Faculdade CDL, Brazil | Strategic management, leadership, and business performance |

My academic background complements hands-on engineering with **analytical reasoning and a practical understanding of business operations**.

---

## 🌎 Connect

<div align="center">

**Have an interesting engineering challenge or want to talk about systems, data, or automation?**

[![LinkedIn](https://img.shields.io/badge/Let's_connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vladsonbezerra/)
[![GitHub](https://img.shields.io/badge/Explore_my_code-111827?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bvladson)

<sub>Fortaleza, Ceará, Brazil · Building systems that connect software, data, and people.</sub>

</div>
