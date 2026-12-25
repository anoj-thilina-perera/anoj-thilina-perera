# Hi, I'm Thilina Perera 👋

### Software Engineering Lead · .NET & Azure · AI · Finance & ERP Systems

I've spent 15+ years designing and building enterprise platforms in logistics, finance and manufacturing, and 6+ years leading engineering teams. I set architecture for multiple product teams, look after Azure cloud and CI/CD, and stay hands-on with design, code review and DevOps. I also use AI to cut out manual work and improve data accuracy.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-thilina--perera-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/thilina-perera)
![Location](https://img.shields.io/badge/Based%20in-Sri%20Lanka-2ea44f)
![Experience](https://img.shields.io/badge/Experience-15%2B%20years-6f42c1)
[![Zion Tech](https://img.shields.io/badge/Zion%20Tech-tech.zionsl.com-E95109)](https://tech.zionsl.com)

---

## 🛠️ Tech stack

| Area | Tools |
| --- | --- |
| **Back end** | C#, .NET, ASP.NET Core Web API, Entity Framework, Dapper, Node.js, Python (FastAPI) |
| **Front end** | Angular, React, TypeScript |
| **Data** | SQL Server, PostgreSQL |
| **Cloud & DevOps** | Microsoft Azure, Azure DevOps, CI/CD, Terraform, Docker, SonarQube, Application Insights |
| **Architecture** | Clean Architecture, microservices, event-driven messaging (Azure Service Bus), multi-tenant design, ERP modernisation |
| **Identity & security** | Keycloak, Entra ID, OpenID Connect, SSO, OWASP, secure SDLC |
| **AI** | Azure OpenAI, Document Intelligence, RAG, LangGraph / LangChain, MCP, Claude Code |

---

## ⭐ Highlights

- Rebuilt a legacy VB6 finance ERP on modern .NET as a multi-company platform for **five companies** (AR, AP, Cash Book, GL and bank reconciliation), with a **zero-downtime cutover**. It is still in production.
- Lead **three product teams (~10 engineers)** and oversee **20+ CI/CD pipelines** in Azure DevOps, with Dev, QA, UAT and Production environments.
- Delivered an **AI invoice-extraction tool** that handles **~500 invoices a day**.
- Set up shared authentication with **Keycloak and Entra ID SSO**, containerised with Docker and provisioned with Terraform.
- Introduced engineering standards, including OWASP practices, a pull-request review checklist and guardrails for AI-assisted coding.

---

## 🚀 Featured project

**[Enterprise Agentic AI Assistant](https://github.com/anoj-thilina-perera/orysys-ai-assistant)**: a multi-agent system built with LangGraph (supervisor, retrieval, research and response agents) on an async FastAPI back end that streams responses. It uses Pinecone hybrid search with role-based access filters, JWT authentication, an MCP server, prompt-injection guards, LangSmith tracing and 287 unit tests.

---

## 🧩 Projects

Tools I design, build and maintain under my own brand, [Zion Tech](https://tech.zionsl.com), in my own time. All are free on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/publishers/zion-tech), and the VS Code extensions are on [Open VSX](https://open-vsx.org/namespace/zion-tech) too.

<img src="assets/zion-docs/logo.png" width="56" height="56" alt="Zion Docs icon">

### Zion Docs

**Open Word, Excel, PowerPoint and PDF files inside VS Code, and write Markdown like in a word processor.**

[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-007ACC)](https://marketplace.visualstudio.com/items?itemName=zion-tech.zion-docs)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-Registry-a60ee5)](https://open-vsx.org/extension/zion-tech/zion-docs)
[![Website](https://img.shields.io/badge/website-tech.zionsl.com-E95109)](https://tech.zionsl.com/zion-docs/)
[![Source on GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github)](https://github.com/anoj-thilina-perera/zion-docs)
![MIT licence](https://img.shields.io/badge/licence-MIT-2ea44f)

- Added colour and formatting tools to the Markdown editor, and removed the ads and telemetry.
- Fixed long-standing bugs: Markdown saves no longer rewrite untouched lines, and password-protected zip, rar and 7z archives open.
- Automated releases: GitHub Actions builds and tests each version, then publishes it to the Marketplace and Open VSX with OIDC trusted publishing after a manual approval.

A maintained fork of [Office Viewer](https://github.com/cweijan/vscode-office) by Weijan Chen.

<img src="assets/zion-docs/markdown-colour-tools.png" width="100%" alt="The Zion Docs Markdown editor with its colour palette open, above callouts, a task list and a table">

<img src="assets/zion-time-tracker/logo.png" width="56" height="56" alt="Zion Time Tracker icon">

### Zion Time Tracker

**Time tracking for Azure Boards that keeps each work item's Completed Work up to date.**

[![Azure DevOps Marketplace](https://img.shields.io/badge/Azure%20DevOps-Marketplace-0078D4)](https://marketplace.visualstudio.com/items?itemName=zion-tech.zion-time-tracker)
[![Website](https://img.shields.io/badge/website-tech.zionsl.com-E95109)](https://tech.zionsl.com/time-tracker/)

- Log time from the work item form; the Completed Work field updates itself.
- Change history on each work item: who edited or deleted an entry, when, and the old and new values.
- Its own Time Tracking menu, with a weekly timesheet, and reports by user, project, cost centre or product, with CSV export and a utilisation view of logged against expected hours.
- All data stays in the customer's own Azure DevOps organisation, with backup and restore and a dark mode.

<img src="assets/zion-time-tracker/report.png" width="100%" alt="The Zion Time Tracker Time Report page with filters, summary cards and hours by cost centre and product, using sample data">

<img src="assets/zion-mail-viewer/logo.png" width="56" height="56" alt="Zion Mail Viewer icon">

### Zion Mail Viewer

**Read `.eml` and Outlook `.msg` email files inside VS Code, safely.**

[![VS Code Marketplace](https://img.shields.io/badge/VS%20Code-Marketplace-007ACC)](https://marketplace.visualstudio.com/items?itemName=zion-tech.zion-mail-viewer)
[![Open VSX](https://img.shields.io/badge/Open%20VSX-Registry-a60ee5)](https://open-vsx.org/extension/zion-tech/zion-mail-viewer)
[![Website](https://img.shields.io/badge/website-tech.zionsl.com-E95109)](https://tech.zionsl.com/mail-viewer/)
[![Source on GitHub](https://img.shields.io/badge/source-GitHub-181717?logo=github)](https://github.com/anoj-thilina-perera/zion-mail-viewer)
![MIT licence](https://img.shields.io/badge/licence-MIT-2ea44f)

- Shows the sender, recipients, formatted message and attachments; attached emails open in the viewer too.
- Built for safety: email HTML is cleaned and sandboxed so scripts never run, internet pictures stay blocked until you allow them, and links show their real address before opening.
- Written from scratch in TypeScript, with unit tests and the same approval-gated release pipeline.

<img src="assets/zion-mail-viewer/email.png" width="100%" alt="An email opened in Zion Mail Viewer, with its sender, three attachments, a privacy banner and the formatted message, using made-up people">

---

## 💼 Experience

| Role | Company | Period |
| --- | --- | --- |
| Software Engineering Lead | Hayleys Advantis Ltd | Apr 2026 – Present |
| Associate Software Engineering Lead | Hayleys Advantis Ltd | Apr 2025 – Apr 2026 |
| Senior Software Engineer | Hayleys Advantis Ltd | Sep 2022 – Apr 2025 |
| IT Consultant / Developer | Freelance | Jan 2020 – Sep 2022 |
| Technology Manager | Digiteq Solutions (Pvt) Ltd | Oct 2017 – Jan 2020 |
| Software Development Lead | Digiteq Solutions (Pvt) Ltd | Apr 2015 – Oct 2017 |
| Software Engineer | Digiteq Solutions (Pvt) Ltd | Feb 2013 – Mar 2015 |
| Software Tooling Engineer / ERP Product Support Engineer | Designsoft Technologies (Pvt) Ltd | Aug 2010 – Feb 2013 |

---

## 🎓 Education

- **MSc Computer Science (Merit)**, Wrexham University, UK, 2025–2026. Dissertation: a RAG architecture for low-resource languages (Sinhala).
- **Diploma in Computer System Design**, National Institute of Business Management (NIBM), 2009–2010

## 📜 Certifications & learning

- Docker Foundations Professional Certificate (Docker / LinkedIn Learning)
- Google Project Management Professional Certificate
- Microsoft Cloud & AI Bootcamp 2025 (Silver and Platinum attendee badges)
- Finished the exam-prep learning paths for AZ-305, AZ-400, AZ-104 and SC-100; exams planned
- Member of the Computer Society of Sri Lanka (CSSL) since 2015

---

📫 The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/thilina-perera).
