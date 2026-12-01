# CertCPE - CPE & Certification Tracker

A self-contained, single-file HTML app for tracking Continuing Professional Education (CPE) activities and cybersecurity certification renewals. No installation, no server, no account required. Open it in a browser and start tracking.

## Features

- **CPE activity log** with evidence files (PDF, image, etc.) stored in the browser
- **Certification registry** with renewal cycle, annual minimum, and fee tracking
- **Activity → certification mapping** with submission and evidence status
- **Dashboard** with per-certification progress, pace against the cycle, annual-minimum checks, and deadline alerts
- **Backup and restore** (JSON) and **CSV export** built into the app
- Data stays in browser `localStorage`. Nothing is sent anywhere and the page makes no network requests.

## Getting Started

1. Download `certcpe.html`
2. Open it in a current version of Chrome, Edge, Firefox, or Safari
3. On first run, four **sample** certifications are added (CISSP, CISM, CISA, CRISC) with placeholder dates. Edit each one to match your real cycle, or delete the ones you don't hold. The *sample* tag disappears once you save a certification.
4. Add CPE activities as you complete them. Tick **Apply to certifications** to map them in the same step.
5. Download a backup from **Backup & Data** now and then.

No internet connection is needed.

## The Five Sections

### Dashboard

One card per certification:

- **Earned** and **Submitted** progress bars toward the cycle total
- **Remaining** hours in the cycle
- **Pace**: how far ahead of or behind you are compared with earning the cycle total evenly from the cycle start to the cycle end. For example, 120 hours over a 3-year cycle sets a target of about 40 hours after one year. Hover the pace figure to see today's target.
- **Hours per month** still needed to finish on time
- **Annual minimum** for each year of the cycle so far (✓ met, ✗ missed, … in progress). Years are either calendar years or cycle years counted from the cycle start date, depending on the certification's settings.
- Notes for hours mapped from activities **outside the cycle dates** (these are not counted), mappings with **missing evidence**, and the fee due date

Only activities dated inside a certification's cycle count toward that cycle.

Alerts at the top of the dashboard:

| Alert | When |
|---|---|
| Fee due soon | Fee due date is within 60 days |
| Fee overdue | Fee due date has passed. Update it to the next due date once paid. |
| Cycle ending | Cycle ends within 90 days (shown in red if hours are still needed) |
| Cycle ended | Cycle end date has passed |
| Annual minimum missed | A past year's **required** minimum was not met |
| Annual minimum due | Current year's **required** minimum is not yet met and the year ends within 60 days |
| Invalid dates | A certification has missing or invalid cycle dates (for example after a restore) |
| Sample data | Sample certifications still have placeholder dates |
| Backup reminder | No backup in the last 30 days and data has changed since the last one |

A minimum marked **Recommended only** (as ISC2's are) is shown on the card but never raises an alert.

### CPE Activities

| Field | Description |
|---|---|
| Date * | When the activity occurred |
| Hours * | CPE hours earned (more than 0, up to 1000) |
| Title * | Name of the course, webinar, conference, etc. |
| Provider | Issuing organization (SANS, ISACA, Coursera, etc.) |
| Category * | Training / Course, Webinar / Seminar, Conference, Self-Study, Research / Writing, Volunteer / Teaching, Exam / Certification, Work Experience, Other |
| Description | Brief summary of content |
| URL / Reference | Link to the activity or certificate (must start with `http://` or `https://`) |
| Notes | Any additional context |
| Evidence File | Attach one file per activity (see [Evidence Files](#evidence-files)) |
| Apply to certifications | New activities only: creates a mapping to each ticked certification using the full activity hours |

\* required

The table can be searched (title, provider, category, description, notes, URL, and evidence file name), filtered by category and year, and sorted by date, title, provider, category, or hours. It shows which certifications each activity is mapped to and the total hours of the rows shown.

### Certifications

| Field | Description |
|---|---|
| Certification Name * | e.g. CISSP |
| Issuing Body * | e.g. ISC2, ISACA, CompTIA, EC-Council |
| Renewal Cycle Start / End * | Your cycle dates. The end must be after the start. |
| Cycle Total (hrs) * | Hours required over the full cycle. Use **0** for a certification with no CPE requirement; only its expiry is tracked. |
| Annual Minimum (hrs) | Minimum hours per year (cannot exceed the cycle total) |
| Annual minimum is | **Required** or **Recommended only** |
| Annual period | **Cycle year** (counted from the cycle start date) or **Calendar year** (Jan–Dec) |
| Fee Due Date | When your next maintenance fee is due |
| Member/Cert ID | Your certification or member ID, for reference |

**Quick-select** fills in the name, issuing body, and CPE rules for common certifications, and sets the cycle end from the cycle length (keeping a start date you've already entered, or using today). Always check the dates against your issuer's portal. Choices under **Expiry tracking only** fill in just the name and issuer, because those vendors renew by exam or by their own schemes rather than CPE hours.

The status column shows **Active**, **Not started**, **Expires in N d** (within 90 days), **Expired**, or **Check dates**.

### Mapping

Links activities to certifications. One activity can count toward several certifications, but only once per certification.

| Field | Description |
|---|---|
| Activity * | The CPE activity being applied |
| Certification * | The certification it applies toward. A warning appears if the activity date is outside the cycle. |
| Eligible Hours * | Hours that count for this certification. Can be less than the activity's hours, never more. |
| Submitted | Whether the hours have been submitted to the certifying body. Choosing **Yes** fills in today's date if none is set. |
| Submission Date | Date submitted |
| Evidence Status | Not Required / Pending / Attached / Submitted / Missing. New mappings default to *Attached* if the activity has a file, otherwise *Pending*. |

Filter by certification, submission status, and evidence status. Rows are listed newest first and are flagged if they claim more hours than the activity has (for example after you reduce the activity's hours) or fall outside the cycle.

### Backup & Data

- **Download backup (.json)**: everything, including evidence files, in one file named `certcpe-backup-YYYY-MM-DD.json`
- **Restore from backup**: loads a backup file after showing what it contains and asking you to confirm. Restoring **replaces** all current data. It also accepts the raw data copied with the old console method.
- **Activities (.csv)** and **Mappings (.csv)**: spreadsheet exports for audits or submissions. Evidence files are not included. Text that starts with `=`, `+`, `-`, or `@` is prefixed with `'` so spreadsheet apps don't run it as a formula.
- **Storage**: how much of the browser's storage the tracker is using, and how much of that is evidence files
- **Erase all data**: deletes everything after two confirmations. Sample certifications are not added back.

## Evidence Files

Evidence files (certificates of completion, screenshots, receipts) are attached to an activity and stored inside the browser as base64 text.

- Accepted types: PDF, PNG, JPG/JPEG, GIF, DOC, DOCX, TXT, ZIP
- PDF and image files can be previewed in the app. Any file can be downloaded with its original name.
- **Size limits:** up to **3 MB per file**. Browsers allow about **5 MB of localStorage per site** (measured at 5 MiB in Chrome; Firefox and Safari are similar), and base64 makes files about a third larger, so two or three PDFs can fill it. If a save would exceed the limit, the app says so and nothing is lost: the activity form stays open so you can remove the file and save again.
- For large files, store them in a cloud drive (Google Drive, OneDrive, SharePoint, etc.) and paste the link in the URL field.

## Data Storage

All data is stored in your browser's `localStorage` under the key `cpe_tracker_v2`. This means:

- Data is private and stays on your device
- Data persists between browser sessions
- Clearing browser site data erases your records, so **download a backup regularly**. The dashboard reminds you after 30 days.
- Data is tied to the browser profile you use and does not sync across devices or browsers. Some browsers also tie data for local files to the file's location, so download a backup before moving or renaming `certcpe.html`.

### Upgrading from an earlier version

Replace the old `certcpe.html` with the new one, in the same location, and open it in the same browser. Existing data loads as it is; new settings are filled in automatically:

- *Annual period* defaults to **calendar year** for ISACA and IIA certifications and **cycle year** for everything else
- *Annual minimum is* defaults to **Recommended only** for ISC2 and **Required** for everything else
- Mappings that point at a deleted activity or certification are dropped

Nothing is written until you make a change. If the saved data can't be read, the app shows a warning, never overwrites it, and offers to download the raw data before you start fresh.

### Backing up from the console (older versions)

Versions before the **Backup & Data** tab had no backup button. To get your data out of one, open the developer console (`F12` → Console) and run:

```js
copy(localStorage.getItem('cpe_tracker_v2'))
```

Paste the result into a `.json` file. The current version can restore that file with **Restore from backup**.

## Pre-loaded Certifications Reference

These four are added as samples on first run.

| Cert | Body | Cycle | Cycle total | Annual minimum | Annual period | Annual fee (USD) |
|---|---|---|---|---|---|---|
| CISSP | ISC2 | 3 years | 120 CPE | 40, **suggested** (not required) | Cycle year | $135 AMF, due on the certification anniversary |
| CISM | ISACA | 3 years | 120 CPE | 20, required | Calendar year | $45 members / $85 non-members, due by 1 January |
| CISA | ISACA | 3 years | 120 CPE | 20, required | Calendar year | $45 members / $85 non-members, due by 1 January |
| CRISC | ISACA | 3 years | 120 CPE | 20, required | Calendar year | $45 members / $85 non-members, due by 1 January |

Notes:

- **ISC2:** the policy table lists annual figures as "Suggested Annually"; only the 3-year total is required. ISC2 allows a 90-day grace period after the cycle ends to earn and submit CPEs, and the AMF is due on the cycle start date and each anniversary.
- **ISACA:** "A minimum of 20 CPE hours must be reported annually" and 120 over three years. ISACA audits ask for documentation from "a specific calendar year", which is why these certifications use calendar years. A reduced fee applies from your third ISACA certification.
- Replace the sample dates with your own before relying on the dashboard.

### ISACA AI credentials

| Cert | Full name | Prerequisite | CPE | Annual fee (USD), due by 1 January |
|---|---|---|---|---|
| AAISM | Advanced in AI Security Management | Active CISM or CISSP, which must stay active | 10 per year, 30 over 3 years | $20 members / $35 non-members |
| AAIR | Advanced in AI Risk | One of the ISACA-listed designations (e.g. CISA, CISM, CRISC, CGEIT, CDPSE, CISSP, CIA) | 10 per year, 30 over 3 years | $45 members / $85 non-members |
| AAIA | Advanced in AI Audit | An eligible prerequisite certification, which must stay active | 10 per year, 30 over 3 years; the annual hours must be in AI | $20 members / $35 non-members |

ISACA says AAISM holders report CPE "starting the calendar year after they receive the certification", so these use calendar years like ISACA's other certifications. ISACA's pages don't say whether CPE for the prerequisite certification also counts toward the AI credential. If it does for you, map the same activity to both. ISACA also lists AAIG (Advanced in AI Governance) as a beta, so it is not in quick-select.

### Quick-select values

Checked against each issuer's own website on 1 December 2026. Requirements change, so confirm with your issuer.

| Issuer | Certifications | Cycle | Hours | Annual minimum |
|---|---|---|---|---|
| ISC2 | CISSP / CCSP, CSSLP / SSCP, CGRC / CC | 3 years | 120 / 90 / 60 / 45 | 40 / 30 / 20 / 15, suggested |
| ISC2 | ISSAP, ISSEP, ISSMP (held with CISSP) | 3 years | 20 of the CISSP's credits must relate to the concentration | none |
| ISACA | CISM, CISA, CRISC, CDPSE, CGEIT | 3 years | 120 | 20 per calendar year, required |
| ISACA | AAISM, AAIR, AAIA (AI credentials) | 3 years | 30 | 10 per calendar year, required |
| CompTIA | Security+ / CySA+, PenTest+ / SecurityX (formerly CASP+) / Cloud+ / Network+ | 3 years | 50 / 60 / 75 / 50 / 30 | none |
| EC-Council | CEH, CEH Master, CPENT, CHFI, CCISO | 3 years | 120 | none stated |
| GIAC | GSEC, GPEN, GCIH, GCIA, GCFE, GCFA, GWAPT, GXPN, GREM, GSTRT | 4 years | 36 | none |
| IAPP | CIPP/US, CIPP/E, CIPM, CIPT | 2 years | 20 per certification | none |
| IIA | CIA / CRMA, CGAP | 1 calendar year | 40 / 20 | same as the yearly total |
| ABA | CRCM | 3 years | 60 | none |
| Expiry tracking only | OffSec, AWS, Microsoft, Google Cloud, INE, Security Blue Team | set your own dates | 0 | none |

Changes from earlier versions of these presets: CGRC is 60 hours / 20 suggested (was 90 / 30); GIAC cycles are 4 years (were 3); CRCM is 60 hours (was 90); CIA, CRMA and CGAP are yearly requirements (were 80 hours over 3 years); ISC2 concentrations are 20 hours within the CISSP cycle (were 120 / 40); CASP+ is now listed as SecurityX; ISC2 CC and ISACA's AI credentials (AAISM, AAIR, AAIA) were added; ECSA (retired) and FIP were removed.

Sources: [ISC2 member policies](https://www.isc2.org/policies-procedures/member-policies), [ISC2 FAQ](https://www.isc2.org/frequently-asked-questions), ISACA "Maintain" pages for [AAISM](https://www.isaca.org/credentialing/aaism/maintain-aaism-certification), [AAIR](https://www.isaca.org/credentialing/aair/maintain-aair-certification), [AAIA](https://www.isaca.org/credentialing/aaia/maintain-aaia-certification), [CISA](https://www.isaca.org/credentialing/cisa/maintain-cisa-certification), [CISM](https://www.isaca.org/credentialing/cism/maintain-cism-certification), [CRISC](https://www.isaca.org/credentialing/crisc/maintain-crisc-certification), [CDPSE](https://www.isaca.org/credentialing/cdpse/maintain-cdpse-certification) and [CGEIT](https://www.isaca.org/credentialing/cgeit/maintain-cgeit-certification), [CompTIA CEUs](https://www.comptia.org/en-us/resources/ce/learn/earn-continuing-education-units-ceus/), EC-Council [CHFI](https://cert.eccouncil.org/images/doc/CHFI-Handbook-v6.3.pdf) and [CCISO](https://cert.eccouncil.org/images/doc/CCISO-Handbook-v6.2.pdf) handbooks, [GIAC renewal](https://www.giac.org/renewal), [IAPP CPE](https://prod.iapp.org/certify/cpe/), [IIA CPE requirements](https://www.theiia.org/en/certifications/already-certified/cpe-requirements/), [ABA CRCM](https://www.aba.com/training-events/certifications/certified-regulatory-compliance-manager/maintain-crcm).

## Security and Privacy

- All text you enter, and everything in a restored backup, is escaped before display, so it can't inject scripts into the page
- Links open only if they use `http://` or `https://`, in a new tab with no referrer
- Evidence previews are limited to PDF and PNG/JPEG/GIF/WebP images; other files can only be downloaded
- The app makes no network requests and loads no external scripts, fonts, or styles

## Browser Compatibility

Works in current Chrome, Edge, Firefox, and Safari. It needs a browser from 2021 or later: Chrome/Edge 87, Firefox 66, or Safari 14.1 (the oldest versions with the CSS and date-picker support the page relies on). The earlier claim of "after 2018" was too low. JavaScript must be enabled, and the browser must allow site data (localStorage) for the page; if it is blocked, the app shows a warning because nothing can be saved.

The app is tested automatically in Chromium with Playwright (78 checks covering data migration, pace and annual-minimum math, time zones, validation, script-injection attempts, storage limits, and backup/restore).
