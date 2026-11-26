<!-- Showcase repository: the product is real and in use, its source code is private. -->

<a href="https://hc.epccwika.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="HC Platform. One workspace for Human Capital in WIKA's EPCC Division: certificates, assignments, training, people data."></picture></a>

<p align="center"><a href="https://hc.epccwika.tech"><b>Open hc.epccwika.tech</b></a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

## Overview

HC Platform is an internal web application for the Human Capital sub-division of the EPCC Division at PT Wijaya Karya. Operators, reviewers and admins use it every day. Several apps share one sign-in and one database.

It replaced a set of Excel workbooks that no longer coped. The first workbook tracked expert certificates (SKK and SERKOM), which decide whether the division can enter a tender. Training plans, assignment letters and employee master data followed.

The platform is now moving to a multi-division model: one application, one database, and row level security so each division sees only its own data.

| | |
| --- | --- |
| **Status** | Live at [hc.epccwika.tech](https://hc.epccwika.tech) |
| **Role** | Designed, built and led by Nugraha Labib Mujaddid, IT Specialist at the EPCC Division of PT Wijaya Karya (Persero) Tbk. |
| **Period** | Since Sep 2026 |
| **Source** | Private. This repository presents the product; the code is not published. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/features-dark.svg"><img src="assets/features-light.svg" width="100%" alt="What HC Platform does: CertTrack, Tender matrix and renewal, TaskTrack, DevTrack, Database EPCC, Buffy, DevTask, Multi-division platform."></picture>

<details>
<summary>Features as text</summary>

- **CertTrack.** Tender certificates (SKK, SERKOM) with expiry status computed from the expiry date, document upload and an Excel import.
- **Tender matrix and renewal.** Export a tender package from the matrix, and follow each renewal through its own flow, with a full audit trail.
- **TaskTrack.** Assignment letters generated as Word files from tagged templates, plus a tender desk that reads memos in the browser.
- **DevTrack.** Training plan, calendar and realisation against one master list of courses. A CV export per employee in PDF, Word or Excel.
- **Database EPCC.** Employee master data with dashboards, a position map per unit, an import wizard, monthly close and reports.
- **Buffy.** An AI assistant for each account. It answers from read-only data tools and searches documents with retrieval.
- **DevTask.** A kanban issue board for the development team, with sprints, milestones, timers and issue keys tied to releases.
- **Multi-division platform.** Division scoped roles and row level security in the database. Other modules cover availability and a payroll check desk.

</details>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How HC Platform is built. One company VPS behind Nginx and Cloudflare, run by PM2, with a staging site, a release gate and encrypted off-server backups."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="HC Platform stack: Frontend Next.js 15, React 19, TypeScript, Tailwind 4, shadcn/ui, Recharts; Backend Next.js route handlers, Server actions, NextAuth v5, Zod; Data PostgreSQL, Prisma 7, Row level security; AI MCP SDK, BM25 + embeddings + rerank, AI gateway; Ops Nginx, PM2, GitHub Actions, Cloudflare."></picture>

## Engineering highlights

- Access is checked three times: edge middleware, a guard on every page, and a guard inside every server action.
- Buffy reads data only through read-only MCP tools, and each account gets its own agent.
- Document search combines keyword and embedding search with reranking. On a test of 70 questions plus 10 negative ones it found the right page and phrase 99 to 100 percent of the time.
- Row level security isolates divisions in the database itself, not only in application code.
- Releases to production go through a button and a QA gate. Staging deploys automatically.

## Screens

<img src="assets/screens/screen-1.jpg" width="100%" alt="The sign-in page of HC Platform">

<sub>The sign-in page of HC Platform</sub>

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>
