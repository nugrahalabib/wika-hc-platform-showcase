<!-- Showcase repository: the product is real and in use, its source code is private. -->

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img src="assets/banner-light.svg" width="100%" alt="HC Platform. One workspace for Human Capital in Wijaya Karya's EPCC Division: certificates, assignments, training, people data."></picture>

<p align="center"><a href="https://github.com/nugrahalabib">More of my work</a> · <a href="https://nugrahalabib.com">nugrahalabib.com</a> · <a href="mailto:nugrahalabib@gmail.com">Email</a></p>

<p align="center"><a href="#the-business">The business</a> · <a href="#product-tour">Product tour</a> · <a href="#for-developers">For developers</a></p>

## Overview

HC Platform is an internal web application for the Human Capital sub-division of the EPCC Division at PT Wijaya Karya. Operators, reviewers, project PICs and admins use it every day. Ten modules share one sign-in and one database.

It replaced a set of Excel workbooks and standalone tools that no longer coped. The first workbook tracked expert certificates (SKK and SERKOM), which decide whether the division can enter a tender. Assignment letters, training, employee master data and profiles, workforce availability, SKPK points, development analytics and a monthly payroll check followed, with an AI assistant for every account.

The platform is now moving to a multi-division model: one application, one database, and row level security so each division sees only its own data.

| | |
| --- | --- |
| **Status** | Live |
| **Role** | Designed, built and led by Nugraha Labib Mujaddid, Lead AI Engineer for digital transformation in the EPCC Division of PT Wijaya Karya (Persero) Tbk. |
| **Period** | Since 2026 |
| **Source** | Private. This repository presents the product; the code is not published. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/features-dark.svg"><img src="assets/features-light.svg" width="100%" alt="What HC Platform does: Expert Certification, Assignment Letters, Training & Development, Employee Master Data and Profiles, Workforce Availability, SKPK Points and Payroll Review, Buffy, DevTask and multi-division."></picture>

## The business

HC Platform is the internal workspace of the Human Capital sub-division in the EPCC Division of PT Wijaya Karya. HC operators, reviewers, project PICs and admins sign in once and reach ten modules: expert certificates, SKPK points, training, assignment letters, employee master data, employee and unit profiles, workforce availability, development analytics, a monthly payroll review desk and Buff Productivity with its AI assistant Buffy. It matters because SKK and SERKOM certificates are a hard requirement for entering a tender and a legal compliance item, and because every other HC decision, from a tender team to project manning and pay, reads the same employee record. Designed, built and led by Nugraha Labib Mujaddid, Lead AI Engineer for digital transformation in the EPCC Division, it replaced a set of Excel workbooks and standalone tools that no longer coped and is being prepared to serve several Wijaya Karya divisions from one application.

### The problem

Before HC Platform, the list of expert certificates lived in one Excel workbook with separate sheets for the data, a pivot, a dashboard, updates and SERKOM entries. The pivot was refreshed by hand and the dashboard figures were text boxes pointing at old pivot cells, so management reports could miss certificates without anyone noticing.

The workbook computed expiry dates with a fixed formula of issue date plus 365 times five. That ignores leap years and the three year term of SERKOM certificates, so many expiry dates were off by a day and a few by much more. Most document links had been saved as file paths on one person's laptop: 190 links were broken for everyone else.

Tender work runs on short deadlines. The bid team asks HC for the certificate files of 10 to 20 experts about 30 minutes before the upload deadline. If two experts are merged by mistake, or a certificate has quietly expired, the tender dossier is wrong. There was no history of who changed which row, so mistakes could not be traced.

Other HC work had the same shape. One tender team letter touched six tools (Word, a local Excel file, a Google Sheet, a Google Doc, Drive and an AI chat) and 18 manual copy steps. Training plans and realisations sat in a recap workbook, employee master data in another, the manning schedule in a standalone HTML file, SKPK points in a laptop program feeding a shared Excel that must be updated every two weeks, and the monthly salary check in a large comparison workbook.

### Who uses it

| Role | What they do with it |
| --- | --- |
| **HC Operator** | Changes the data in the modules: certificates, letters, training, employee records, manning, SKPK points and the monthly payroll check. All operators are equal; every change is tied to the operator in the audit trail. |
| **Reviewer (Peninjau)** | HC staff who read the modules without any action that changes data. This is the default role of a new account. |
| **Admin** | Manages accounts, the per-module access map, module status labels and the organisation tree, and cannot change module data, so one person cannot create a shadow account, edit tender data and disable it again. |
| **Project PIC** | Sees certificates, training and master data only for the projects the admin assigned, with a per-column checklist of what data the account may see, and keeps the project's manning plan up to date from a Project Summary page. |
| **CertTrack and Project Observers** | Accounts from other sub-divisions or projects that see only the dashboard, register and tender matrix, or only training for their own units. The limit is applied on the server for every query. |
| **Manager** | Sees the team view in Buff Productivity: each staff member's module follow-ups, assigned tasks and daily work log. |
| **Developer and Main Administrator** | Platform roles for the multi-division model: the developer works in DevTask and the developer room and answers user reports; the main administrator opens divisions and approves sensitive access such as pay data. |

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/before-after-dark.svg"><img src="assets/before-after-light.svg" width="100%" alt="Before and after: Certificate status came from a workbook formula becomes Status is computed from the expiry date every time a page is read; Tender dossier collected by hand before the deadline becomes Tender Matrix exports a recap workbook and a ZIP with one folder per person; Six tools and 18 copy steps for one tender letter becomes Memo in, team checked against the HCMS pull, Word letter generated (target: three hand-offs); Training recap in a separate workbook becomes One course catalogue feeding plan, calendar, realisation and a CV export; Employee master data in spreadsheets becomes One write path with a recorded basis for every change, dashboards and a revert button; Manning schedule in a standalone HTML file and project Excel sheets becomes Workforce Availability with ranked candidates, monthly manning per project and plan revisions; SKPK points refreshed by a laptop program and a shared Excel becomes A web routine drives the laptop check, writes the Excel from the server and checks it daily; Monthly salary differences hunted in a comparison workbook becomes A review desk compares the SAP pull with last month, master data and 34 rules, and never writes to SAP."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/journey-dark.svg"><img src="assets/journey-light.svg" width="100%" alt="How work flows: Load or record certificates, Watch expiry and renew, Build a tender dossier, Form a tender team, Plan and realise training, Keep employee records, Staff a project, Update SKPK points, Review the monthly payroll, Ask Buffy, report a problem."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/value-dark.svg"><img src="assets/value-light.svg" width="100%" alt="What it changes: 190 / 190 broken certificate links recovered; 10 modules behind one sign-in; 18 to 3 target hand-offs per tender letter; 99 to 100% right page found on 70 test questions; 34 payroll rules checked every month; about 4 min to restore data into a new database."></picture>

### Model and status

HC Platform is an internal Wijaya Karya system, not a product for sale. Expert Certification, Assignment Letters and Training & Development run in production behind a sign-in. SKPK Points (16 Oct 2026), Employee Master Data with the profiles (24 Oct) and Workforce Availability (27 Oct) followed in production, together with Buffy and DevTask. Development Analytics runs in production as a Beta, and the Payroll Review desk was built in November 2026. In November the modules were renamed after their function and the whole interface became bilingual, Indonesian and English per account.

Releases now go live on their own after a merge: CI, staging, a smoke test on staging and production, and an automatic return to the previous release if the smoke test proves the new one broken. The next step is a multi-division platform: one application and one database for several Wijaya Karya divisions, each isolated from the others. Organisation tree, memberships, division scoped roles, per-division module switches and row level security policies are already in the schema behind switches that are off, and the pilot division had not been run on staging or production as of 23 Nov 2026.

## Product tour

### 1. Sign-in, portal and access control

Every account signs in once and lands on the workspace portal, which shows only the modules its role may open, a Needs Attention list across modules and a Recent Activity feed. Admins manage accounts with a per-module access map, choose each module's status label and order on the portal, and keep the organisation tree that prepares the platform for more Wijaya Karya divisions. The interface switches between Indonesian and English per account.

- Sign-in with Google or email and password; new devices can be confirmed by an email code and the screen locks behind a six digit PIN when idle (when the security switch is on).
- The portal shows ten modules: Buff Productivity, Expert Certification, SKPK Points, Training & Development, Assignment Letters, Employee Master Data, Employee & Unit Profiles, Workforce Availability, Development Analytics and Payroll Review.
- Needs Attention groups what is due across modules with one button per item; Recent Activity merges the changes of every module the account may open and folds repeated sign-ins into one daily summary.
- Admins set Edit, View or Hidden per account and module; the map can only narrow what a role allows and is read from the database on every request.
- Module status labels (Standard, Beta, On progress, Maintenance) and the card order are chosen by the admin, not written in code.
- A Project PIC account gets a per-column checklist of the data it may see; unticked columns are never sent to the browser.

<img src="assets/screens/02-portal.jpg" width="100%" alt="Workspace portal for an HC operator: an update on her own problem report and the ten modules, with Development Analytics marked Beta.">

<sub>Workspace portal for an HC operator: an update on her own problem report and the ten modules, with Development Analytics marked Beta.</sub>

<p><img src="assets/screens/35-portal-attention-activity.jpg" width="49%" alt="Needs Attention across modules next to the Recent Activity feed with before and after values and a daily sign-in summary."> <img src="assets/screens/01-login.jpg" width="49%" alt="Sign-in page with Google, the email and password option and the Indonesian and English switch."></p>

<sub>Left: Needs Attention across modules next to the Recent Activity feed with before and after values and a daily sign-in summary. · Right: Sign-in page with Google, the email and password option and the Indonesian and English switch.</sub>

<p><img src="assets/screens/03-user-management.jpg" width="49%" alt="User Management: one row per account with Edit, View or Hidden per module, module PIC markers and Buffy and DevTask switches."> <img src="assets/screens/34-module-status.jpg" width="49%" alt="Modules tab: the admin sets the portal order and the status label of each module; only Development Analytics carries Beta."></p>

<sub>Left: User Management: one row per account with Edit, View or Hidden per module, module PIC markers and Buffy and DevTask switches. · Right: Modules tab: the admin sets the portal order and the status label of each module; only Development Analytics carries Beta.</sub>

<p><img src="assets/screens/37-pic-data-checklist.jpg" width="49%" alt="A Project PIC account with its projects and the checklist of data it may see: work, contract and assessment data open, personal and pay data closed."> <img src="assets/screens/04-organisation.jpg" width="49%" alt="Organisation tree: Wijaya Karya, its divisions and the EPCC sub-divisions and projects, with only EPCC active (codes are invented)."></p>

<sub>Left: A Project PIC account with its projects and the checklist of data it may see: work, contract and assessment data open, personal and pay data closed. · Right: Organisation tree: Wijaya Karya, its divisions and the EPCC sub-divisions and projects, with only EPCC active (codes are invented).</sub>

### 2. Expert Certification: dashboard and certificate register

Expert Certification (formerly CertTrack) replaced the certificate workbook. The dashboard tells the HC team what expires within 30, 60 and 90 days and what has already expired, and the register holds every SKK, SERKOM and PII certificate with its issuer, qualification, dates and document links. Status is never typed: it is computed from the expiry date each time the page is read.

- Needs Attention cards jump straight to renewals or to the expired list.
- Dashboard totals for all, active, expiring within 90 days and expired certificates, split by SKK, SERKOM and PII, with a 12 month expiry forecast.
- The register sorts and filters by field, type, qualification and status, exports to Excel and opens the Excel import.
- The edit form validates the same way in the browser and on the server; expiry buttons add three years for SERKOM and five for SKK and PII, with leap days handled.
- Certificate, card and SIO links, up to ten extra links and uploaded files sit on one certificate; experts from outside the company keep their certificates in the register too.
- Observer accounts from other sub-divisions see the dashboard, register and tender matrix only.

<img src="assets/screens/05-certtrack-dashboard.jpg" width="100%" alt="Expert Certification overview with the Needs Attention cards, status totals and the split by certificate type.">

<sub>Expert Certification overview with the Needs Attention cards, status totals and the split by certificate type.</sub>

<p><img src="assets/screens/06-certificate-register.jpg" width="49%" alt="Certificate Register with search, filters, Excel import and export; expired and expiring rows are tinted."> <img src="assets/screens/07-certificate-edit.jpg" width="49%" alt="Edit form for one certificate: expert, type, field, qualification, issuer, dates with the precise expiry calculator, and document links."></p>

<sub>Left: Certificate Register with search, filters, Excel import and export; expired and expiring rows are tinted. · Right: Edit form for one certificate: expert, type, field, qualification, issuer, dates with the precise expiry calculator, and document links.</sub>

<p><img src="assets/screens/36-cert-observer-view.jpg" width="100%" alt="The same dashboard for an observer from another sub-division: three menu items only and no renewal or audit controls."></p>

<sub>The same dashboard for an observer from another sub-division: three menu items only and no renewal or audit controls.</sub>

### 3. Expert Certification: tender matrix and renewals

When the bid team needs experts for a tender, HC sets the criteria in the Tender Matrix, ticks the people and downloads a package. Expired certificates are left out on their own. The renewal board lists every certificate close to expiry and tracks each one through its stages with an owner and a target date.

- Criteria by field, qualification, certificate type and remaining validity; eligibility is computed from the database at the moment of the query.
- The package name becomes the file name and the title of the Excel summary.
- The ZIP package holds one folder per person with the certificate files the browser could fetch, plus a manifest that lists every file that failed, with its link.
- The renewal watch window is 90, 180 or 365 days and is built from end dates, so certificates nobody has touched still appear.
- Stages: not started, collecting documents, submitted to LPJK, in assessment, completed. Stage, owner and target date save on change and go to the audit trail.

<img src="assets/screens/08-tender-matrix.jpg" width="100%" alt="Tender Matrix filtered to the HSE field with a package name and three experts selected for export.">

<sub>Tender Matrix filtered to the HSE field with a package name and three experts selected for export.</sub>

<p><img src="assets/screens/09-tender-candidates.jpg" width="49%" alt="Candidate list with one expert opened to show the certificates that meet the criteria and their validity."> <img src="assets/screens/10-renewals.jpg" width="49%" alt="Renewal board with stage totals and an editable stage and person in charge on every row."></p>

<sub>Left: Candidate list with one expert opened to show the certificates that meet the criteria and their validity. · Right: Renewal board with stage totals and an editable stage and person in charge on every row.</sub>

### 4. Expert Certification: Excel import and audit trail

HC still receives certificate updates as Excel files, so the import is a guided wizard: choose the target, download the current data or a blank template, upload, validate, done. The browser reads the file and the server recomputes the difference before anything is written. The audit trail shows who did what and when, and edits can be opened to see each changed field.

- The same five-step import pattern (Target, Download, Upload, Validate, Done) is used across modules.
- Columns are matched automatically from the header row and can be adjusted; sample values show what each column holds.
- Rows are matched on NIP, certificate name and registration number; rows missing from the file are never deleted.
- Uploading an unchanged download produces no changes, so a round trip is safe.
- The audit trail filters by person, action type and date, and its filters live in the page address so a result can be shared.

<img src="assets/screens/11-import-columns.jpg" width="100%" alt="Import wizard, Upload step: every required column detected automatically in a filled template.">

<sub>Import wizard, Upload step: every required column detected automatically in a filled template.</sub>

<p><img src="assets/screens/12-import-review.jpg" width="49%" alt="Import review: three changed and five new certificates next to the current values; certificates missing from the file are reported, not deleted, and an empty registration number is flagged."> <img src="assets/screens/13-audit-trail.jpg" width="49%" alt="Audit Trail searched for certificate events: the Excel import and renewal changes, each with actor, time and details."></p>

<sub>Left: Import review: three changed and five new certificates next to the current values; certificates missing from the file are reported, not deleted, and an empty registration number is flagged. · Right: Audit Trail searched for certificate events: the Excel import and renewal changes, each with actor, time and details.</sub>

### 5. Assignment Letters: letters and the tender desk

Assignment Letters (formerly TaskTrack) produces the official letters of the division: tender teams, preparation teams, personnel secondment, clinic and auditor duty, and 5R PICs. Each letter moves through fill in, Word and send, awaiting number, issued. A tender team starts from the memo the quantity surveyor sends; each person on it is checked against the HCMS pull before a Word letter is generated from the official template.

- Six letter types each have their own workbench, history and recap; Word files are filled from tagged templates with docxtemplater and can be previewed in the app.
- A memo can be a Word file, an Excel file, a text PDF or pasted text; it is read in the browser and scanned PDFs are refused.
- Each memo row is labelled, for example matched, name adjusted, NIP of someone else or NIP not found, and only doubtful rows need a decision; the system never picks a person on its own.
- The HCMS file is read in the browser and only whitelisted columns reach the server; a differences view compares it with the master data without changing anything.
- Assignees are stored as a snapshot of NIP, name, position and unit, so an issued letter does not change when master data does.
- A report shows tender results and win rates by general manager and each key person's workload as leader, deputy or design leader.

<img src="assets/screens/14-tasktrack-letters.jpg" width="100%" alt="Assignment Letters home: the tender team desk and the other letter types with their counts and pending actions.">

<sub>Assignment Letters home: the tender team desk and the other letter types with their counts and pending actions.</sub>

<p><img src="assets/screens/15-tender-workbench.jpg" width="49%" alt="Tender team workbench: active tenders grouped by next step, from memo to review to awaiting a number."> <img src="assets/screens/16-memo-check.jpg" width="49%" alt="A team memo read in the browser and checked against the HCMS pull: one name adjusted, one NIP that belongs to someone else, one person not found."></p>

<sub>Left: Tender team workbench: active tenders grouped by next step, from memo to review to awaiting a number. · Right: A team memo read in the browser and checked against the HCMS pull: one name adjusted, one NIP that belongs to someone else, one person not found.</sub>

<p><img src="assets/screens/17-tender-detail.jpg" width="49%" alt="A won tender with its issued letter, team roles and the button that creates the preparation team letter."> <img src="assets/screens/38-tender-list.jpg" width="49%" alt="Tender list with effective date, letter number, general manager, team officials, letter status and tender result."></p>

<sub>Left: A won tender with its issued letter, team roles and the button that creates the preparation team letter. · Right: Tender list with effective date, letter number, general manager, team officials, letter status and tender result.</sub>

<p><img src="assets/screens/39-tender-report.jpg" width="49%" alt="Tender report: results and win rates by general manager, and the workload of each key person."> <img src="assets/screens/40-hcms-differences.jpg" width="49%" alt="HCMS pull compared with the master data person by person: name and job differences, people missing on either side and a person placed in another division."></p>

<sub>Left: Tender report: results and win rates by general manager, and the workload of each key person. · Right: HCMS pull compared with the master data person by person: name and job differences, people missing on either side and a person placed in another division.</sub>

<p><img src="assets/screens/41-letter-preview.jpg" width="100%" alt="A draft 5R PIC letter in the in-app Word preview, with the number placeholder waiting for the secretariat."></p>

<sub>A draft 5R PIC letter in the in-app Word preview, with the number placeholder waiting for the secretariat.</sub>

### 6. Training & Development

Training & Development (formerly DevTrack) holds training plans and realisations. One catalogue is the only source of course names, with old names kept as aliases, a mandatory flag and target job levels. A session is planned, shows up in the calendar, and once held is marked as done with the people who attended. Each employee gets a training history and a CV that can be downloaded as PDF, Word or Excel.

- Overview with completion records, training this year, upcoming plans, the mandatory completion rate and a per course table for each year.
- Catalogue entries carry mandatory or non-mandatory, BOD-1 to BOD-5 target levels and project or non-project scope, and list who still needs the course.
- Plans are split into upcoming, in progress, past due, no date and cancelled from their dates, and schedule clashes are checked before saving.
- Dates are stored as a list of ranges because classes are often split over several days apart; a batch can hold its assignment letters.
- The mandatory checklist per person follows the job level and job type from the master data; project observer accounts see only their own units.

<img src="assets/screens/18-devtrack-overview.jpg" width="100%" alt="Training overview with completions, plans for this year, the mandatory rate and follow-up items.">

<sub>Training overview with completions, plans for this year, the mandatory rate and follow-up items.</sub>

<p><img src="assets/screens/19-training-catalog.jpg" width="49%" alt="Training Catalog: type, target levels, job type, sessions and participants per course."> <img src="assets/screens/20-training-calendar.jpg" width="49%" alt="Calendar of planned and completed sessions for November 2026."></p>

<sub>Left: Training Catalog: type, target levels, job type, sessions and participants per course. · Right: Calendar of planned and completed sessions for November 2026.</sub>

<p><img src="assets/screens/21-training-cv.jpg" width="49%" alt="Training history of one employee with the mandatory checklist and CV downloads in PDF, Word and Excel."> <img src="assets/screens/42-training-plans.jpg" width="49%" alt="Plan list split by state, with past due and running sessions highlighted and a mark as completed action."></p>

<sub>Left: Training history of one employee with the mandatory checklist and CV downloads in PDF, Word and Excel. · Right: Plan list split by state, with past due and running sessions highlighted and a mark as completed action.</sub>

<p><img src="assets/screens/43-completed-by-course.jpg" width="49%" alt="Completions per course for 2026, split into mandatory and non-mandatory, with sessions and participants."> <img src="assets/screens/44-training-batch.jpg" width="49%" alt="One completed batch with its attached assignment letter and participants with level, mandatory tag and attendance."></p>

<sub>Left: Completions per course for 2026, split into mandatory and non-mandatory, with sessions and participants. · Right: One completed batch with its attached assignment letter and participants with level, mandatory tag and attendance.</sub>

<p><img src="assets/screens/45-mark-completed.jpg" width="100%" alt="Marking a running batch as completed by ticking which planned participants attended."></p>

<sub>Marking a running batch as completed by ticking which planned participants attended.</sub>

### 7. Employee Master Data: dashboards

Employee Master Data (formerly Database EPCC) is the master record for every employee in the division: identity, positions, units, contracts, performance and assessments. The overview lists what needs attention, such as contracts ending, expired decrees and assessments, and retirements. HC dashboards cover demographics, performance, the 9-box talent pool and assessments, with a presentation mode for meetings.

- Needs Attention cards for PKWT contracts ending within 30 days, people not yet placed, expired decrees, expired assessments and incomplete records.
- Filters by employment status, unit, unit type, level, gender, generation, decree status, position status and talent box apply to every chart.
- The talent pool places each person in the 9-box grid from performance and capacity, split by BOD level.
- Pay values stay hidden behind a Show salary switch and only for accounts with pay rights approved by the main administrator.
- Presentation mode turns the dashboards into full screen slides.

<img src="assets/screens/22-epcc-overview.jpg" width="100%" alt="Employee Master Data overview: items that need attention, headcount by status and the team's recent changes with before and after values.">

<sub>Employee Master Data overview: items that need attention, headcount by status and the team's recent changes with before and after values.</sub>

<p><img src="assets/screens/23-epcc-demographics.jpg" width="49%" alt="Demographics dashboard: gender, work location, employment status, retirement wave and job class."> <img src="assets/screens/24-epcc-talent-pool.jpg" width="49%" alt="Talent Pool dashboard with the 9-box grid and talent zones by BOD level."></p>

<sub>Left: Demographics dashboard: gender, work location, employment status, retirement wave and job class. · Right: Talent Pool dashboard with the 9-box grid and talent zones by BOD level.</sub>

<p><img src="assets/screens/46-performance-dashboard.jpg" width="49%" alt="Performance dashboard: position status, assessment validity, top performers and the spread of performance categories."> <img src="assets/screens/47-assessment-dashboard.jpg" width="49%" alt="Assessment dashboard: assessed employees, validity status and the month each reassessment falls due."></p>

<sub>Left: Performance dashboard: position status, assessment validity, top performers and the spread of performance categories. · Right: Assessment dashboard: assessed employees, validity status and the month each reassessment falls due.</sub>

<p><img src="assets/screens/51-presentation-mode.jpg" width="100%" alt="Presentation mode: the HC dashboards as full screen slides."></p>

<sub>Presentation mode: the HC dashboards as full screen slides.</sub>

### 8. Employee Master Data: records, changes and import

The employee list and the position map are editable grids: click a cell, type, press Enter. A change of unit, position or position status asks for the type of change and its basis (decree, assignment letter or internal), goes through one write path that keeps a before and after record, and can be reverted. Projects are kept once here and read by every module.

- One dataset feeds Expert Certification, Training, Assignment Letters, Workforce Availability, Payroll Review and the profiles.
- The position map groups people by unit in the order of the organisation, including concurrent positions.
- Every write records before and after values plus an audit entry and can be reverted from the change history.
- The import wizard covers identity, positions, PKWT contracts, performance, assessments, function history, HCMS and SAP exports and decree PDFs, and validates per person before applying.
- Project data holds each project's reference fields, such as SPK, size, location, owner and cost center, for every module.

<img src="assets/screens/25-position-map.jpg" width="100%" alt="Position Map: employees grouped by unit, editable in place, with badges showing who last changed a record.">

<sub>Position Map: employees grouped by unit, editable in place, with badges showing who last changed a record.</sub>

<p><img src="assets/screens/48-change-position.jpg" width="49%" alt="Change position drawer: each field before and after a promotion, with the type of change and the decree."> <img src="assets/screens/49-change-history-revert.jpg" width="49%" alt="Change history with before and after values, the person who made each change and a Revert button."></p>

<sub>Left: Change position drawer: each field before and after a promotion, with the type of change and the decree. · Right: Change history with before and after values, the person who made each change and a Revert button.</sub>

<p><img src="assets/screens/26-pkwt-contracts.jpg" width="49%" alt="PKWT view: active project contracts by unit and contracts ending within 30 days."> <img src="assets/screens/50-master-data-import.jpg" width="49%" alt="Import wizard validating an edited sheet: field changes per person, with one invalid value rejected before anything is applied."></p>

<sub>Left: PKWT view: active project contracts by unit and contracts ending within 30 days. · Right: Import wizard validating an edited sheet: field changes per person, with one invalid value rejected before anything is applied.</sub>

<p><img src="assets/screens/52-project-data.jpg" width="100%" alt="Project data drawer with the reference fields of one project (the work unit code is masked)."></p>

<sub>Project data drawer with the reference fields of one project (the work unit code is masked).</sub>

### 9. Employee & Unit Profiles

Employee & Unit Profiles (formerly Division Profile) gives one page per person and one per project or unit, built from the same data plus certificates, training, assignments and availability from the other modules. HC uses them to judge readiness, plan succession and compare candidates without collapsing people into one score.

- The employee profile shows length of service, valid certificates, mandatory training, readiness for assignment or promotion and a timeline of positions and decrees.
- The Talent Card can be printed or downloaded with the sections chosen per item, with a live A4 preview and a choice of language.
- Comparison sets up to four candidates side by side with strengths and items to check, and records which one was chosen and why.
- The Unit Profile summarises the team, certificate status, upcoming assignments, key positions with successors, milestones and HR risks.
- Talent spread of a unit is shown only for groups of five people or more.

<img src="assets/screens/27-employee-profile.jpg" width="100%" alt="Employee profile: service length, certificates, mandatory training, readiness and a statistics chart.">

<sub>Employee profile: service length, certificates, mandatory training, readiness and a statistics chart.</sub>

<p><img src="assets/screens/53-talent-card.jpg" width="49%" alt="Talent Card print options: sections chosen per item while the A4 preview updates."> <img src="assets/screens/54-employee-timeline.jpg" width="49%" alt="Employee timeline filtered to positions and decrees."></p>

<sub>Left: Talent Card print options: sections chosen per item while the A4 preview updates. · Right: Employee timeline filtered to positions and decrees.</sub>

<p><img src="assets/screens/55-comparison.jpg" width="49%" alt="Comparison of three candidates with strengths, items to check and a shared statistics chart."> <img src="assets/screens/56-unit-profile.jpg" width="49%" alt="Unit Profile of a project: team, certificate status, upcoming assignments and succession gaps."></p>

<sub>Left: Comparison of three candidates with strengths, items to check and a shared statistics chart. · Right: Unit Profile of a project: team, certificate status, upcoming assignments and succession gaps.</sub>

<p><img src="assets/screens/57-unit-key-positions.jpg" width="100%" alt="Key positions of a project with the required certificate, the current holder and the named successor."></p>

<sub>Key positions of a project with the required certificate, the current holder and the named successor.</sub>

### 10. Workforce Availability

Workforce Availability (formerly Employee Availability) is the pool of experts for staffing EPCC projects. Each person is listed per position group and project size with a status against a cut-off date: available now, within three months or not available. HC uses it to see when people free up, fill the 16 standard positions of planned projects from ranked candidates, keep a monthly plan and actuals grid per project, and clean the data through a queue of findings.

- 16 position groups, four project sizes and three statuses; one person can fill only one position across all projects.
- Candidates are ranked same group and size first, then the same group in other sizes, then everyone.
- Project Manning replaces the project Excel with planned and actual months per position, unnamed vacancies and vendor posts.
- A project is flagged when last month's actuals are still unconfirmed after the 10th.
- Data Cleanup works out findings in seven queues every time the page loads and shows the exact field changes before anything is written.

<img src="assets/screens/58-availability-overview.jpg" width="100%" alt="Availability overview: what needs attention, four headline counts against the cut-off and when each position group becomes available.">

<sub>Availability overview: what needs attention, four headline counts against the cut-off and when each position group becomes available.</sub>

<p><img src="assets/screens/59-manning-schedule.jpg" width="49%" alt="Manning Schedule filtered to people available within three months, with the planned project they were picked for."> <img src="assets/screens/60-position-summary.jpg" width="49%" alt="Position summary filtered to the engineering groups, with each group's candidates and their availability."></p>

<sub>Left: Manning Schedule filtered to people available within three months, with the planned project they were picked for. · Right: Position summary filtered to the engineering groups, with each group's candidates and their availability.</sub>

<p><img src="assets/screens/61-project-lineup.jpg" width="49%" alt="The 16 position line-up of a planned project, with the candidate picker ranking the recommended person first."> <img src="assets/screens/62-project-manning.jpg" width="49%" alt="Project Manning: planned and actual months per position, vacancies, monthly totals and flags for unconfirmed actuals."></p>

<sub>Left: The 16 position line-up of a planned project, with the candidate picker ranking the recommended person first. · Right: Project Manning: planned and actual months per position, vacancies, monthly totals and flags for unconfirmed actuals.</sub>

<p><img src="assets/screens/63-data-cleanup.jpg" width="100%" alt="Data Cleanup review step: decisions from two queues with the exact field changes before anything is written."></p>

<sub>Data Cleanup review step: decisions from two queues with the exact field changes before anything is written.</sub>

### 11. Project Summary for project PICs

A Project PIC signs in to a portal that opens with Your projects, then follows each project on one Project Summary page: what needs follow-up from manning, certificates, PKWT contracts and training, a short guide, and actions to set the manning plan as a numbered revision and to turn on extra calculations. Every query is filtered to the PIC's own projects.

- Follow-ups come from four modules: manning, certificates within 90 days, contracts within 60 days and training within 30 days.
- Set plan saves the line-up as a numbered revision that never changes; the dashboard lists additions, archives and changes since the last revision.
- Optional extra calculations follow the project Excel: non-key workers, meals, HSE officer ratio, water and person-day cost.
- The portal panel and the summary page use the same loader, so the numbers always agree.

<img src="assets/screens/64-pic-portal.jpg" width="100%" alt="A Project PIC's portal: Your projects with manning positions and open follow-ups, above the apps and Needs Attention.">

<sub>A Project PIC's portal: Your projects with manning positions and open follow-ups, above the apps and Needs Attention.</sub>

<p><img src="assets/screens/65-project-summary.jpg" width="49%" alt="Project Summary: a four step guide, eight follow-ups with their own buttons and the Set plan form open."> <img src="assets/screens/66-plan-changes-extra-counts.jpg" width="49%" alt="Manning chart of planned and actual personnel, changes since plan revision 1 and the extra calculations."></p>

<sub>Left: Project Summary: a four step guide, eight follow-ups with their own buttons and the Set plan form open. · Right: Manning chart of planned and actual personnel, changes since plan revision 1 and the extra calculations.</sub>

### 12. SKPK Points

SKPK Points (formerly SikiTrack) keeps the SKPK points that certified experts need to keep their SKK valid, in the web database and in a shared holding Excel. Every two weeks an operator starts a check on the government SIKI site, which runs on a paired office laptop because SIKI does not accept the server; the operator reviews the results, approves a write that the server puts into the Excel, and settles the remaining findings in a follow-up table. A daily check picks up anything typed straight into the Excel.

- A four step routine with a deadline: check, review, write, follow up.
- Follow-up decisions per finding type with suggested options; open items carry over to the next update.
- The final report is built from the real write records and the audit trail, not from the plan.
- Laptops pair with a one-time code that lasts ten minutes and hashed tokens, and are revoked with a reason, never deleted.
- The holding Excel link is stored encrypted and shown only by host name; a practice mode lets staff try the flow without touching SIKI, the Excel or the database.

<img src="assets/screens/67-skpk-overview.jpg" width="100%" alt="SKPK Points overview: the routine update at its follow-up step, headline counts, items needing attention and a 12 month expiry chart.">

<sub>SKPK Points overview: the routine update at its follow-up step, headline counts, items needing attention and a 12 month expiry chart.</sub>

<p><img src="assets/screens/68-skpk-data.jpg" width="49%" alt="SKPK data: each certificate with its holder, task, points against the requirement, validity and status."> <img src="assets/screens/69-skpk-follow-up.jpg" width="49%" alt="Follow-up step: findings comparing the Excel with SIKI, with suggested decisions and the result in the Excel."></p>

<sub>Left: SKPK data: each certificate with its holder, task, points against the requirement, validity and status. · Right: Follow-up step: findings comparing the Excel with SIKI, with suggested decisions and the result in the Excel.</sub>

<p><img src="assets/screens/70-skpk-update-report.jpg" width="49%" alt="Final update report: what changed in the holding Excel, with a timeline, write checks and old values struck through."> <img src="assets/screens/71-skpk-setup.jpg" width="49%" alt="Setup: the paired laptop with its readiness checks, the holding Excel, the writer server and the daily check schedule."></p>

<sub>Left: Final update report: what changed in the holding Excel, with a timeline, write checks and old values struck through. · Right: Setup: the paired laptop with its readiness checks, the holding Excel, the writer server and the daily check schedule.</sub>

### 13. Development Analytics (Beta)

Development Analytics (formerly PeopleMath) turns the division's development formula into a working tool. HC staff score 19 inputs on a 0 to 4 scale, once for the division and then only where a unit or a person differs; eight formulas give people productivity and development levels, a unit map, follow-up actions and a printable report. It runs as a Beta, writes only to its own tables and is not a basis for staffing decisions.

- Every number on the formula board explains itself: what it means, where it came from, how it was calculated and which input would raise it most.
- A person's own value beats the unit's, which beats the division's; a unit's value is the median of each input, then calculated through the same formula.
- Three inputs can be suggested from other modules on request; a suggestion never proposes 0 and never overwrites a staff entry.
- The workflow tracker is computed from the data, not ticked by hand.
- The unit map places units in four quadrants with a threshold that can be changed in settings.

<img src="assets/screens/72-analytics-home.jpg" width="100%" alt="Development Analytics home: the workflow tracker, a past due follow-up and the division's levels compared with the previous semester.">

<sub>Development Analytics home: the workflow tracker, a past due follow-up and the division's levels compared with the previous semester.</sub>

<p><img src="assets/screens/73-analytics-formula-board.jpg" width="49%" alt="Formula board: each input's meaning and source, the calculation step by step and the input that would raise the result most."> <img src="assets/screens/74-analytics-unit-map.jpg" width="49%" alt="Unit map: units in four quadrants with numbered dots and the most urgent unit opened with its next step."></p>

<sub>Left: Formula board: each input's meaning and source, the calculation step by step and the input that would raise the result most. · Right: Unit map: units in four quadrants with numbered dots and the most urgent unit opened with its next step.</sub>

<p><img src="assets/screens/75-analytics-follow-up.jpg" width="49%" alt="Follow-up actions on a board by status, each with an owner, a due date and the value before and after."> <img src="assets/screens/76-analytics-report.jpg" width="49%" alt="Printable Beta report for management with the levels, the quadrant of every unit and the follow-up actions."></p>

<sub>Left: Follow-up actions on a board by status, each with an owner, a due date and the value before and after. · Right: Printable Beta report for management with the levels, the quadrant of every unit and the follow-up actions.</sub>

### 14. Payroll Review

Payroll Review is a monthly salary check desk for HC operators. SAP stays the payroll engine and the module never writes to it. Each month the team loads the SAP pull through one import window; the module compares it with last month, the employee master data and the rule tables, and lists findings per person. The team decides each finding, fixes things in SAP, uploads again as a new round, records WBS and budget status for posting, then closes the period.

- 34 rules in one catalogue: employee data checks, salary checks and posting checks.
- The file is read in the browser; ID card, tax number and bank account leave it only as SHA-256 fingerprints, and the Excel file is not stored.
- An upload never overwrites the previous round: findings that disappear are marked resolved and decisions persist.
- Accept and Not an issue need a reason; Accept also creates an exception that turns the finding into information next month.
- A budget exceeded list pasted from SAP blocks closing the period until posting succeeds.
- Amounts and grades stay hidden until Show salary, and only for accounts with pay rights.

<img src="assets/screens/77-payroll-overview.jpg" width="100%" alt="Payroll Review overview for November 2026: the five monthly steps, headcount against October and the findings by severity.">

<sub>Payroll Review overview for November 2026: the five monthly steps, headcount against October and the findings by severity.</sub>

<p><img src="assets/screens/78-payroll-employee-check.jpg" width="49%" alt="Employee data check: the SAP pull against October and the master data, with a decision recorded per finding."> <img src="assets/screens/79-payroll-salary-check.jpg" width="49%" alt="Salary check findings per person, such as a deduction that differs from the cooperative's list and an allowance that does not match the rate table."></p>

<sub>Left: Employee data check: the SAP pull against October and the master data, with a decision recorded per finding. · Right: Salary check findings per person, such as a deduction that differs from the cooperative's list and an allowance that does not match the rate table.</sub>

<p><img src="assets/screens/80-payroll-posting.jpg" width="49%" alt="Posting step: each WBS and internal order with its SAP status and suggested fix, and a budget shortfall pasted from SAP."> <img src="assets/screens/81-payroll-cost-summary.jpg" width="49%" alt="Cost summary for finance: November against October per account group and per charged project."></p>

<sub>Left: Posting step: each WBS and internal order with its SAP status and suggested fix, and a budget shortfall pasted from SAP. · Right: Cost summary for finance: November against October per account group and per charged project.</sub>

<p><img src="assets/screens/82-payroll-rules.jpg" width="49%" alt="Flow and rules: the five monthly steps and the catalogue of checks with their source, severity and state."> <img src="assets/screens/83-payroll-close.jpg" width="49%" alt="Close period: what still blocks locking the month."></p>

<sub>Left: Flow and rules: the five monthly steps and the catalogue of checks with their source, severity and state. · Right: Close period: what still blocks locking the month.</sub>

### 15. Buff Productivity and Buffy, the HC assistant

Each account that the admin allows gets a private workspace with tasks, agenda, notes and a knowledge base, and its own assistant called Buffy. Buffy answers questions about HC data through tools that run inside the app with the same access checks as the pages, and it cannot change module data. Every morning it posts a briefing; every afternoon it asks how far the day got, and that answer opens the next morning's briefing.

- Home shows today's tasks, events and priorities and accepts plain requests such as logging a task.
- Tasks come from personal work and from the modules and move across planned, in progress, waiting and done.
- The morning briefing lists yesterday's progress, today's priorities, overdue work, events and the module follow-ups the person is PIC for.
- Managers get a team view with each staff member's follow-ups, assigned tasks and daily work log.
- Knowledge accepts text-based PDF, Word, Excel, PowerPoint, CSV and plain text, and answers cite the page.
- Buffy has 106 tools; the 29 that write only touch the person's own tasks, notes and reminders, team tasks and DevTask issues, never HC module data.

<img src="assets/screens/28-buff-home.jpg" width="100%" alt="Buff Productivity home: an overdue task summary, the Ask Buffy box, today's counts, the schedule and three priorities.">

<sub>Buff Productivity home: an overdue task summary, the Ask Buffy box, today's counts, the schedule and three priorities.</sub>

<p><img src="assets/screens/84-buffy-morning-briefing.jpg" width="49%" alt="Buffy's morning briefing: yesterday's progress, today's priorities, overdue work, events and certificate follow-ups."> <img src="assets/screens/85-buffy-checkin.jpg" width="49%" alt="Afternoon check-in: what is done and still open, and a question about the day's progress for tomorrow's briefing."></p>

<sub>Left: Buffy's morning briefing: yesterday's progress, today's priorities, overdue work, events and certificate follow-ups. · Right: Afternoon check-in: what is done and still open, and a question about the day's progress for tomorrow's briefing.</sub>

<p><img src="assets/screens/29-buffy-chat.jpg" width="49%" alt="Buffy chat answering about expiring certificates with a table read live from the module. Local run without an AI model: the reply text comes from the repo's mock gateway."> <img src="assets/screens/30-buff-tasks.jpg" width="49%" alt="Task board with cards tagged by source module, subtasks, stakeholders and due dates."></p>

<sub>Left: Buffy chat answering about expiring certificates with a table read live from the module. Local run without an AI model: the reply text comes from the repo's mock gateway. · Right: Task board with cards tagged by source module, subtasks, stakeholders and due dates.</sub>

<p><img src="assets/screens/86-buff-agenda.jpg" width="49%" alt="Agenda week view mixing meetings, tasks and read-only events from other modules."> <img src="assets/screens/87-buff-notes.jpg" width="49%" alt="Notes as colour-coded cards, including pinned minutes and a note written by Buffy."></p>

<sub>Left: Agenda week view mixing meetings, tasks and read-only events from other modules. · Right: Notes as colour-coded cards, including pinned minutes and a note written by Buffy.</sub>

<p><img src="assets/screens/88-buff-team.jpg" width="49%" alt="Team view for a manager: each staff member's follow-ups, assigned tasks and today's work log."> <img src="assets/screens/31-buffy-knowledge.jpg" width="49%" alt="Knowledge: procedure documents Buffy has learned and a keyword search with cited sections; the meaning search was not running locally."></p>

<sub>Left: Team view for a manager: each staff member's follow-ups, assigned tasks and today's work log. · Right: Knowledge: procedure documents Buffy has learned and a keyword search with cited sections; the meaning search was not running locally.</sub>

### 16. Problem and suggestion reports

Any account can report a problem or suggest an improvement from any page; the page and device are recorded on their own. Reports land in the DevTask inbox, where the developer accepts or rejects them and answers in a polite service desk conversation that is separate from the team's internal notes. Once the fix is live, the reporter reads what changed and rates the handling.

- Two kinds of report, problem and suggestion, with an optional screenshot.
- Three kinds of answer: a team note the reporter never sees, a reply to the reporter and a summary of the change.
- The reporter follows each report from Sent to Done in My reports and sees updates on the portal home.
- A rating from one to five stars, solved or not yet, is only possible once the change is live; the team sees reporter satisfaction in DevTask reports.

<img src="assets/screens/89-report-problem.jpg" width="100%" alt="Reporting a problem from the Certificate Register with a title, details and a screenshot.">

<sub>Reporting a problem from the Certificate Register with a title, details and a screenshot.</sub>

<p><img src="assets/screens/90-devtask-inbox.jpg" width="49%" alt="DevTask inbox with the new problem report and suggestion, waiting to be accepted or rejected."> <img src="assets/screens/91-reply-to-reporter.jpg" width="49%" alt="Inside the reported issue: team notes, the moves through staging and production, and the change summary for the reporter."></p>

<sub>Left: DevTask inbox with the new problem report and suggestion, waiting to be accepted or rejected. · Right: Inside the reported issue: team notes, the moves through staging and production, and the change summary for the reporter.</sub>

<p><img src="assets/screens/92-my-reports.jpg" width="49%" alt="My reports: progress steps, the handler, the page and the conversation with the development team."> <img src="assets/screens/93-report-rating.jpg" width="49%" alt="After the fix goes live, the reporter reads what changed and rates the handling."></p>

<sub>Left: My reports: progress steps, the handler, the page and the conversation with the development team. · Right: After the fix goes live, the reporter reads what changed and rates the handling.</sub>

### 17. DevTask: the developer space

DevTask is the issue board the development team uses to build HC Platform itself, inside a separate developer space. Issues have keys like HC-12 that tie them to branches, pull requests and releases, and the columns follow the release flow from To Do through staging and QA to production.

- Board, list, table, calendar, timeline, inbox and report views, with sprints, milestones, epics, relations and timers.
- Columns: To Do, On Progress, Deploy Staging, Lolos QA (QA passed), Deploy Production, Finish; only a person, or recorded QA proof, can move an issue into Lolos QA.
- Releases move issues to Deploy Staging and Deploy Production on their own; a GitHub webhook logs pull requests and CI results on the issue.
- Reports show cycle and lead time, cumulative flow, workload and reporter satisfaction.
- A developer dashboard shows release status, server health, migrations and scheduler queues, and a personal-token MCP endpoint lets a coding assistant read and update issues.

<img src="assets/screens/32-devtask-board.jpg" width="100%" alt="DevTask board for the HC Platform product with demo issues written for this local run.">

<sub>DevTask board for the HC Platform product with demo issues written for this local run.</sub>

<p><img src="assets/screens/33-devtask-issue.jpg" width="49%" alt="An epic opened from the board with its sub-issues, progress and the status, assignee, dates and estimate in the side panel."> <img src="assets/screens/94-devtask-timeline.jpg" width="49%" alt="Timeline view with issue bars against the current sprint, the next sprint and a milestone."></p>

<sub>Left: An epic opened from the board with its sub-issues, progress and the status, assignee, dates and estimate in the side panel. · Right: Timeline view with issue bars against the current sprint, the next sprint and a milestone.</sub>

<p><img src="assets/screens/95-devtask-reports.jpg" width="100%" alt="Reports: open and done counts, cycle and lead time, overdue and idle issues and cumulative flow."></p>

<sub>Reports: open and done counts, cycle and lead time, overdue and idle issues and cumulative flow.</sub>

## For developers

### Architecture

HC Platform is a modular monolith: one Next.js 15 application (App Router, React 19, TypeScript, Tailwind 4, shadcn/ui) serves every module, with server components for reads, server actions for writes and route handlers under /api for uploads, downloads, PDF and Excel exports, chat streaming and the MCP endpoint. Prisma 7 talks to PostgreSQL through the pg driver adapter. Authentication is NextAuth v5 with JWT sessions.

Each module has its own folder of pages, components and a lib folder that holds its business rules as pure, tested functions: Expert Certification, SKPK Points, Training & Development, Assignment Letters, Employee Master Data, Employee & Unit Profiles, Workforce Availability, Development Analytics, Payroll Review, Buff Productivity and DevTask. Modules ship behind environment switches that default to off, so a module can be deployed dark and opened after HC has tested it. Shared rules, such as certificate status, NIP normalisation, audit writing, module names in two languages and the per-module access map, live in one place and are imported everywhere.

All modules read one employee record. Employee Master Data is the single write path for people, positions, contracts, performance and assessments; the other modules read it and keep snapshots where a document must not change later, such as an issued assignment letter.

Two helper processes run next to the web app: a document search service for Buffy's knowledge base, and an AI gateway on loopback that hosts one agent per account. The agents never touch the database directly; they call an MCP server that lives inside the same Next.js app and reuses each page's own data functions and access checks.

The schema has 153 Prisma models and 73 enums, built up through 134 migrations. Rows that belong to a division carry a divisiId, which prepares the move from one division to many: the application filters by division, and PostgreSQL row level security can enforce the same rule underneath.

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/architecture-dark.svg"><img src="assets/architecture-light.svg" width="100%" alt="How HC Platform is built."></picture>

### Data model

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/data-model-dark.svg"><img src="assets/data-model-light.svg" width="100%" alt="Data model: User and Keanggotaan, Employee, EmployeeCertification, AuditLog, AssignmentLetter and StTender, TrainingProgram and Event, EmployeePosition, EpccPerubahan, AvailEntri and ManningProyek, SkpkCertificate and SikiCycle, PayrollPeriode and PayrollTemuan, PmPeriode, PmNilai, PmAksi, AgentTugas and AgentBriefing, DevIsu and DevKomentar."></picture>

### Key flows

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-1-dark.svg"><img src="assets/flow-1-light.svg" width="100%" alt="Importing the certificate workbook: The operator picks the Excel file; SheetJS parses it in the browser and rejects the wrong kind of file. Then Only the parsed rows go to a server action, which checks rights and recomputes the difference itself. Then Rows are matched on NIP, certificate name and registration number, with no fuzzy matching. Then New and changed rows are upserted; rows missing from the file are reported, never deleted. Then One BULK_IMPORT audit entry is written and statuses are recomputed from the expiry dates."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-2-dark.svg"><img src="assets/flow-2-light.svg" width="100%" alt="From tender memo to signed letter: The memo arrives as Word, Excel, a text PDF or pasted text and is read in the browser. Then Each row is matched against the HCMS pull and labelled: match, name adjusted, wrong NIP, not found. Then Only doubtful rows need a decision; the system never picks a person on its own. Then Roles and order come from the level rules, and docxtemplater fills the official Word template. Then The signed PDF is read back and matched to the waiting letter by number, date and NIPs."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-3-dark.svg"><img src="assets/flow-3-light.svg" width="100%" alt="A monthly payroll check: The operator loads the SAP pull; personal numbers leave the browser only as fingerprints. Then The server runs the data, salary and posting rules against last month and the master data. Then Each finding gets a decision; an accepted one becomes an exception for the next month. Then A corrected pull is a new round: vanished findings are marked resolved and decisions stay. Then WBS and budget status are recorded, and the period closes only when nothing blocks it."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-4-dark.svg"><img src="assets/flow-4-light.svg" width="100%" alt="An SKPK points update: Every two weeks the operator starts the check; the paired laptop runs it against SIKI. Then Results come back in sections and the operator approves the write within 24 hours. Then The server backs up the holding Excel, writes the rows and reads every cell back. Then Remaining findings go to a follow-up table, and open items carry over to the next update. Then A daily check compares the Excel with the database to catch edits typed straight into it."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-5-dark.svg"><img src="assets/flow-5-light.svg" width="100%" alt="A Buffy question: The chat page posts the message and receives the answer as a server-sent event stream. Then The account's own agent picks MCP tools; each exists only if the account may open its page. Then Tools run inside the app with a per-agent token and call the same data functions as the pages. Then For policy questions, search returns passages with page numbers and citations are checked. Then Tool calls are logged per account, and an answer that cannot be verified carries a warning."></picture>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/flow-6-dark.svg"><img src="assets/flow-6-light.svg" width="100%" alt="Shipping a change: Work starts from a DevTask issue such as HC-12, on a branch and a pull request with that key. Then CI runs typecheck, lint, tests, a migration replay, a migration guard and the leak checks. Then After the merge, staging deploys and is smoke tested; production follows on its own. Then Production is snapshotted and backed up first, then a smoke test of 22 routes runs. Then A broken release returns to the previous one in about a minute; a good one closes the issue."></picture>

### Security

- Edge middleware protects every route by an exclusion list, so a new page is protected by default; it decides from the JWT only and imports no database code.
- Every page calls requireHalaman, which checks the session, the session version, the OTP and PIN gate, the role and the per-module access map read from the database on each request.
- Every mutating server action checks the operator's right for its module, and data changes go through one write path per module so the audit entry cannot be skipped.
- Project PIC accounts get only the columns ticked by the admin; unticked columns are never sent to the browser, and every query is limited to the PIC's projects.
- Pay values are filtered on the server for accounts without pay rights, and pay rights need a proposal by an admin and approval by the main administrator.
- Payroll and HCMS files are read in the browser: the HCMS pull sends only whitelisted columns, the payroll pull sends ID card, tax and bank numbers only as SHA-256 fingerprints, and the raw files are not stored.
- Row level security policies filter division rows through a rls_divisi() function that reads a per-connection setting; each division gets its own connection pool, and the policies stay switched off until the staged rollout runbook is complete.
- Sign-in uses Google or email and password with bcrypt and a dummy hash against timing attacks; new devices are confirmed by an email code, and a six digit PIN locks the screen when idle.
- Emergency developer access is time boxed to at most 120 minutes, read-only, limited to one module of one division, and needs a second approver for pay or personal data.
- Buffy reads data only through MCP tools on loopback with a per-agent token, rechecks eligibility on every request, and none of its write tools can change HC module data.

### Quality

- 347 test files under tests/ hold 6,786 test cases that run with node:test through tsx (counted in a local run of the 27 Nov 2026 code).
- CI on every pull request runs typecheck, lint, the full test suite, a migration replay and a risky migration guard on self-hosted runners.
- The migration job applies all 134 migrations to an empty PostgreSQL and fails if the result differs from schema.prisma.
- A cross-division leak job seeds two divisions and runs 19 required isolation checks across modules, Buffy, the developer room and emergency access, plus a negative test with deliberate leaks that the scanner must catch.
- A smoke test of 22 routes runs after every staging and production deploy and decides whether a release stays or is rolled back.
- A guard test fails when Indonesian text appears on an English screen, and another when a long dash appears in displayed text.
- Document search was measured without the language model: on a 60 question set the right page was found 60 of 60 times and ranked first 46 times; on the 70 question HC procedure set it found the right page 65 times.
- The first restore drill matched 145 tables and 106 files in 206 seconds.

### Deployment and operations

Production runs on one company VPS: Cloudflare in front, Nginx as reverse proxy, and PM2 running the Next.js server and the document search service; the AI gateway runs as a separate service on loopback. There is no Docker in production.

A staging site with its own database holding a masked copy deploys automatically after a green CI on main.

Since 24 Nov 2026 a merged change goes live on its own in about 30 to 40 minutes, behind switches, a risky migration hold, a release snapshot, a backup before migrating and smoke tests on staging and production. The manual release button stays for a human QA gate or an emergency.

Daily database and file backups stay on the server; encrypted copies made with age go to a separate server, every six hours for the database and daily for uploaded files.

The recovery point is 6 hours for the database and 24 hours for uploaded files; restoring the data into a new database takes about 4 minutes.

### Decisions

| Decision | Why |
| --- | --- |
| SheetJS instead of ExcelJS | ExcelJS lost the cached values of shared formulas in the source workbook, returning empty status cells and missing expiry dates. |
| Status computed, never stored as truth | A status computed from the expiry date on every read cannot go stale, which was the core failure of the old dashboard. |
| Never merge people by name | A wrong merge of two experts corrupts a tender dossier, which is worse than a duplicate that HC can see and fix. |
| Imports upsert and never delete | A row missing from a file may be an editing slip; the platform reports it instead of silently removing a record. |
| Compare, never write to the source system | Payroll Review checks the SAP pull and SKPK Points only writes the agreed Excel; the engines that pay and certify people stay untouched. |
| Buffy behind the same access checks as the pages | The assistant can only see what the account can already open in the app, and it cannot change HC data through chat. |
| Automatic release with an automatic way back | Waiting for a person cost one to two hours per change; smoke tests and a release snapshot let a merge go live alone and step back in about a minute when it breaks. |
| Row level security as a second layer | Application filters can be forgotten in new code; policies in PostgreSQL keep divisions apart even when a query misses the filter. |

### Built with

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg"><img src="assets/stack-light.svg" width="100%" alt="HC Platform stack."></picture>

### Engineering highlights

- Access is checked three times: edge middleware, a guard on every page, and a guard inside every server action.
- Buffy reads HC data only through MCP tools that reuse each page's access checks, cannot change module data, and each account gets its own agent.
- Document search combines keyword and embedding search with reranking. On a test of 70 questions plus 10 negative ones it found the right page and phrase 99 to 100 percent of the time.
- Row level security that isolates divisions in the database itself is built and tested, ready to switch on when more divisions join.
- A merged change goes live on its own after smoke tests on staging and production, and returns to the previous release automatically if it breaks.

## Related

- [Q-NEXUS for Wijaya Karya](https://github.com/nugrahalabib/wika-q-nexus-showcase)
- [DashPro for Wijaya Karya](https://github.com/nugrahalabib/wika-pms-showcase)
- [Spead AI Pro for Wijaya Karya](https://github.com/nugrahalabib/spead-pro-wika-showcase)
- [All my work on GitHub](https://github.com/nugrahalabib)

---

<sub>Built by [Nugraha Labib Mujaddid](https://github.com/nugrahalabib). This page describes a private codebase; questions about the product or a demo are welcome at [nugrahalabib@gmail.com](mailto:nugrahalabib@gmail.com).</sub>
