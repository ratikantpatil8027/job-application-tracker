# Job Application Tracker (Claude Skill)

A [Claude Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) that scans your Gmail for job-application-related emails — application confirmations, recruiter outreach, interview scheduling, take-home assessments, offers, and rejections — and turns them into a Google Sheet kept in a dedicated **"Job Application Tracker"** Drive folder, with:

- **Timeline** (main tab): one row per company/role — current stage, first/last contact dates, a stage-by-stage history string, and a flag for applications that have gone quiet and need a follow-up
- **Experiences**: one row per interview round — what was asked, the format, interviewer(s) if known, the candidate's own notes on how it went, and any feedback the company gave back. Fillable two ways: tell Claude afterward ("log my interview with Acme: ..."), or Claude will proactively ask once it notices a scheduled interview date has passed with nothing logged yet
- **Details**: one row per company/role — a short JD summary, location, comp range if mentioned, point of contact, and an overview of the interview process
- **Raw Log**: every classified email, one row each, kept as the underlying audit trail

## What it does

1. Searches Gmail using several targeted queries (application keywords, interview/recruiter language, assessment language, offer/rejection language) over a configurable time window (defaults to the last 90 days)
2. Reads each candidate thread in full and classifies every email into one of: `Application Sent`, `Ack/Confirmation`, `Screening Call`, `Interview Scheduled`, `Assessment/Take-home`, `Offer`, `Rejection`, `Follow-up/Other`
3. Groups emails by company (pulling the real employer name out of the subject/body when the email comes from an ATS like Greenhouse, Lever, or Workday rather than the company itself), and pulls out JD/role details and interview logistics where present
4. Finds or creates a "Job Application Tracker" folder in Google Drive, and finds or creates the tracker spreadsheet inside it
5. On repeat runs, downloads the existing sheet first so manually-logged Experiences/Details rows are preserved, merges in new email data, and re-uploads (see "Known limitation" below)
6. Lets the candidate log interview experiences and company feedback in their own words, either proactively prompted or on request
7. Reports back in chat with a short summary — number of companies tracked, how many are awaiting a response, which need a nudge, and which past interviews don't have a logged experience yet

## Requirements

- Claude with **Gmail** and **Google Drive** connected (via Claude's Google Workspace connectors)
- `openpyxl` available in Claude's execution environment (used to build the spreadsheet before upload)

## Installation

### Claude.ai / Claude apps
1. Download `job-application-tracker.skill` from this repo (or build it yourself — see below)
2. In Claude, go to **Settings → Capabilities → Skills** and upload the `.skill` file
3. Make sure your Gmail and Google Drive connectors are enabled

### Manual / Claude Code
Copy the `job-application-tracker/` folder (containing `SKILL.md`) into your skills directory, e.g. `~/.claude/skills/` or your project's `.claude/skills/` folder.

## Usage

Just ask, in natural language:

> "Can you check my email for any job application updates and put together a tracker?"
>
> "What's the status of my job applications? Build me a sheet."
>
> "Go through my inbox for the last 6 months and track my job search."

Claude will confirm scope if it's ambiguous (time range, etc.), then do the search → classify → build → upload workflow on its own.

## Building the `.skill` package yourself

If you have the [skill-creator](https://github.com/anthropics/skills) tooling available:

```bash
python -m scripts.package_skill path/to/job-application-tracker
```

This produces `job-application-tracker.skill`, a distributable zip of the skill folder.

## Notes & limitations

- Classification quality depends on email phrasing — ambiguous or unusually-worded emails may land in `Follow-up/Other`.
- The skill is told to leave fields blank rather than guess when it can't confidently determine a date, company, or role — so don't be surprised by occasional blanks rather than fabricated data.
- **No in-place update**: the Drive connector this skill uses can create and read files but can't overwrite or delete one. Refreshing the tracker downloads the current sheet, merges in new data, and re-uploads it as a new file in the same folder — so older versions stick around until manually deleted. The skill will tell you the old filename/date when this happens.
- This skill only reads email metadata/content to build the sheet; it does not send, label, delete, or otherwise modify anything in your inbox.

## License

MIT — see [LICENSE](LICENSE).
