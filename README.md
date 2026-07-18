# Fresh Lead Dispatch & Allocation Engine

A Google Apps Script that automates the distribution of fresh, unassigned leads from a shared Bitrix24 "bucket" account to individual counsellors — based on filters they specify themselves in a Google Sheet, with fairness and accountability checks built in.

---

## 📌 Background

Fresh leads land in a shared holding account before being handed out to counsellors. Manually deciding who gets which leads — and making sure it's fair, filtered correctly, and only given to people actually working — used to require manual lookups and judgment calls every time. This script turns that into a self-serve request system: a counsellor (or admin) fills in a row describing what they want, checks a box, and the leads are matched, filtered, and reassigned automatically.

## 🚀 What This Achieved

- **Turned manual lead handout into a self-serve request system** — counsellors specify what they want (source, city, education, experience, salary range, quantity, sort order) and the system handles matching and assignment.
- **Built-in fairness enforcement** — leads are only released to counsellors who are actually **clocked in**, verified live against Bitrix24's time-management API before any assignment happens.
- **Unbiased distribution** — replaced a biased shuffle algorithm with a proper Fisher-Yates shuffle for "Random" sort order, so random distribution is genuinely random.
- **Major performance fix** — lead profiles (education, experience, salary, source, city) are now parsed **once per lead** instead of once per lead *per counsellor request*, cutting redundant computation from O(N×M) to O(N) and making large dispatch runs dramatically faster.
- **Resilient to Google's execution limits** — long-running dispatch jobs auto-pause and self-resume via scheduled triggers instead of failing outright when Apps Script's time limit is hit.
- **Transparent rejection reporting** — when a counsellor's filters can't be fully satisfied, the sheet reports exactly *why* (e.g. "Blocked by: City(12), Education(4)") instead of a vague failure.
- **Full audit trail** — every dispatch attempt (who, how many requested, how many assigned, and outcome) is logged to a Master Log, with problem rows auto-highlighted.
- **Hardened against silent failures** — several bugs were fixed where errors (API failures, clock-in check exceptions, a falsy-value bug treating sub-source `0` as "Any") were previously swallowed silently instead of surfacing in logs.
- **Built-in analytics** — on-demand reports break down the entire fresh-lead pool by education, salary band, and source, so admins can see what's actually sitting in the bucket before dispatching.

Net result: a manual, judgment-heavy lead-handout process became a fair, filterable, self-service system with full accountability and minimal admin overhead.

## ⚙️ How It Works

1. **Reads the "Dispatch" sheet** — each row is a counsellor's request: name, Bitrix ID, sub-source filter, lead quantity, sort order (Oldest/Newest/Random), city, education, min/max experience, min/max salary (LPA), and a checkbox to trigger it.
2. **Fetches every fresh lead** from the shared bucket account (`SOURCE_USER_ID`, status `NEW`) via paginated `crm.lead.list.json` calls.
3. **Pre-computes a profile for every lead once** — education level, years of experience, salary (LPA), source name, and city — parsed from raw Bitrix24 fields via regex.
4. **For each checked request row:**
   - Verifies the counsellor is clocked in (`timeman.status.json`) — skips the row with "Aborted: Not clocked in" if not.
   - Sorts/shuffles the available lead pool per the row's chosen order.
   - Walks the pool applying filters in sequence (source → city → education → experience → salary), skipping leads already claimed by an earlier row in the same run.
   - Assigns matches via batched `crm.lead.update` calls (up to 50 per batch), tagging each with an assignment timestamp.
   - Tracks duplicate phone numbers across the run as a data-quality flag.
5. **Writes live status back to the sheet** per row — remaining count, running progress, or a specific rejection breakdown if the request couldn't be fully filled.
6. **Auto-pauses and resumes** if a run approaches Apps Script's execution time limit, picking up automatically via a scheduled trigger rather than failing.
7. **Logs every dispatch** (requested vs. assigned, status) to a "Master Log" sheet, with problem entries auto-highlighted in red.
8. **Creates a recurring daily trigger** (8:15 AM) so dispatch can also run unattended.

## 🖱️ Usage

Run these functions from the Apps Script editor or wire them into a custom menu:

| Function | Description |
|---|---|
| `runBulkAssignment` | Main entry point — processes all checked rows in the Dispatch sheet |
| `generateFreshLeadAnalytics` | Writes an education/salary breakdown of the current fresh-lead pool (columns P/Q) |
| `generateLeadReport` | Fuller dashboard version with source breakdown added (columns S–W) |
| `extractSubSourceIDs` | Admin tool — dumps Bitrix24's internal sub-source IDs and readable names into a `SubSource_Map` tab |

## 🧩 Configuration

- **`WEBHOOK_URL`** — your Bitrix24 REST webhook URL, must end with `/` (replace with your own token; don't commit real tokens to a public repo).
- **`SOURCE_USER_ID`** — the Bitrix24 user ID holding the shared fresh-lead bucket.
- **`FRESH_LEAD_STATUS`** — the lead status considered "fresh" (default `"NEW"`).
- **`MICRO_BATCH_SIZE`** — max commands per Bitrix24 batch call (default `50`, Bitrix's cap).
- **`SUB_SOURCE_MAP`** — hardcoded lookup of internal sub-source IDs to readable names; regenerate via `extractSubSourceIDs` if sources change.

> ⚠️ **Note:** Update `WEBHOOK_URL` with your own Bitrix24 REST endpoint before running this in your own environment. Store real tokens securely — never hardcode them in a committed file.

## 📋 Dispatch Sheet Columns (expected layout)

| Column | Field |
|---|---|
| A | Counsellor Name |
| B | Bitrix24 User ID |
| C | Sub-Source filter (blank/"Any" = no filter) |
| D | Requested lead count |
| E | Sort order (Oldest to Newest / Newest to Oldest / Random) |
| F | City filter |
| G | Education filter |
| H | Min Experience (years) |
| I | Max Experience (years) |
| J | Min Salary (LPA) |
| K | Max Salary (LPA) |
| L | Checkbox to trigger the request |
| M | Live status/output |

## 🛡️ Safety & Fairness Design

- **Clock-in verification** ensures leads only go to counsellors actively working, checked fresh against Bitrix24 for every request row.
- **No double-assignment within a run** — once a lead is claimed by one row, it's marked `taken` and skipped by all subsequent rows.
- **Unbiased random distribution** via Fisher-Yates shuffle.
- **Time-budget aware** — self-pauses and resumes via triggers rather than risking a partial, silently-failed run.
- **Explicit rejection tracking** — every filtered-out lead is categorized by which filter rejected it, so "0 matched" isn't a dead end — it's a diagnosable outcome.

## 📝 Requirements

- A Google Sheet with `Dispatch` and `Master Log` tabs.
- A Bitrix24 REST webhook with permissions for `crm.lead.list`, `crm.lead.update`, `batch`, `timeman.status`, and `crm.lead.userfield.list`.
- Google Apps Script permissions for `UrlFetchApp`, `ScriptApp` (triggers), and `Session`.

---

*Built to replace manual, judgment-based lead handouts with a fair, filterable, self-service dispatch system.*
