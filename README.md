<!-- Showcase repository: the product is real and in use, its source code is private. -->

<a href="https://hc.epccwika.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="HC Platform. One workspace for Human Capital in WIKA's EPCC Division: certificates, assignments, training, people data."></picture></a>

<p align="center"><a href="https://hc.epccwika.tech"><b>Open hc.epccwika.tech</b></a> · <a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

<p align="center"><a href="#the-business">The business</a> · <a href="#product-tour">Product tour</a> · <a href="#for-developers">For developers</a></p>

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

## The business

HC Platform is the internal workspace of the Human Capital sub-division in the EPCC Division of PT Wijaya Karya (WIKA). HC operators, reviewers and admins use it to keep expert certificates, assignment letters, training records and employee master data in one database behind one sign-in, with an AI assistant called Buffy on top. It matters because SKK and SERKOM certificates are a hard requirement for entering a tender and a legal compliance item, so a stale or wrong certificate list can cost the division a bid. Designed, built and led by Nugraha Labib Mujaddid, IT Specialist at the EPCC Division, it replaced a set of Excel workbooks that no longer coped and is now being prepared to serve several WIKA divisions from one application.

### The problem

Before HC Platform, the list of expert certificates lived in one Excel workbook with separate sheets for the data, a pivot, a dashboard, updates and SERKOM entries. The pivot was refreshed by hand and the dashboard figures were text boxes pointing at old pivot cells, so management reports could miss certificates without anyone noticing.

The workbook computed expiry dates with a fixed formula of issue date plus 365 times five. That ignores leap years and the three year term of SERKOM certificates, so many expiry dates were off by a day and a few by much more. Most document links had been saved as file paths on one person's laptop: 190 links were broken for everyone else.

Tender work runs on short deadlines. The bid team asks HC for the certificate files of 10 to 20 experts about 30 minutes before the upload deadline. If two experts are merged by mistake, or a certificate has quietly expired, the tender dossier is wrong. There was no history of who changed which row, so mistakes could not be traced.

Other HC work had the same shape. One tender team letter touched six tools (Word, a local Excel file, a Google Sheet, a Google Doc, Drive and an AI chat) and 18 manual copy steps. Training plans and realisations sat in a separate recap workbook, and employee master data in another.

### Who uses it

| Role | What they do with it |
| --- | --- |
| **HC Operator** | Changes the data in the modules: certificates, letters, training and employee records. All operators are equal; every change is tied to the operator in the audit trail. |
| **Reviewer (Peninjau)** | HC staff who read CertTrack and DevTrack without any action that changes data. This is the default role of a new account. |
| **Admin** | Manages accounts and module access only and cannot change certificate data, so one person cannot create a shadow account, edit tender data and disable it again. |
| **CertTrack Observer** | An account from another sub-division that sees the dashboard, ledger and tender matrix only. The audit trail, renewal flow and export controls are not rendered for it. |
| **Project Observer** | A project account that sees DevTrack only for employees of the units chosen by the admin. The limit is applied on the server for every query. |
| **Project PIC** | Reads certificates, training and master data for one project and updates the project's manning and positions. |
| **Developer and Main Administrator** | Platform roles for the multi-division model: the developer works in DevTask and the developer room; the main administrator opens divisions and approves sensitive access. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/before-after-dark.svg"><img src="assets/before-after-light.svg" width="100%" alt="Before and after: Certificate status came from a workbook formula becomes Status is computed from the expiry date every time a page is read; Scans linked to files on one laptop becomes Files uploaded to the platform and served only after a session check; Tender dossier collected by hand before the deadline becomes Tender Matrix exports a recap workbook and a ZIP with one folder per person; No record of who changed a row becomes Every change is stored with its before and after values in the audit trail; Six tools and 18 copy steps for one tender letter becomes Memo in, team checked against the HCMS pull, Word letter generated (target: three hand-offs); Training recap in a separate workbook becomes One course dictionary feeding plan, calendar, realisation and a CV export; Employee master data in spreadsheets becomes Database EPCC with a position map, dashboards and a change history that can be undone."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/journey-dark.svg"><img src="assets/journey-light.svg" width="100%" alt="How work flows: Load or record certificates, Watch expiry, Run the renewal, Build a tender dossier, Form a tender team, Issue the assignment letter, Plan and realise training, Keep employee records, Ask Buffy, Review."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/value-dark.svg"><img src="assets/value-light.svg" width="100%" alt="What it changes: 190 / 190 broken certificate links recovered during the first migration from Excel; 18 to 3 target hand-offs per tender letter, from 18 manual copy steps (target, not yet measured); 6 to 1 tools opened per tender letter in the TaskTrack target; 99 to 100% right page and phrase found on 70 questions plus 10 negative ones; the old engine scored 67% and 64%; 5.6 to 1 MB Position Map page size after the rework; server time went from 1.9 s to 0.6 s; about 4 min time to restore the data into a new database in the first backup drill."></picture>

### Model and status

HC Platform is an internal WIKA system, not a product for sale. CertTrack has been live since 17 Sep 2026, TaskTrack since 19 Sep 2026 and DevTrack since 1 Oct 2026, all at hc.epccwika.tech behind a sign-in. Database EPCC, Buffy and DevTask followed in October and November 2026.

The next step is a multi-division platform: one application and one database for several WIKA divisions, each isolated from the others. The plan lists 63 issues and about 910 hours of work. Organisation tree, memberships, division scoped roles and row level security policies are already in the schema behind switches that are off, and the pilot division had not been run on staging or production as of 23 Nov 2026.

## Product tour

### 1. Sign-in, portal and access control

Every account signs in once and lands on the workspace portal, which shows only the apps its role may open and a list of what needs attention across modules. Admins manage accounts and a per-module access map, and the organisation tree prepares the platform for more WIKA divisions. The interface switches between Indonesian and English per account.

- Sign-in with Google or email and password; new devices are confirmed by an email code and the screen locks behind a six digit PIN when idle (when the security switch is on).
- The portal groups work by app: Buff Productivity, Expert Certification, Training & Development, Assignment Letters, Employee Master Data and Employee & Unit Profiles.
- Admins set Edit, View or Hidden per account and module; the map can only narrow what a role allows and is read from the database on every request.
- Admins manage accounts but cannot change module data, which keeps account control and data changes in separate hands.
- The organisation tree holds WIKA, its divisions and units; EPCC is active and other divisions are created inactive until isolation is in place.

<img src="assets/screens/01-login.jpg" width="100%" alt="Sign-in page with the Indonesian and English switch.">

<sub>Sign-in page with the Indonesian and English switch.</sub>

<p><img src="assets/screens/02-portal.jpg" width="49%" alt="Workspace portal for an HC operator: the apps the role may open and a Needs Attention list across modules."> <img src="assets/screens/03-user-management.jpg" width="49%" alt="User Management: one row per account with Edit, View or Hidden per module, plus Buffy and DevTask switches."></p>

<sub>Left: Workspace portal for an HC operator: the apps the role may open and a Needs Attention list across modules. · Right: User Management: one row per account with Edit, View or Hidden per module, plus Buffy and DevTask switches.</sub>

<p><img src="assets/screens/04-organisation.jpg" width="100%" alt="Organisation tree: WIKA, its divisions and units, with only EPCC active (unit codes masked)."></p>

<sub>Organisation tree: WIKA, its divisions and units, with only EPCC active (unit codes masked).</sub>

### 2. CertTrack: dashboard and certificate register

CertTrack replaced the certificate workbook. The dashboard tells the HC team what expires within 30, 60 and 90 days and what has already expired, and the register holds every SKK, SERKOM and PII certificate with its issuer, qualification, dates and document links. Status is never typed: it is computed from the expiry date each time the page is read.

- Dashboard cards for total, active, expiring within 90 days and expired certificates, split by SKK, SERKOM and PII.
- Needs Attention cards jump straight to renewals or to the expired list.
- The register sorts and filters by field, type, qualification and status, exports to Excel and opens an Excel import.
- The edit form validates the same way in the browser and on the server; expiry buttons add three years for SERKOM and five for SKK and PII, with leap days handled.
- Certificate, card and SIO links, up to ten extra links and uploaded files sit on one certificate; every save is written to the audit trail.

<img src="assets/screens/05-certtrack-dashboard.jpg" width="100%" alt="CertTrack overview with the Needs Attention cards, status totals and the split by certificate type.">

<sub>CertTrack overview with the Needs Attention cards, status totals and the split by certificate type.</sub>

<p><img src="assets/screens/06-certificate-register.jpg" width="49%" alt="Certificate Register with search, filters, Excel import and export; the expired row is highlighted."> <img src="assets/screens/07-certificate-edit.jpg" width="49%" alt="Edit form for one certificate: expert, type, field, qualification, issuer, dates and document links."></p>

<sub>Left: Certificate Register with search, filters, Excel import and export; the expired row is highlighted. · Right: Edit form for one certificate: expert, type, field, qualification, issuer, dates and document links.</sub>

### 3. CertTrack: tender matrix and renewals

When the bid team needs experts for a tender, HC sets the criteria in the Tender Matrix, ticks the people and downloads a package. Expired certificates are left out on their own. The renewal board lists every certificate close to expiry and tracks each one through its stages with an owner and a target date.

- Criteria by field, qualification, certificate type and remaining validity; eligibility is computed from the database at the moment of the query.
- The package name becomes the file name and the title of the Excel summary.
- The ZIP package holds one folder per person with the certificate files the browser could fetch, plus a manifest that lists every file that failed, with its link.
- The renewal watch window is 90, 180 or 365 days and is built from end dates, so certificates nobody has touched still appear.
- Stages: not started, collecting documents, submitted to LPJK, in assessment, completed. Stage, owner and target date save on change and go to the audit trail.

<img src="assets/screens/08-tender-matrix.jpg" width="100%" alt="Tender Matrix filtered to the HSE field with a package name and three experts selected for export.">

<sub>Tender Matrix filtered to the HSE field with a package name and three experts selected for export.</sub>

<p><img src="assets/screens/09-tender-candidates.jpg" width="49%" alt="Candidate list with certificates per person and the time left on the most relevant one."> <img src="assets/screens/10-renewals.jpg" width="49%" alt="Renewal board with stage totals and an editable stage and person in charge on every row."></p>

<sub>Left: Candidate list with certificates per person and the time left on the most relevant one. · Right: Renewal board with stage totals and an editable stage and person in charge on every row.</sub>

### 4. CertTrack: Excel import and audit trail

HC still receives certificate updates as Excel files, so the import is a guided wizard: choose the target, download the current data or a blank template, upload, validate, done. The browser reads the file and the server recomputes the difference before anything is written. The audit trail shows who did what and when, and edits can be opened to see each changed field.

- The same five-step import pattern (Target, Download, Upload, Validate, Done) is used across modules.
- Columns are matched automatically from the header row and can be adjusted; sample values show what each column holds.
- Rows are matched on NIP, certificate name and registration number; rows missing from the file are never deleted.
- Uploading an unchanged download produces no changes, so a round trip is safe.
- The audit trail filters by person, action type and date, and its filters live in the page address so a result can be shared.

<img src="assets/screens/11-import-columns.jpg" width="100%" alt="Import wizard, Upload step: every required column detected automatically in a filled template.">

<sub>Import wizard, Upload step: every required column detected automatically in a filled template.</sub>

<p><img src="assets/screens/12-import-review.jpg" width="49%" alt="Import review: new and changed rows next to the current values; certificates missing from the file are reported, not deleted, and an empty registration number is flagged."> <img src="assets/screens/13-audit-trail.jpg" width="49%" alt="Audit Trail with renewal stage changes, sign-ins and sign-outs, each with actor, time and details."></p>

<sub>Left: Import review: new and changed rows next to the current values; certificates missing from the file are reported, not deleted, and an empty registration number is flagged. · Right: Audit Trail with renewal stage changes, sign-ins and sign-outs, each with actor, time and details.</sub>

### 5. TaskTrack: assignment letters and the tender desk

TaskTrack produces the official assignment letters (Surat Tugas) of the division: tender teams, preparation teams, personnel secondment, clinic and auditor duty, and 5R PICs. The tender workbench groups everything that needs action. A new tender team starts from the memo the quantity surveyor sends; each person on it is checked against the HCMS pull before a Word letter is generated from the official template.

- Letter types each have their own workbench, history and recap; Word files are filled from tagged templates with docxtemplater.
- The workbench groups letters by state, such as Word ready to send and awaiting number and signature.
- A memo can be a Word file, an Excel file or a text PDF; it is read in the browser and scanned PDFs are refused.
- Each memo row is labelled, for example matched, name adjusted, NIP of someone else or NIP not found, and only doubtful rows need a decision.
- Assignees are stored as a snapshot of NIP, name, position and unit, so an issued letter does not change when master data does.
- A won tender creates its preparation team letter in one step; the signed PDF is matched back to the waiting letter by number, date and NIPs.

<img src="assets/screens/14-tasktrack-letters.jpg" width="100%" alt="Assignment Letters home: the tender team desk and the other letter types with their counts.">

<sub>Assignment Letters home: the tender team desk and the other letter types with their counts.</sub>

<p><img src="assets/screens/15-tender-workbench.jpg" width="49%" alt="Tender team workbench: active tenders, a Word letter ready to send and one waiting for its number."> <img src="assets/screens/16-memo-check.jpg" width="49%" alt="A team memo read in the browser and checked against the HCMS pull: one name adjusted, one NIP that belongs to someone else, one person not found."></p>

<sub>Left: Tender team workbench: active tenders, a Word letter ready to send and one waiting for its number. · Right: A team memo read in the browser and checked against the HCMS pull: one name adjusted, one NIP that belongs to someone else, one person not found.</sub>

<p><img src="assets/screens/17-tender-detail.jpg" width="100%" alt="A won tender with its issued letter, team roles and the button to create the preparation team letter."></p>

<sub>A won tender with its issued letter, team roles and the button to create the preparation team letter.</sub>

### 6. DevTrack: training from catalogue to CV

DevTrack holds training and development. One catalogue is the only source of course names, with old names kept as aliases, a mandatory flag and target job levels. An activity is planned, shows up in the calendar, and once held is marked as done with the people who attended. Each employee gets a training history and a CV that can be downloaded as PDF, Word or Excel.

- Overview with completion records, training this year, upcoming plans and the share of mandatory training completed.
- Catalogue entries carry mandatory or non-mandatory, BOD-1 to BOD-5 target levels and project or non-project scope.
- Dates are stored as a list of ranges because classes are often split over several days apart.
- The mandatory checklist per person follows the job level and job type from the master data.
- Project observer accounts see only employees of the units the admin chose.

<img src="assets/screens/18-devtrack-overview.jpg" width="100%" alt="DevTrack overview with completions, plans, the mandatory rate and the upcoming agenda.">

<sub>DevTrack overview with completions, plans, the mandatory rate and the upcoming agenda.</sub>

<p><img src="assets/screens/19-training-catalog.jpg" width="49%" alt="Training Catalog: type, target levels, job type, sessions and participants per course."> <img src="assets/screens/20-training-calendar.jpg" width="49%" alt="Calendar of planned and completed training for one month."></p>

<sub>Left: Training Catalog: type, target levels, job type, sessions and participants per course. · Right: Calendar of planned and completed training for one month.</sub>

<p><img src="assets/screens/21-training-cv.jpg" width="100%" alt="Training history of one employee with the mandatory checklist and CV downloads in PDF, Word and Excel."></p>

<sub>Training history of one employee with the mandatory checklist and CV downloads in PDF, Word and Excel.</sub>

### 7. Database EPCC: dashboards

Database EPCC is the master data for every employee in the division: identity, positions, units, contracts, performance and assessments. The overview lists what needs attention, such as contracts ending, expired decrees and assessments, and retirements. HC dashboards cover demographics, performance, the 9-box talent pool and assessments, with a presentation mode and PDF.

- Needs Attention cards for PKWT contracts ending within 30 days, expired decrees, expired assessments, retirements and incomplete records.
- Filters by employment status, unit, unit type, level, gender, generation, decree status, position status, talent box and change agent apply to every chart.
- The talent pool places each person in the 9-box grid from performance and capacity, split by BOD level.
- Recent activity lists each change with its author, linked to the change history.

<img src="assets/screens/22-epcc-overview.jpg" width="100%" alt="Database EPCC overview: items that need attention, headcount by status and recent changes.">

<sub>Database EPCC overview: items that need attention, headcount by status and recent changes.</sub>

<p><img src="assets/screens/23-epcc-demographics.jpg" width="49%" alt="Demographics dashboard: gender, work location, employment status, retirements and BOD level by generation."> <img src="assets/screens/24-epcc-talent-pool.jpg" width="49%" alt="Talent Pool dashboard with the 9-box grid and talent zones by BOD level."></p>

<sub>Left: Demographics dashboard: gender, work location, employment status, retirements and BOD level by generation. · Right: Talent Pool dashboard with the 9-box grid and talent zones by BOD level.</sub>

### 8. Database EPCC: employee records, position map and profiles

The employee list and the position map are editable grids: click a cell, type, press Enter. The position map groups people by unit in the order of the organisation, and every change goes through one write path that keeps a before and after record and can be undone. Employee profiles pull certificates, training and career events into one card.

- One dataset feeds Expert Certification, Training & Development and Assignment Letters.
- The position map shows structural position, unit, job class, level and employment status per person, including concurrent positions.
- The PKWT view tracks contract type, start and end per unit and flags contracts ending within 30 days.
- The import wizard covers identity, positions, PKWT contracts, performance, assessments, function history, HCMS and SAP exports and decree PDFs.
- The profile shows length of service, valid certificates, mandatory training and readiness for assignment or promotion.

<img src="assets/screens/25-position-map.jpg" width="100%" alt="Position Map: employees grouped by office, sub-division and project, editable in place.">

<sub>Position Map: employees grouped by office, sub-division and project, editable in place.</sub>

<p><img src="assets/screens/26-pkwt-contracts.jpg" width="49%" alt="PKWT view: active contracts by unit, contract type and contracts ending within 30 days."> <img src="assets/screens/27-employee-profile.jpg" width="49%" alt="Employee profile, using the built-in fictional sample that ships with the app."></p>

<sub>Left: PKWT view: active contracts by unit, contract type and contracts ending within 30 days. · Right: Employee profile, using the built-in fictional sample that ships with the app.</sub>

### 9. Buffy: the HC assistant

Each account that the admin allows gets its own assistant called Buffy inside Buff Productivity, a personal space with tasks, agenda, notes and a knowledge base. Buffy answers questions about HC data through read-only tools that run inside the app with the same access checks as the pages, and it cannot change module data. For policy questions it searches the uploaded documents and cites the page.

- Home shows today's tasks, events and priorities and accepts plain requests such as logging a task or summing up the agenda.
- Tasks come from personal work and from modules (CertTrack, DevTrack, TaskTrack, Database EPCC) and move across planned, in progress, waiting and done.
- Chat streams the answer and shows its source module and the time of the data.
- Knowledge accepts text-based PDF, Word, Excel, PowerPoint, CSV and plain text; images and scans are refused.
- Reminders and a morning briefing can reach the web, Telegram, WhatsApp and browser push.

<img src="assets/screens/28-buff-home.jpg" width="100%" alt="Buff Productivity home for one operator, with the request box and today's desk.">

<sub>Buff Productivity home for one operator, with the request box and today's desk.</sub>

<p><img src="assets/screens/29-buffy-chat.jpg" width="49%" alt="Buffy chat answering from the CertTrack tool. Local run without an AI model: the reply text comes from the repo's mock gateway, while the tool call and data are real app behaviour on fake data."> <img src="assets/screens/30-buff-tasks.jpg" width="49%" alt="Personal task board with tasks linked to CertTrack, TaskTrack, DevTrack and Database EPCC."></p>

<sub>Left: Buffy chat answering from the CertTrack tool. Local run without an AI model: the reply text comes from the repo's mock gateway, while the tool call and data are real app behaviour on fake data. · Right: Personal task board with tasks linked to CertTrack, TaskTrack, DevTrack and Database EPCC.</sub>

<p><img src="assets/screens/31-buffy-knowledge.jpg" width="100%" alt="Knowledge page where HC uploads text documents for Buffy; the search engine was not running in this local copy."></p>

<sub>Knowledge page where HC uploads text documents for Buffy; the search engine was not running in this local copy.</sub>

### 10. DevTask: the developer space

DevTask is the issue board the development team uses to build HC Platform itself, inside a separate developer space. Issues have keys like HC-12 that tie them to branches, pull requests and releases, and the columns follow the release flow from To Do through staging and human QA to production.

- Board, list, table, calendar, timeline, inbox and report views, with sprints, milestones, epics, relations and timers.
- Columns: To Do, On Progress, Deploy Staging, Lolos QA (QA passed), Deploy Production, Finish; only a person can move an issue into Lolos QA.
- Deploy hooks move issues to Deploy Staging or Deploy Production after a real release; a GitHub webhook logs pull requests and CI results on the issue.
- Problem reports from users land in an inbox to be accepted, rejected or marked as duplicates.
- A personal-token MCP endpoint lets a coding assistant read and update issues.

<img src="assets/screens/32-devtask-board.jpg" width="100%" alt="DevTask board for the HC Platform product with demo issues written for this local run.">

<sub>DevTask board for the HC Platform product with demo issues written for this local run.</sub>

<p><img src="assets/screens/33-devtask-issue.jpg" width="100%" alt="One issue opened from the board, with its details, activity and comments."></p>

<sub>One issue opened from the board, with its details, activity and comments.</sub>

## For developers

### Architecture

HC Platform is a modular monolith: one Next.js 15 application (App Router, React 19, TypeScript, Tailwind 4, shadcn/ui) serves every module, with server components for reads, server actions for writes and route handlers under /api for uploads, downloads, chat streaming and the MCP endpoint. Prisma 7 talks to PostgreSQL 18 through the pg driver adapter. Authentication is NextAuth v5 with JWT sessions.

Each module (CertTrack, TaskTrack, DevTrack, Database EPCC, Availability, Buffy, DevTask) has its own folder of pages, components and a lib folder that holds the business rules. Modules are switched on by environment flags, so a module can ship dark and be opened after HC has tested it. Shared rules, such as certificate status, NIP normalisation and audit writing, live in one place and are imported everywhere.

Two helper processes run next to the web app: a document search service for Buffy's knowledge base, and an AI gateway on loopback that hosts one agent per account. The agents never touch the database directly; they call a read-only MCP server that lives inside the same Next.js app and reuses each page's own data functions and access checks.

The schema has 152 Prisma models and 73 enums, built up through 130 migrations. Rows that belong to a division carry a divisiId, which prepares the move from one division to many: the application filters by division, and PostgreSQL row level security can enforce the same rule underneath.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How HC Platform is built."></picture>

### Data model

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/data-model-dark.svg"><img src="assets/data-model-light.svg" width="100%" alt="Data model: User, Employee, EmployeeCertification, CertificateDocument and RenewalTask, AuditLog, AssignmentLetter and AssignmentLetterAssignee, StTender and HcmsPegawai, TrainingProgram, TrainingEvent, TrainingParticipant, EmployeePosition, EpccUnit, EpccJabatan, AgentPengaturan, AgentTugas, AgentPengingat, DevProduk, DevStatus, DevIsu, Organisasi, Keanggotaan, PeranPlatform."></picture>

### Key flows

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-1-dark.svg"><img src="assets/flow-1-light.svg" width="100%" alt="Importing the certificate workbook: The operator picks the Excel file; SheetJS parses it in the browser and a guard rejects training or staff master files. Then Only the parsed rows go to a server action, which checks the operator's rights and recomputes the difference itself. Then Rows are matched on NIP, certificate name and registration number; there is no fuzzy matching, and rows with quality flags are shown in the preview. Then New and changed rows are upserted; rows missing from the file are reported but never deleted. Then One BULK_IMPORT audit entry is written for the upload, and statuses are recomputed from the expiry dates."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-2-dark.svg"><img src="assets/flow-2-light.svg" width="100%" alt="Exporting a tender package: The operator filters the Tender Matrix by field, qualification and status and ticks the experts. Then The browser builds a recap workbook named after the tender and the date. Then For the ZIP, it fetches each matching certificate file and places it in one folder per person named by NIP and name. Then A manifest workbook lists every file, including the ones that failed with their links, plus a read-me, so the archive never looks complete when it is not. Then The export is recorded in the audit trail."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-3-dark.svg"><img src="assets/flow-3-light.svg" width="100%" alt="From tender memo to signed letter: The memo arrives as Word, Excel or a text PDF and is read in the browser (scanned PDFs are refused). Then Each row is matched against the HCMS pull and labelled: match, name adjusted, NIP of someone else, NIP not found, duplicate, and so on. Then Only doubtful rows need a decision; the system never picks a person on its own. Then Roles and order are derived from the level rules, and docxtemplater fills the official template into a Word file. Then When the signed PDF comes back, its number, date and NIPs are read and matched to the waiting letter, and mismatches must be decided."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-4-dark.svg"><img src="assets/flow-4-light.svg" width="100%" alt="A Buffy question: The chat page posts the message and receives the answer as a server-sent event stream with a heartbeat and a rate limit. Then The account's own agent in the gateway decides which MCP tools to call; each tool is registered only if the account may open the matching page. Then Tools run inside the Next.js app on loopback with a per-agent token, call the same data functions as the pages and return read-only results. Then For policy questions, the search service returns evidence passages with page numbers before the model answers, and the citations in the answer are checked against that evidence afterwards. Then Tool calls are logged per account, and an answer that cannot be verified carries a warning."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-5-dark.svg"><img src="assets/flow-5-light.svg" width="100%" alt="Shipping a change: Work starts from a DevTask issue such as HC-12, on a branch and a pull request whose title carries the key. Then CI runs typecheck, lint and the node:test suite, migrates an empty database and compares it with the schema, and runs the cross-division leak checks. Then After a green CI on main, staging deploys automatically and the deploy hook moves the issue to Deploy Staging. Then A person tests on staging and moves the issue to Lolos QA; the server refuses that move from tools. Then A release button deploys to production only when CI is green and the QA gate passes; the issue moves to Deploy Production."></picture>

### Security

- Edge middleware protects every route by an exclusion list, so a new page is protected by default; it decides from the JWT only and imports no database code.
- Every page calls requireHalaman, which checks the session, the session version, the OTP and PIN gate, the role and the per-module access map read from the database on each request.
- Every mutating server action calls requireOperator for its module, and data changes go through mutateWithAudit so the audit entry cannot be skipped.
- Row level security policies filter division rows through a rls_divisi() function that reads a per-connection setting; each division gets its own connection pool, and the policies stay switched off until the staged rollout runbook is complete.
- Sign-in uses Google or email and password with bcrypt and a dummy hash against timing attacks; new devices are confirmed by an email code, and a six digit PIN locks the screen when idle.
- Emergency developer access is time boxed to at most 120 minutes, read-only, limited to one module of one division, and needs a second approver for pay or personal data.
- Uploaded files are stored outside the public folder under system generated names and served with nosniff, a sandbox content security policy and no-store.
- Buffy reads data only through read-only MCP tools on loopback with a per-agent token, rechecks eligibility on every request, and none of its write tools can change HC module data.

### Quality

- 324 test files under tests/ run with node:test through tsx; the technical document of 11 Nov 2026 counts 3,345 test cases.
- CI on every pull request runs typecheck, lint and the full test suite on self-hosted runners.
- A CI job applies all 130 migrations to an empty PostgreSQL and fails if the result differs from schema.prisma.
- A cross-division leak job seeds two divisions and runs 19 required isolation checks across modules, Buffy, the developer room and emergency access, plus a negative test with deliberate leaks that the scanner must catch.
- Document search was measured without the language model: on a 60 question set the right page was found 60 of 60 times and ranked first 46 times; on the 70 question HC procedure set it found the right page 65 times.
- The first restore drill matched 145 tables and 106 files in 206 seconds.

### Deployment and operations

Production runs on one company VPS: Cloudflare in front, Nginx as reverse proxy, and PM2 running the Next.js server and the document search service; the AI gateway runs as a separate service on loopback. There is no Docker in production.

A staging site with its own database holding a masked copy deploys automatically after a green CI on main.

Production releases start from a button in GitHub Actions, wait for green CI and pass a server-side QA gate; the deploy script pulls, installs, migrates, builds, recreates the PM2 process and checks the health endpoint.

Daily database and file backups stay on the server; encrypted copies made with age go to a separate server, every six hours for the database and daily for uploaded files.

The recovery point is 6 hours for the database and 24 hours for uploaded files; restoring the data into a new database takes about 4 minutes.

### Decisions

| Decision | Why |
| --- | --- |
| SheetJS instead of ExcelJS | ExcelJS lost the cached values of shared formulas in the source workbook, returning empty status cells and missing expiry dates. |
| Status computed, never stored as truth | A status computed from the expiry date on every read cannot go stale, which was the core failure of the old dashboard. |
| Never merge people by name | A wrong merge of two experts corrupts a tender dossier, which is worse than a duplicate that HC can see and fix. |
| Imports upsert and never delete | A row missing from a file may be an editing slip; the platform reports it instead of silently removing a certificate. |
| Snapshots in letters | A letter must keep the position and unit a person held on the day it was issued, even after the master data changes. |
| Edge middleware without database code | The middleware runs on the Edge runtime; one Prisma import would break every route, so permission there comes from the JWT and the database check happens per page. |
| Buffy behind read-only MCP tools | The assistant can only see what the account can already open in the app, and it cannot change HC data through chat. |
| Row level security as a second layer | Application filters can be forgotten in new code; policies in PostgreSQL keep divisions apart even when a query misses the filter. |

### Built with

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="HC Platform stack."></picture>

### Engineering highlights

- Access is checked three times: edge middleware, a guard on every page, and a guard inside every server action.
- Buffy reads data only through read-only MCP tools, and each account gets its own agent.
- Document search combines keyword and embedding search with reranking. On a test of 70 questions plus 10 negative ones it found the right page and phrase 99 to 100 percent of the time.
- Row level security isolates divisions in the database itself, not only in application code.
- Releases to production go through a button and a QA gate. Staging deploys automatically.

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>

## Related

- [Q-NEXUS for WIKA EPCC](https://github.com/nugrahalabib/wika-q-nexus-showcase)
- [DashPro for WIKA EPCC](https://github.com/nugrahalabib/wika-pms-showcase)
- [Spead AI Pro for WIKA EPCC](https://github.com/nugrahalabib/spead-pro-wika-showcase)
- [All my work on GitHub](https://github.com/nugrahalabib)
