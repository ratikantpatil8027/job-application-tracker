---
name: job-application-tracker
description: >-
  Scans the user's Gmail for job-application emails (confirmations, recruiter outreach, interview scheduling, assessments, offers, rejections, follow-ups) and maintains a Google Sheet in a "Job Application Tracker" Drive folder: a per-company Timeline, an Experiences log (interview rounds, questions asked, candidate's notes on how it went, feedback received), and a Details tab (JD summaries, role logistics). Use any time the user asks Claude to check, scan, or go through email/inbox/Gmail for job applications, job hunting, interviews, recruiters, or hiring status, even without saying "track" or "spreadsheet". Also use whenever the user wants to log or record an interview experience, how it went, company feedback, or role/JD notes, even outside an email-checking request, e.g. "log my interview with Acme". Trigger for "status of my applications", "did I hear back", "organize my job search emails", "update my tracker", or "record how my interview went".
---

# Job Application Tracker

Turns the signal buried in someone's inbox during a job search into a structured Google Sheet, and gives the candidate a place to log their own side of the story — how interviews actually went, what was asked, and any feedback received — alongside the email-derived facts.

## Where the sheet lives

Everything lives in one Drive folder named **"Job Application Tracker"**, and one spreadsheet inside it named **"Job Application Tracker"**.

On any run:
1. Search Drive for the folder: `Google Drive:search_files` with `query: "title = 'Job Application Tracker' and mimeType = 'application/vnd.google-apps.folder'"`.
2. If it doesn't exist, create it: `Google Drive:create_file` with `title: "Job Application Tracker"`, `contentMimeType: "application/vnd.google-apps.folder"`, `disableConversionToGoogleType: true` (no content needed for a folder).
3. Within that folder, search for the existing tracker spreadsheet: `query: "title = 'Job Application Tracker' and parentId = '<folder_id>'"`.
4. If found, this is an **update** — download and parse its current contents first (see "Updating an existing sheet" below) so nothing is lost.
5. If not found, this is a **first run** — build the sheet fresh.

### A known limitation: no in-place update tool

The available Drive tools can create, copy, download, and read files, but cannot overwrite or delete one. So "updating" the sheet means: download the current file's data, merge in whatever is new (fresh emails and/or a newly logged experience), rebuild the full workbook locally, and upload it as a new file into the same folder with the same title. This means the older version isn't automatically removed — after uploading, tell the user the old version's name/created-date so they can delete it manually if they want a clean folder. Don't pretend this limitation doesn't exist; mention it briefly the first time you hit it in a conversation.

## Workflow A: scanning email and refreshing the tracker

### 1. Confirm scope (skip if already obvious from the user's request)

Default assumptions unless the user says otherwise:
- **Time range**: last 90 days (or, on a refresh of an existing sheet, since the last logged email date — whichever is more recent)
- **Mailbox**: primary Gmail account, inbox + archive (not spam/trash)
- **Grouping**: by company name

### 2. Search Gmail

Job-application emails rarely share one keyword, so run several targeted searches with `Gmail:search_threads` rather than one broad query, then de-duplicate by thread ID. Use `newer_than:90d` (or the relevant range) on each.

Example query set (adapt wording, keep the operators):
```
(application OR applying OR "thank you for applying" OR "your application") newer_than:90d
(interview OR "phone screen" OR "technical interview" OR recruiter OR "hiring team") newer_than:90d
(assessment OR "take-home" OR "coding challenge" OR "next steps") newer_than:90d
(offer OR "we are pleased" OR "unfortunately" OR "moving forward with other candidates" OR rejection) newer_than:90d
```
Exclude obvious noise as you go: job-alert digests from LinkedIn/Indeed/Glassdoor, newsletters, and anything clearly promotional, unless the user wants those included too.

Use `pageSize: 50` and paginate with `pageToken` if a query is maxed out.

### 3. Read and classify each candidate thread

For threads that look relevant from the subject/snippet, call `Gmail:get_thread` (FULL_CONTENT) to read the actual message body — snippets are too short to classify reliably, especially for rejections vs. interview invites, which often use similar polite openers.

For each individual email, extract:
- **Date**, **sender name + domain**, **company** (best-guess canonical name; for ATS senders like Greenhouse/Lever/Workday/iCIMS/Ashby, pull the real employer name from the subject/body, not the sending domain), **role/title** if mentioned
- **Category** — pick exactly one: `Application Sent`, `Ack/Confirmation`, `Screening Call`, `Interview Scheduled`, `Assessment/Take-home`, `Offer`, `Rejection`, `Follow-up/Other`
- **One-line summary** of what the email actually says (plain language, not a quote)
- **Job description content**, if the email includes or links to a JD, or describes the role's responsibilities/requirements/comp/location — pull this out separately for the Details tab
- **Interview logistics**, if mentioned (format, round number, interviewer name(s), scheduled date/time) — for the Details/Experiences tabs

Skip threads that turn out to be irrelevant on closer read.

### 4. Group into per-company timelines

Group every classified email by **Company** (or Company + Role if multiple roles at the same company are in play). Within each group:
- Sort chronologically
- Current stage = category of the most recent email
- First contact date, last activity date
- Flag `Needs Follow-up` if 14+ days quiet and not yet at `Offer`/`Rejection`

### 5. Check for interviews that may need a candidate write-up

For any company/round where the email data shows `Interview Scheduled` with a date that has already passed, check the Experiences tab (existing or being built) for a matching entry. If none exists, don't silently skip it — after presenting the sheet, ask the user in chat whether they want to log how it went (see Workflow B). Don't ask about interviews still in the future.

## Workflow B: logging an interview experience or company feedback

Triggered either by the user volunteering it ("log my interview with Acme, technical round, felt good, they asked about system design...") or by Claude proactively asking per step 5 above.

1. Locate the existing tracker sheet (search the folder; if none exists yet, run Workflow A first to establish the Timeline/Details context, since an experience entry needs a company/role to attach to).
2. Pull out of the user's message: company, role (if ambiguous, ask), round/stage (e.g. phone screen, onsite, system design round, behavioral), date, format if mentioned, interviewer name(s) if mentioned, topics/questions covered, the candidate's own account of how it went, and any feedback the company gave back (verbal or written).
3. Write this in the candidate's own words where they gave specifics — don't embellish or infer a sentiment they didn't express. If they only say "it went fine," log it as exactly that rather than expanding it into a paragraph.
4. Append a row to the Experiences tab (see schema below) and rebuild/re-upload the workbook per the update process.
5. Briefly confirm what was logged back to the user in chat.

## Sheet structure

Four tabs, in this order. **Timeline is the primary/landing tab** — put it first so it's what opens by default.

**Tab 1 — "Timeline"** (one row per company/role; the main view):
| Company | Role | Current Stage | First Contact | Last Activity | Days Since Last Activity | Status Flag | Stage History | Experience Logged? |

`Stage History` is a compact string like `Application Sent (Apr 2) → Ack (Apr 2) → Screening Call (Apr 10) → Interview Scheduled (Apr 18)`. `Experience Logged?` is Yes/No — a quick visual pointer to whether the Experiences tab has candidate notes for this company yet.

**Tab 2 — "Experiences"** (one row per interview round the candidate has been through):
| Company | Role | Round/Stage | Date | Format | Interviewer(s) | Topics/Questions Covered | Candidate's Notes | Feedback Received | Logged Via |

`Logged Via` = `Candidate-reported` or `Email-derived` (e.g. a company sent written feedback) so it's clear which rows are the user's own account vs. pulled from a message.

**Tab 3 — "Details"** (one row per company/role, job-description and logistics info):
| Company | Role | JD Summary | Location | Comp Range (if mentioned) | Recruiter/Point of Contact | Application Source/Link | Interview Process Overview | Notes |

`JD Summary` and `Interview Process Overview` are short paraphrased summaries, not pasted verbatim text.

**Tab 4 — "Raw Log"** (one row per email, chronological — kept as the underlying audit trail):
| Date | Company | Role | Sender | Category | Subject | Summary |

Formatting: freeze the header row on every tab, bold headers, reasonable column widths, and light conditional shading on `Current Stage` in Timeline (greenish for Offer, reddish for Rejection, neutral for in-progress).

## Building and uploading the workbook

```python
import openpyxl
from openpyxl.styles import Font, PatternFill

wb = openpyxl.Workbook()

timeline = wb.active
timeline.title = "Timeline"
timeline.append(["Company", "Role", "Current Stage", "First Contact", "Last Activity",
                  "Days Since Last Activity", "Status Flag", "Stage History", "Experience Logged?"])
for cell in timeline[1]:
    cell.font = Font(bold=True)
timeline.freeze_panes = "A2"
# ... append rows, with PatternFill on Current Stage ...

experiences = wb.create_sheet("Experiences")
experiences.append(["Company", "Role", "Round/Stage", "Date", "Format", "Interviewer(s)",
                     "Topics/Questions Covered", "Candidate's Notes", "Feedback Received", "Logged Via"])
for cell in experiences[1]:
    cell.font = Font(bold=True)
experiences.freeze_panes = "A2"

details = wb.create_sheet("Details")
details.append(["Company", "Role", "JD Summary", "Location", "Comp Range", "Recruiter/Point of Contact",
                 "Application Source/Link", "Interview Process Overview", "Notes"])
for cell in details[1]:
    cell.font = Font(bold=True)
details.freeze_panes = "A2"

raw = wb.create_sheet("Raw Log")
raw.append(["Date", "Company", "Role", "Sender", "Category", "Subject", "Summary"])
for cell in raw[1]:
    cell.font = Font(bold=True)
raw.freeze_panes = "A2"

wb.save("/home/claude/job_application_tracker.xlsx")
```

Upload with `Google Drive:create_file`:
```
title: "Job Application Tracker"
parentId: "<the Job Application Tracker folder's id>"
contentMimeType: "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"
base64Content: <base64 of the xlsx file>
```
(Leave `disableConversionToGoogleType` unset/false so Drive converts it to a native Sheet.)

## Updating an existing sheet

When a tracker file already exists in the folder:
1. `Google Drive:download_file_content` with `exportMimeType` set to the xlsx MIME type, to get an editable copy rather than a read-only text dump.
2. Load it locally with `openpyxl`/`pandas`, preserving every existing row across all four tabs — especially Experiences and Details rows, since those often contain manually-entered candidate content that doesn't exist anywhere else.
3. Merge in new data: append newly-found emails to Raw Log, recompute Timeline from the full email history, add any new Experiences/Details rows. Match on Company (+ Role) to avoid duplicating rows that already exist.
4. Rebuild and re-upload per the steps above, into the same folder, with the same title.
5. Mention the old version's filename/created-date so the user can delete it if they want only one copy in the folder.

## Report back

After any run, summarize in chat (not just the sheet): how many companies are tracked, how many are awaiting a response, which need a follow-up nudge, and — if applicable — which past interviews don't have a logged experience yet (offer to log them). Share the Drive link. Keep this short — the sheet is the deliverable.

## Notes & edge cases

- **Multiple roles at the same company**: keep them as separate rows (Company + Role as the key) rather than merging.
- **Recruiter cold outreach** (not a response to an application the user sent): still in-scope, classify as `Follow-up/Other` and note "inbound recruiter contact."
- If Gmail or Google Drive access isn't connected, say so plainly and stop — don't guess at data.
- Never invent dates, companies, content, or candidate sentiment that isn't actually present in an email or in what the user told Claude — leave a field blank rather than guessing, and never put words in the candidate's mouth in the Experiences tab.
