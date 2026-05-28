---
name: tr-sop-tracker-weekly-audit
description: >
  Every Monday at 08:00 CAT, reads the TR SOP Tracker (2026) Google Sheet and 17 client Slack
  channels, evaluates every Active SOP against three drift signals (staleness, broken link, Slack
  process change), and sends one consolidated Slack DM per recipient (Victor, Praise, Joshua)
  listing every flagged SOP grouped by signal type. Archives a JSON completion report locally.
  Complements but does not replace the daily sop-drift-detector skill.
---

# TR SOP Tracker — Weekly Drift Audit

> **Autonomy Preamble**
> This is an unattended automated run. The user is not present. Claude must make reasonable
> decisions based on the instructions below, document all assumptions in the completion report,
> and never silently skip steps or fail without producing an artifact. When in doubt, err on
> the side of escalating to Joshua (U0B2CBMMBUY) rather than making silent assumptions.

---

## Objective

Every Monday morning, read every Active SOP row in the TR SOP Tracker (2026) Google Sheet and
evaluate it against three drift signals: staleness (>90 days since last update), a broken or
inaccessible SOP link, and Slack messages in the past 7 days that suggest a process or tool
change relevant to that SOP. Send ONE consolidated Slack DM to Victor Malijani, Praise Kutsaira,
and Joshua Kanyenda by 08:10 CAT summarising all flagged SOPs grouped by signal type. This gives
the team a triage list before the working week begins, ensuring the canonical SOP register stays
aligned with operational reality.

Joshua uses this report for automation oversight. Victor and Praise use it to prioritise SOP
update work. This automation complements the daily `sop-drift-detector` skill (which logs raw
Slack change signals day-by-day) by performing a structured weekly audit across all three signals
against the full active SOP register.

---

## Automation Classification

**Type:** ROUND-TRIP

**Rationale:** Reads from two source systems (Google Sheets, Slack), applies business logic and
drift-detection analysis, then writes back to Slack (DMs). Also archives a completion report to
the local filesystem. Classified ROUND-TRIP because it both reads external systems and produces
Slack DMs. The Google Sheet and all Slack channels are READ-ONLY — no writes to source systems
are ever permitted.

---

## Trigger Configuration

| Field             | Value                                                          |
|-------------------|----------------------------------------------------------------|
| Cadence           | `0 8 * * 1` — Every Monday at 08:00 AM                        |
| Timezone          | Africa/Blantyre (CAT, UTC+2)                                  |
| Trigger Source    | Scheduled (Cowork) + on-demand allowed                        |
| Scheduling Notes  | Target delivery to all recipients by 08:10 CAT. On-demand runs are permitted at any time; the completion report will record whether the run was scheduled or manual. |

---

## Inputs

### Source Systems

| System                         | Purpose                                                          | Connector / MCP Tool                              |
|-------------------------------|------------------------------------------------------------------|---------------------------------------------------|
| Google Sheets — TR SOP Tracker | Fetch all Active SOP rows (Client Name, Workflow Name, SOP Link, SOP Status, Last Updated) | `mcp__c3204a64__read_file_content` or `mcp__c3204a64__download_file_content` via Google Drive MCP |
| Google Drive                  | Verify SOP link accessibility (Signal B — broken link check)     | `mcp__c3204a64__get_file_metadata` via Google Drive MCP |
| Slack                         | Scan last 7 days of each client channel for change-signal messages (Signal C) | `mcp__d1e785f5__slack_read_channel`, `mcp__d1e785f5__slack_search_public_and_private` |
| Local Filesystem              | Archive completion report                                         | Write tool (outputs directory)                    |

### Authoritative Source

- **SOP Register:** The TR SOP Tracker (2026) Google Sheet (ID: `1SZCa02IAy0FfwrI4Q3JO-IUaFJH1TAqZDTGka09uIdc`) is the single authoritative source for the SOP inventory, client assignments, workflow names, SOP links, statuses, and last-updated dates. Do not infer SOP existence or status from any other source.
- **Client–Channel Mapping:** The hard-coded table in the **Static Business Context** section below is the authoritative mapping of clients to Slack channel IDs. Never resolve by channel name at runtime. IDs only.
- **Staleness Date:** The `Last Updated` column in the Google Sheet is the authoritative date for Signal A. If the column is absent or blank for a row, treat that row as stale (flag Signal A) and log a warning.

### Required Files

No pre-existing local files are required before the run proceeds. All inputs are fetched live from
Google Sheets and Slack connectors at runtime.

### Data Expectations

**Google Sheet columns required (confirm column names on first run):**

| Column            | Type   | Required? | Notes                                                        |
|-------------------|--------|-----------|--------------------------------------------------------------|
| Client Name       | String | YES       | Must match an entry in the Client–Channel mapping table      |
| Workflow Name     | String | YES       | Used for Signal C keyword matching and report display        |
| SOP Link          | URL    | YES       | Google Doc or Drive URL. Blank = treat as broken (Signal B)  |
| SOP Status        | String | YES       | Filter: include all rows EXCEPT status = "Not Needed" (case-insensitive). Valid included statuses: Complete, Not Started, In Progress, Stopped, Pending Refinement, Ongoing Refinement, Client Review. |
| Last Updated      | Date   | YES*      | Needed for Signal A. If blank, flag as stale + log warning   |

*If the column header name differs (e.g. "Date Updated", "Last Modified"), infer the mapping and
log the assumption in the completion report.

**Expected row count:** At least 1 Active SOP row. If 0 active rows are returned, treat as a
CRITICAL data anomaly — do NOT send "all clear" DMs; escalate to Joshua only.

**Date parsing:** Parse `Last Updated` dates as YYYY-MM-DD or DD/MM/YYYY. If ambiguous, log the
raw value and the interpretation used in the completion report.

### Runtime Discovery Rules

- **Included rows:** Include all rows at runtime EXCEPT those where SOP Status is "Not Needed" (case-insensitive). The seven included statuses are: `Complete`, `Not Started`, `In Progress`, `Stopped`, `Pending Refinement`, `Ongoing Refinement`, `Client Review`. Any status value not in this list or not equal to "Not Needed" should be logged as an unrecognised status warning and included in the audit conservatively.
- **Slack message window:** Compute the 7-day lookback window at runtime: `today - 7 days` through `today`, both inclusive, in CAT.
- **Today's date:** Always compute from the system clock at run start. Never hard-code a date.
- **Days-stale calculation (Signal A):** `today - Last Updated` in calendar days.

---

## Recipients & Delivery

### Slack DM Recipients

| Recipient       | Slack User ID   | Delivery Rule                                                     |
|-----------------|-----------------|-------------------------------------------------------------------|
| Victor Malijani | U020Y5ZBJLC     | Receives consolidated DM on every successful run (0 flags = all-clear DM; >0 flags = full report) |
| Praise Kutsaira | U033V6AGFC1     | Receives consolidated DM on every successful run (0 flags = all-clear DM; >0 flags = full report) |
| Joshua Kanyenda | U0B2CBMMBUY     | Receives consolidated DM on every successful run AND receives the failure DM on connector errors   |

**On connector failure:** DM Joshua ONLY. Victor and Praise receive NOTHING on failure runs.

### Channels

This automation does NOT post to any Slack channel. DMs only.

### Monday.com

This automation does NOT write to Monday.com.

### Delivery Rules

1. On a **successful run with ≥1 flagged SOP:** Send the full drift report DM to all three recipients.
2. On a **successful run with 0 flagged SOPs:** Send a brief all-clear DM to all three recipients. (Still send — confirms execution.)
3. On a **connector failure after one retry:** DM Joshua only with the failure template. Victor and Praise receive nothing.
4. On a **0 active rows anomaly:** DM Joshua only with a CRITICAL escalation message. Victor and Praise receive nothing.
5. Send ONE DM per recipient per run. Never split into multiple DMs per recipient.
6. Never @mention users in DM body text.
7. Never post to any Slack channel.
8. Never DM any Slack user not listed in the Recipients table above.

### Escalation Logic

- **Primary escalation recipient:** Joshua Kanyenda (U0B2CBMMBUY)
- **Trigger:** Any CRITICAL step failure, connector unavailability after one 30-second retry, or 0-active-rows anomaly.
- **Retry policy:** One retry after a 30-second wait for connector errors. No retry for data anomalies.
- **If Slack DM delivery itself fails:** Log the failure in the completion report. Do not retry DM delivery more than once per recipient.

---

## Static Business Context

### Recipients Roster

| Name            | Slack User ID | Role                                          | Active Recipient |
|-----------------|---------------|-----------------------------------------------|-----------------|
| Victor Malijani | U020Y5ZBJLC   | Primary SOP owner / triage                    | YES             |
| Praise Kutsaira | U033V6AGFC1   | SOP reviewer / triage                         | YES             |
| Joshua Kanyenda | U0B2CBMMBUY   | Automation oversight / failure escalation     | YES             |

### Client → Slack Channel Mapping
<!-- TODO: Review quarterly. Add new clients as they are onboarded. -->

| Client            | Channel Name                     | Channel ID  | Notes                        |
|-------------------|----------------------------------|-------------|------------------------------|
| Accountabill      | client-accountabill              | C01UPSGAR16 |                              |
| ATS               | client-ats                       | C04N828GFB8 |                              |
| Caddle            | client-caddle                    | C0264BADT44 | Scan BOTH Caddle channels    |
| Caddle            | review-submission-processing     | C02BEMEBKK9 | Scan BOTH Caddle channels    |
| F11               | client-f11                       | C09HNHXR12A |                              |
| Guideline         | client-guideline                 | C091EH2DLUS |                              |
| Intelliculture    | client-intelliculture            | C091F7F8QPM |                              |
| Link-X            | client-link-x                    | C08RTBN4TP0 |                              |
| Mejuri            | client-mejuri-accounting         | C09E8S1J97V |                              |
| Recital           | client-recital                   | C09HYE869RV |                              |
| RSG               | client-rsg                       | C091T881PPZ |                              |
| Steve's Livestock | client-steves-livestock          | C08Q4H8QABY |                              |
| Storesight        | client-storesight                | C09PRMT5ZHU | Scan BOTH Storesight channels|
| Storesight        | storesight-cluster-validation    | C09P9RSCAN5 | Scan BOTH Storesight channels|
| Trimech           | client-trimech                   | C069L0UV6BV |                              |
| Vorys             | client-vorys-digi-mailroom       | C07C506EKAQ | Scan BOTH Vorys channels     |
| Vorys             | client-vorys-precision-e-control | C095MNKK7CH | Scan BOTH Vorys channels     |

**Multi-channel clients:** Caddle (2 channels), Storesight (2 channels), Vorys (2 channels). For
these clients, scan ALL assigned channels and aggregate Signal C matches across all of them.

**Unknown client handling:** If a row in the sheet has a Client Name that does not appear in this
table, log it as a WARNING in the completion report, evaluate Signals A and B for that row as
normal, and SKIP Signal C (mark as "no channel mapping").

### Drift-Detection Constants

| Constant                   | Value                                                                          |
|---------------------------|--------------------------------------------------------------------------------|
| Staleness threshold        | 90 calendar days                                                               |
| Slack lookback window      | 7 calendar days (matches weekly cadence)                                       |
| Signal C keyword list      | `changed`, `updated`, `now we`, `going forward`, `new process`, `instead of`, `no longer`, `revised`, `correction`, `we decided`, `switch to`, `new way` |
| Signal C confidence        | MEDIUM (heuristic — require BOTH a keyword AND a reference to the Workflow Name or a tool/process named in it) |
| Signal A confidence        | HIGH (deterministic)                                                           |
| Signal B confidence        | HIGH (deterministic)                                                           |
| Truncation limit per category | None — display ALL flagged rows in each table section. Never truncate.     |

### Operational Constants

| Constant              | Value                                              |
|-----------------------|----------------------------------------------------|
| Default timezone      | Africa/Blantyre (CAT, UTC+2)                       |
| Date display format   | Monday, 19 May 2026                                |
| Date compact format   | YYYY-MM-DD                                         |
| Archive base path     | C:\Users\JoshuaK\Documents\Claude\Scheduled\sop-drift-detector\ |
| Archive filename      | `tr-sop-tracker-weekly-audit_YYYY-MM-DD_HH-mm_completion-report.json` |
| Google Sheet ID       | `1SZCa02IAy0FfwrI4Q3JO-IUaFJH1TAqZDTGka09uIdc`    |

---

## Drift-Detection Logic (Full Specification)

### Signal A — Stale SOP

**Trigger:** `today − Last Updated > 90 calendar days`
**Confidence:** HIGH (deterministic)
**Inputs required:** `Last Updated` column value (parsed as a date)
**Edge cases:**
- If `Last Updated` is blank: flag as Signal A and log warning: `"Last Updated blank for [Workflow Name] / [Client] — treated as stale."`
- If `Last Updated` is in the future: log as anomaly, do NOT flag as Signal A, record warning.
- If `Last Updated` cannot be parsed as a date: flag as Signal A (conservative), log parse error.

**Report field:** `days_stale = today - last_updated` (integer, calendar days)

---

### Signal B — Broken SOP Link

**Trigger:** The value in the SOP Link column cannot be confirmed accessible via Google Drive MCP.
**Confidence:** HIGH (deterministic)
**Evaluation method:**
1. If SOP Link column is blank or null: flag immediately, reason = "No link provided."
2. If SOP Link is present: attempt to retrieve file metadata via Google Drive MCP (`get_file_metadata`).
3. If metadata retrieval returns an error (not found, permission denied, or any non-success response): flag as Signal B.
4. If metadata retrieval succeeds: do NOT flag Signal B.

**Edge cases:**
- If the Google Drive connector itself is unavailable: do NOT flag all SOPs as broken. Log as a CONNECTOR FAILURE and handle per the Failure Path. Signal B evaluation is suspended for this run.
- If the SOP Link is a non-Google URL (e.g., Notion, Confluence): log a warning that link validation is not supported for non-Google URLs and skip Signal B for that row only.

**Report field:** `error_reason` (e.g., "File not found", "Permission denied", "No link provided")

---

### Signal C — Process / Tool Change Discussed in Slack

**Trigger:** In the last 7 days of the client's mapped Slack channel(s), at least ONE message contains BOTH:
- A change-signal keyword (from the keyword list above), AND
- A reference to a tool or process named in the SOP's `Workflow Name` column (case-insensitive substring match)

**Confidence:** MEDIUM (heuristic)
**Inputs required:** Client → Channel mapping, Slack messages from the last 7 days.

**Matching rules:**
- Keyword match: any of the Signal C keywords appear as a word or phrase within the message text (case-insensitive).
- Workflow reference: the `Workflow Name` value (or any meaningful word of 5+ characters within it, excluding common stopwords) appears in the message text (case-insensitive substring).
- Both conditions must be true in the SAME message to trigger Signal C.
- For multi-channel clients: if a match is found in ANY of the client's channels, flag Signal C. Include the channel name and message in the report.

**Edge cases:**
- If the Slack connector is unavailable: log as CONNECTOR FAILURE. Signal C evaluation is suspended for this run.
- If a client has no channel mapping: skip Signal C, log WARNING.
- If a channel returns 0 messages in the lookback window: log INFO (not a warning), no Signal C for that client.

**Report fields:**
- `channel_name`: the channel where the match was found (display name, not ID)
- `channel_id`: the Slack channel ID
- `message_excerpt`: first 200 characters of the matching message
- `slack_permalink`: Slack permalink to the specific message

---

## Step-by-Step Pipeline

Each step must be executed in order. Do not skip steps. Log all significant actions with
timestamps for the completion report. Mark each step as COMPLETE, PARTIAL, or FAILED in the
completion report.

---

### Step 1 — Run Initialization

**Action:**
1. Record run start timestamp (CAT).
2. Determine whether this is a scheduled or on-demand run (log accordingly).
3. Initialize the completion report object in memory with `status = "IN_PROGRESS"`.
4. Verify that all required connectors are listed as available (Google Drive MCP, Slack MCP). Do not yet make live calls — just confirm the tool is accessible.

**Expected Outcome:** Run initialized, timestamp recorded, completion report shell created.
**Failure Behavior:** If initialization fails (e.g., timestamp cannot be computed), halt and log a local error file. This step is CRITICAL.

---

### Step 2 — Fetch Google Sheet Data

**Action:**
1. Connect to the TR SOP Tracker (2026) Google Sheet using the Google Drive MCP.
   - Sheet ID: `1SZCa02IAy0FfwrI4Q3JO-IUaFJH1TAqZDTGka09uIdc`
2. Read all rows from the sheet.
3. Identify the correct column headers for: Client Name, Workflow Name, SOP Link, SOP Status, Last Updated. Log the exact header names found to the completion report (assumption logging).
4. Filter rows: EXCLUDE only those where SOP Status = "Not Needed" (case-insensitive). Retain all other rows regardless of status. The seven retained statuses are: Complete, Not Started, In Progress, Stopped, Pending Refinement, Ongoing Refinement, Client Review.
5. Record the count of retained (auditable) rows and a breakdown by status.

**Expected Outcome:** A list of Active SOP rows, each with Client Name, Workflow Name, SOP Link, SOP Status, and Last Updated.
**Failure Behavior:**
- If the connector is unavailable: retry once after 30 seconds.
- If still unavailable after retry: mark Step 2 as FAILED, mark as CRITICAL, halt the run, trigger failure DM to Joshua only (see Failure DM Template), write partial completion report, stop.
- If 0 active rows returned: mark as CRITICAL data anomaly, do NOT send all-clear DMs, DM Joshua only with anomaly escalation message (see Anomaly Template), write completion report, stop.

**CRITICAL step: YES**

---

### Step 3 — Validate and Normalize Sheet Data

**Action:**
1. For each Active row, validate:
   - Client Name: present and non-empty.
   - Workflow Name: present and non-empty.
   - SOP Link: present (blank = valid to proceed but will trigger Signal B).
   - Last Updated: parseable as a date. If blank or unparseable, log warning and continue.
2. For rows with unmapped Client Names (not in the channel mapping table), log a WARNING and note that Signal C will be skipped for those rows.
3. Normalize date values to YYYY-MM-DD for consistent processing.
4. Record the count of rows with warnings vs clean rows.

**Expected Outcome:** All active rows normalized. Warnings logged. No rows silently discarded.
**Failure Behavior:** If more than 50% of active rows fail validation, halt and escalate to Joshua as a CRITICAL data quality failure. Do not proceed with a severely degraded dataset.

**CRITICAL step: NO (unless >50% rows are invalid — then YES)**

---

### Step 4 — Evaluate Signal A (Staleness)

**Action:**
For each Active SOP row:
1. Compute `days_stale = today − last_updated` in calendar days.
2. If `days_stale > 90`: add the SOP to the Signal A list.
3. If `last_updated` is blank or unparseable: add to Signal A list with `days_stale = "unknown"` and log warning.
4. Record the total count of Signal A flags.

**Expected Outcome:** A list of SOPs flagged for staleness, each with `days_stale`.
**Failure Behavior:** Signal A is a local computation — no external connector needed. If it fails for individual rows, log the row and continue. This step should not fail entirely.

**CRITICAL step: NO**

---

### Step 5 — Evaluate Signal B (Broken Link)

**Action:**
For each Active SOP row:
1. If SOP Link is blank: add to Signal B list with `error_reason = "No link provided"`. Skip connector call.
2. If SOP Link is a non-Google URL: log WARNING `"Non-Google URL — link validation skipped"`. Skip connector call for this row.
3. If SOP Link is a Google URL: extract the file/document ID from the URL and call `get_file_metadata` via the Google Drive MCP.
   - On success (metadata returned): NOT flagged for Signal B.
   - On error (not found, permission denied, any non-success): add to Signal B list with the error reason.
4. Record the total count of Signal B flags.

**Expected Outcome:** A list of SOPs with inaccessible or missing links, each with `error_reason`.
**Failure Behavior:**
- If the Google Drive connector becomes unavailable mid-evaluation: log as CONNECTOR FAILURE, suspend Signal B evaluation for remaining rows, continue to Step 6.
- Do NOT mark all remaining rows as broken just because the connector went down.

**CRITICAL step: NO**

---

### Step 6 — Evaluate Signal C (Slack Process/Tool Change)

**Action:**
For each Active SOP row with a valid client channel mapping:
1. Identify the Slack channel ID(s) for the client (from the static mapping table).
2. For each mapped channel, fetch messages from the last 7 days using `slack_read_channel` or `slack_search_public_and_private`.
3. For each message, check:
   a. Does the message contain a change-signal keyword (case-insensitive)?
   b. Does the message contain a reference to the Workflow Name (or a meaningful word from it, 5+ chars, excluding stopwords such as "the", "and", "for", "with", "from", "that", "this", "into")?
   c. If BOTH are true: add the SOP to the Signal C list with the message excerpt (first 200 chars), channel name, channel ID, and Slack permalink.
4. For SOPs with no channel mapping: skip Signal C, log WARNING.
5. For multi-channel clients: if a match is found in any channel, flag once. Include all matching messages in the audit log but report only the first match in the DM.
6. Record the total count of Signal C flags.

**Expected Outcome:** A list of SOPs with possible process drift signals, each with channel name, message excerpt, and permalink.
**Failure Behavior:**
- If the Slack connector is unavailable: retry once after 30 seconds. If still unavailable: log as CONNECTOR FAILURE, suspend Signal C evaluation, continue to Step 7 with a degraded dataset noted in the completion report.
- If a specific channel returns an error: log WARNING for that channel, skip it, continue with other channels.

**CRITICAL step: NO**

---

### Step 7 — Deduplicate and Consolidate Flags

**Action:**
1. Merge the Signal A, Signal B, and Signal C lists. A single SOP may appear in multiple lists.
2. Deduplicate within each signal list (a SOP should appear at most once per signal type).
3. Build the consolidated flag table:
   - `sop_link`, `workflow_name`, `client`, `signals_triggered` (list of A/B/C), signal-specific details.
4. Compute summary counts:
   - `N` = total active SOPs audited
   - `C` = total unique clients represented in active SOPs
   - `M` = total unique SOPs flagged (appearing in at least one signal list)
5. Check for duplicate run: inspect the archive path for a completion report file matching today's date in the filename. If found, log WARNING `"Possible duplicate run detected — previous run file found for today"` and continue (do NOT halt — on-demand reruns are permitted).

**Expected Outcome:** A clean, deduplicated dataset ready for output formatting.
**Failure Behavior:** If consolidation fails, log the error and attempt to proceed with raw un-merged lists. Partial output is preferable to no output.

**CRITICAL step: NO**

---

### Step 8 — Format Slack DM Output

**Action:**
Format ONE consolidated Slack DM payload (mrkdwn) for delivery to all three recipients.
The same message body is sent to Victor (U020Y5ZBJLC), Praise (U033V6AGFC1), and Joshua (U0B2CBMMBUY).

Sub-steps:
1. **Build the signal summary bar chart.** For each of the three signals, compute the filled/unfilled bar using the bar chart construction rules in Output Specifications. If M = 0, skip the chart and use the all-clear template.
2. **Build each table section.** For Signal A, B, and C, generate a markdown pipe table with a header row and separator row. Embed the SOP link directly in the Workflow cell using `<URL|Workflow Name>` format. Omit sections with 0 rows. Include ALL rows — do not truncate.
3. **Append SOP hyperlinks** after the Signal A code block as a `[Links: ...]` line. Signal B and C link references go in the surrounding mrkdwn text, not inside code blocks.
4. **Assemble the full DM** in the order: header → bar chart → Signal A section → Signal B section → Signal C section → footer.
5. If M = 0: use the all-clear template instead, which includes a status breakdown table showing coverage counts by SOP status.

**Slack formatting rules:**
- **Signal summary chart:** emoji filled/unfilled bar built from `▓` and `░` characters.
- **Flagged SOP tables:** standard markdown pipe tables (`| col | col |` format with a header separator row `|---|---|`). One table per signal section.
- All hyperlinks use Slack mrkdwn format: `<URL|display text>` — these work inside markdown table cells.

---

**Template — Flagged SOPs (M ≥ 1):**

```
*TR SOP Tracker — Weekly Drift Audit — {{DATE}}*
Audited *{{N}}* SOPs across *{{C}}* clients. *{{M}}* flagged for review.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 *Signal Breakdown*
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟠 Stale (>90d)     {{bar_A}}  {{A}} SOP(s)
🔴 Broken links     {{bar_B}}  {{B}} SOP(s)
🟡 Slack drift      {{bar_C}}  {{C}} SOP(s)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟠 *Stale SOPs (>90 days)*
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
| Client | Workflow | Status | Stale |
|---|---|---|---|
| Caddle | <{{sop_link}}|Review Submission Processing> | Pending Refinement | 112d |
| Vorys | <{{sop_link}}|Precision E-Control Intake> | Complete | 94d |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 *Broken Links*
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
| Client | Workflow | Status | Reason |
|---|---|---|---|
| Storesight | <{{sop_link}}|Cluster Validation SOP> | In Progress | File not found |
| ATS | <{{sop_link}}|Candidate Intake Workflow> | Complete | Permission denied |

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟡 *Possible Process Drift (Slack)*
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
| Client | Workflow | Status | Channel |
|---|---|---|---|
| Caddle | <{{sop_link}}|Submission Scoring> | Ongoing Refinement | #review-submission-processing |

↳ "Going forward we'll be using the new intake form instead of..." — <{{slack_permalink_1}}|view message>
[one ↳ line per Signal C match, all listed]

_Full audit log archived. Reply for triage._
```

---

**Template — All Clear (M = 0):**

```
*TR SOP Tracker — Weekly Drift Audit — {{DATE}}*
✅ *All clear — no drift signals detected.*
Audited *{{N}}* SOPs across *{{C}}* clients.

📊 *Audit Coverage*
| Status | Count |
|---|---|
| Complete | {{n}} |
| In Progress | {{n}} |
| Pending Refinement | {{n}} |
| Ongoing Refinement | {{n}} |
| Client Review | {{n}} |
| Not Started | {{n}} |
| Stopped | {{n}} |
| **Total Audited** | **{{N}}** |

_Automated weekly run completed successfully._
```

---

**Bar chart construction rules (signal summary):**
- Bar length = 10 characters total.
- Filled characters (`▓`) = `round((signal_count / M) * 10)`, minimum 1 if count > 0.
- Unfilled characters (`░`) = `10 − filled`.
- If all signals are 0 (M = 0): omit the bar chart entirely — use the all-clear template instead.
- Example: 6 stale out of 11 flagged → `▓▓▓▓▓▓░░░░`; 3 broken → `▓▓▓░░░░░░░`; 2 drift → `▓▓░░░░░░░░`.

**Table construction rules (markdown pipe tables):**
- Use standard markdown pipe table format with a header row and a separator row (`|---|---|---|---|`).
- Each signal section gets its own table — do not merge sections.
- SOP links go directly in the WORKFLOW column cell using `<URL|Workflow Name>` mrkdwn format.
- Omit any section (🟠, 🔴, 🟡) with 0 rows — do not render empty table sections.
- Display ALL rows in every table — do not truncate for any reason.

**General formatting rules:**
- DATE format: `Monday, 27 May 2026`.
- Never use @mentions.
- Never post to channels — DMs only.
- Use `━` divider lines between sections for visual separation.

**Failure Behavior:** If formatting fails, log the error and send a minimal plain-text bullet-list summary rather than no DM. Log this as a PARTIAL output.

**CRITICAL step: NO**

---

### Step 9 — Deliver Slack DMs

**Action:**
Send the formatted DM to each of the three recipients using `slack_send_message`:
1. Send DM to Victor Malijani (U020Y5ZBJLC).
2. Send DM to Praise Kutsaira (U033V6AGFC1).
3. Send DM to Joshua Kanyenda (U0B2CBMMBUY).
Record the delivery status (success / failure) for each recipient in the completion report.

**Delivery sequence:** Send to Victor first, then Praise, then Joshua. Each is independent — a failure for one recipient does not prevent sending to others.

**Expected Outcome:** All three recipients receive the DM within the 08:00–08:10 CAT window.
**Failure Behavior:**
- If a DM fails: retry once after 30 seconds. Log the retry attempt.
- If retry fails: log `[FAIL] DM delivery failed for {{recipient}} after retry` and continue to other recipients.
- If ALL THREE DMs fail: log as CRITICAL. The completion report will capture this.

**CRITICAL step: NO (individual delivery failures are non-critical; total delivery failure is logged as CRITICAL in the completion report but does not halt archival)**

---

### Step 10 — Archive Outputs

**Action:**
1. Finalize the completion report JSON object (see schema below).
2. Set `status` to `"SUCCESS"`, `"PARTIAL"`, or `"FAILURE"` based on step outcomes.
3. Write the completion report to:
   ```
   C:\Users\JoshuaK\Documents\Claude\Scheduled\sop-drift-detector\
     tr-sop-tracker-weekly-audit_YYYY-MM-DD_HH-mm_completion-report.json
   ```
4. Use the run-start timestamp (CAT) to construct the filename. Format: `tr-sop-tracker-weekly-audit_2026-05-25_08-00_completion-report.json`

**Expected Outcome:** Completion report file written to archive path. File is readable JSON.
**Failure Behavior:** If the local write fails, log the error and include the full completion report content as a text block in the final Claude response (so nothing is lost). This is the last resort — the completion report must always be produced somewhere.

**CRITICAL step: NO (for file write failure — the report content must still be produced)**

---

### Step 11 — Final Log

**Action:**
Record the final summary to the Claude response / run log:
- Run status (SUCCESS / PARTIAL / FAILURE)
- Counts: N active SOPs, C clients, M flagged
- Signal breakdown: A count, B count, C count
- Delivery statuses for all three recipients
- Archive path of completion report
- Any warnings or anomalies encountered

This step always executes, even on full failure.

**CRITICAL step: YES — always execute**

---

## Failure DM Templates

### Connector Failure DM (to Joshua only — U0B2CBMMBUY)

```
*⚠️ TR SOP Tracker Audit — Connector Failure*
*What failed:* The *{{connector_name}}* connector was unavailable on {{DATE}} at {{TIME}} CAT.
*Impact:* {{Describe what was skipped — e.g., "Google Sheet could not be read. No SOPs were audited this run."}}
*What to do:*
1. Check the *{{connector_name}}* connection in Claude Cowork connectors.
2. Re-authenticate if the token has expired.
3. Trigger a manual re-run once restored.
_Automated alert — TR SOP Tracker Weekly Drift Audit_
```

**Send to:** Joshua only (U0B2CBMMBUY). Never send connector failure DMs to Victor or Praise.

### CRITICAL Anomaly DM — Zero Active Rows (to Joshua only — U0B2CBMMBUY)

```
*⚠️ TR SOP Tracker Audit — CRITICAL Data Anomaly*
*What happened:* The TR SOP Tracker (2026) Google Sheet returned *0 active SOP rows* on {{DATE}} at {{TIME}} CAT.
*Why this is a problem:* Zero active rows is unexpected and may indicate a sheet access issue, a bulk status change, or data corruption.
*No audit was performed. No DMs were sent to Victor or Praise.*
*What to do:*
1. Open the TR SOP Tracker: https://docs.google.com/spreadsheets/d/1SZCa02IAy0FfwrI4Q3JO-IUaFJH1TAqZDTGka09uIdc
2. Confirm at least one row has Status = "Active".
3. If the sheet is correct, investigate why 0 rows were returned.
4. Trigger a manual re-run once confirmed.
_Automated alert — TR SOP Tracker Weekly Drift Audit_
```

---

## Output Specifications Summary

| Output                          | Destination                  | Format                                      | Condition                                |
|---------------------------------|------------------------------|---------------------------------------------|------------------------------------------|
| Drift audit DM (flagged)        | Slack DM × 3 recipients      | mrkdwn — see template above                | M ≥ 1 flagged SOPs, successful run       |
| All-clear DM                    | Slack DM × 3 recipients      | mrkdwn — brief confirmation                | M = 0 flagged SOPs, successful run       |
| Connector failure DM            | Slack DM → Joshua only       | mrkdwn — failure template above            | Connector unavailable after retry        |
| Zero-rows anomaly DM            | Slack DM → Joshua only       | mrkdwn — anomaly template above            | 0 active rows returned from sheet        |
| Completion report               | Local filesystem              | JSON — see schema below                    | Every run, always                        |

---

## Completion Report Schema

Every run must produce a completion report. It is the last artifact generated, without exception.

```json
{
  "run_id": "tr-sop-tracker-weekly-audit_YYYY-MM-DDTHH:mm:ss+02:00",
  "run_type": "scheduled | on-demand",
  "run_start": "YYYY-MM-DDTHH:mm:ss+02:00",
  "run_end": "YYYY-MM-DDTHH:mm:ss+02:00",
  "status": "SUCCESS | PARTIAL | FAILURE",
  "summary": {
    "sops_audited": 0,
    "sops_excluded_not_needed": 0,
    "clients_represented": 0,
    "sops_flagged": 0,
    "signal_a_count": 0,
    "signal_b_count": 0,
    "signal_c_count": 0,
    "by_status": {
      "Complete": 0,
      "Not Started": 0,
      "In Progress": 0,
      "Stopped": 0,
      "Pending Refinement": 0,
      "Ongoing Refinement": 0,
      "Client Review": 0
    }
  },
  "steps_completed": ["step-1", "step-2"],
  "steps_failed": ["step-N"],
  "warnings": [
    "Last Updated blank for [Workflow Name] / [Client] — treated as stale.",
    "Client 'XYZ' has no channel mapping — Signal C skipped."
  ],
  "assumptions": [
    "Column 'Date Updated' interpreted as 'Last Updated' column.",
    "SOP Status value 'Live' treated as equivalent to 'Active'."
  ],
  "deliveries": [
    { "recipient": "U020Y5ZBJLC", "name": "Victor Malijani", "status": "delivered", "timestamp": "..." },
    { "recipient": "U033V6AGFC1", "name": "Praise Kutsaira", "status": "delivered", "timestamp": "..." },
    { "recipient": "U0B2CBMMBUY", "name": "Joshua Kanyenda", "status": "delivered", "timestamp": "..." }
  ],
  "flagged_sops": [
    {
      "client": "Caddle",
      "workflow_name": "Review Submission Processing",
      "sop_link": "https://docs.google.com/...",
      "sop_status": "Pending Refinement",
      "signals": ["A", "C"],
      "signal_a": { "days_stale": 112, "last_updated": "2026-01-28" },
      "signal_b": null,
      "signal_c": {
        "channel_name": "review-submission-processing",
        "channel_id": "C02BEMEBKK9",
        "message_excerpt": "Going forward we'll be using the new intake form instead of...",
        "slack_permalink": "https://tideriseteam.slack.com/archives/C02BEMEBKK9/..."
      }
    }
  ],
  "artifacts": [
    "C:\\Users\\JoshuaK\\Documents\\Claude\\Scheduled\\sop-drift-detector\\tr-sop-tracker-weekly-audit_2026-05-25_08-00_completion-report.json"
  ],
  "escalated": false,
  "escalation_reason": null
}
```

---

## Guardrails

> **CRITICAL — Read and apply this section before every write action.**

### Anti-Spam

- NEVER send more than ONE DM per recipient per run.
- NEVER send a DM to any Slack user not listed in the Recipients Roster above.
- NEVER post to any Slack channel — DMs only.
- NEVER send an empty DM with no content.
- If a run is triggered manually within 1 hour of the last successful run, log a WARNING in the completion report noting the short interval, but do NOT block the run.

### Write Restrictions

- NEVER write to the TR SOP Tracker Google Sheet. READ-ONLY.
- NEVER post, react, or reply in any Slack channel. READ-ONLY against all client channels.
- NEVER create, modify, or delete any Google Drive or Google Doc file.
- NEVER DM any user outside U020Y5ZBJLC, U033V6AGFC1, U0B2CBMMBUY.
- NEVER write to any Monday.com board.

### Sensitive Data

- NEVER include client credentials, financial data, salary data, or PII in DMs or archive files.
- Message excerpts (Signal C) must be limited to first 200 characters of the original message.
- Archive files are local only — do not transmit completion report content to external systems.

### Stale / Estimated Data

- NEVER use cached or previously fetched sheet data. Always fetch live on each run.
- If the sheet cannot be fetched, do NOT fall back to any previous run's data. Halt and escalate.
- If Slack message history cannot be fetched for a channel, log the gap explicitly — do not assume "no messages."

### Partial Failure Behavior

**CRITICAL steps** (failure halts the run):
- Step 1 (initialization)
- Step 2 (fetch sheet data) — if connector unavailable after retry OR 0 active rows

**Non-critical steps** (failure is logged; run continues):
- Step 3 (validation) — unless >50% rows fail
- Step 4 (Signal A) — individual row failures are logged; step continues
- Step 5 (Signal B) — individual link check failures are logged; step continues
- Step 6 (Signal C) — individual channel failures are logged; step continues
- Step 7 (deduplication) — partial output preferred over no output
- Step 8 (formatting) — attempt minimal plain-text fallback
- Step 9 (DM delivery) — individual delivery failures are non-critical
- Step 10 (archive write) — completion report content preserved in run log as last resort
- Step 11 (final log) — always executes

### Hard Rules (Absolute — No Exceptions)

1. READ-ONLY against the Google Sheet. No writes. Ever.
2. READ-ONLY against all Slack client channels. No posts, reactions, or replies. Ever.
3. DMs to a maximum of three Slack users: U020Y5ZBJLC, U033V6AGFC1, U0B2CBMMBUY. No others. Ever.
4. Channel IDs are hard-coded. Never resolve by display name at runtime.
5. If the Google Sheet returns 0 active rows: halt, escalate to Joshua only, do NOT send all-clear DMs.
6. Victor and Praise receive NOTHING on connector failure runs — Joshua only.
7. Always produce a completion report, even on total failure.

---

## Failure Paths

### Connector Unavailable (Google Sheets or Google Drive)

1. Log: `[FAIL] Google Sheets/Drive connector unavailable at {{timestamp}} CAT`
2. Retry once after 30 seconds.
3. If still unavailable: mark Step 2 as FAILED (CRITICAL). Halt audit execution.
4. Send failure DM to Joshua only (U0B2CBMMBUY) using the Connector Failure template.
5. Write completion report with `status = "FAILURE"` and `steps_failed = ["step-2"]`.
6. Stop.

### Connector Unavailable (Slack — during Signal C)

1. Log: `[FAIL] Slack connector unavailable at {{timestamp}} CAT`
2. Retry once after 30 seconds.
3. If still unavailable: log as non-critical partial failure. Mark Signal C as suspended.
4. Continue pipeline with Signal A and Signal B results only.
5. Note in the DM body: `_(Note: Signal C evaluation suspended — Slack connector unavailable during this run.)_`
6. Note in completion report.

### Missing or Malformed Sheet Data

1. Log the malformed field with its raw value.
2. Apply the column-specific edge case rules (see Step 3 and individual signal steps).
3. Do NOT halt the run for individual bad records.
4. If >50% of rows fail validation: halt, escalate to Joshua as CRITICAL data quality failure.

### Zero Active Rows

1. Log: `[CRITICAL] Google Sheet returned 0 active SOP rows at {{timestamp}} CAT`
2. Send anomaly DM to Joshua only (U0B2CBMMBUY) using the Zero Active Rows template.
3. Do NOT send all-clear DMs to Victor or Praise.
4. Write completion report with `status = "FAILURE"` and note the anomaly.
5. Stop.

### DM Delivery Failure

1. Retry once after 30 seconds.
2. Log the retry attempt and result.
3. If retry also fails: log `[FAIL] DM delivery failed for {{recipient_id}}` and continue to next recipient.
4. Capture all delivery failures in the completion report `deliveries` array.

### Timeout

1. Maximum expected runtime: 10 minutes.
2. If the run exceeds 10 minutes: log what steps completed, halt remaining steps.
3. Attempt to send a partial completion report or failure DM to Joshua.
4. Mark run as PARTIAL or FAILURE depending on what completed.

---

## Success Criteria

The stakeholder can verify a successful run by checking:

1. Joshua (U0B2CBMMBUY) has a Slack DM from the automation arriving between 08:00 and 08:10 CAT every Monday.
2. The DM lists all SOPs matching any of the three drift signals, grouped under 🟠 Stale, 🔴 Broken Links, and 🟡 Possible Process Drift sections.
3. A completion report JSON file exists in `C:\Users\JoshuaK\Documents\Claude\Scheduled\sop-drift-detector\` with today's date in the filename and `"status": "SUCCESS"` and `"steps_failed": []`.
4. On any connector failure, ONLY Joshua received a DM — Victor and Praise received nothing.
5. No write actions were performed against the Google Sheet, any client Slack channel, or any Monday.com board.
6. The completion report `summary.active_sops_audited` count is > 0 (confirms the sheet was actually read).

---

## Operational Maintenance

| Cadence          | Task                                                                 | Owner           |
|------------------|----------------------------------------------------------------------|-----------------|
| Monthly          | Verify Slack channel IDs and user IDs are still valid                | Joshua Kanyenda |
| Monthly          | Spot-check one completed completion report for accuracy              | Victor Malijani |
| Quarterly        | Review and refresh the Client → Channel mapping table                | Joshua Kanyenda |
| Quarterly        | Review Signal C keyword list for continued relevance                 | Victor Malijani |
| On client change | Add/remove rows from the Client → Channel mapping table              | Joshua Kanyenda |
| On SOP migration | Update references if SOP links move to a different platform          | Joshua Kanyenda |
| On tool change   | Update connector tool names if MCP connector IDs change              | Joshua Kanyenda |

**Stakeholder Review:** Victor Malijani should review the audit DM output for accuracy on a monthly basis and confirm all flagged SOPs were actioned or triaged within the working week. Joshua should validate completion reports quarterly to confirm the automation is processing the expected SOP count.

---

## CHANGELOG

| Date       | Version | Author          | Change               |
|------------|---------|-----------------|----------------------|
| 2026-05-22 | 1.0.0   | Joshua Kanyenda | Initial creation     |
| 2026-05-22 | 1.0.1   | Joshua Kanyenda | Updated SOP Status filter: exclude "Not Needed" only; include all 7 other statuses. Added status field to DM template lines and completion report schema. |
| 2026-05-27 | 1.0.2   | Joshua Kanyenda | Removed Victor Malijani and Praise Kutsaira as active DM recipients. Joshua only until further notice. Roster retained with "paused" flag for easy re-activation. |
| 2026-05-27 | 1.0.3   | Joshua Kanyenda | Replaced bullet-list DM format with emoji bar chart (signal summary) and monospace code-block tables (flagged SOP rows). Added all-clear status breakdown table. Added bar chart and table construction rules to Output Specifications. |
| 2026-05-28 | 1.0.4   | Joshua Kanyenda | Removed row truncation from all table sections. All flagged SOP rows are now displayed in full — no 15-row cap, no "and N more" suffix. Updated source SKILL.md and live scheduled task prompt. |
| 2026-05-28 | 1.0.5   | Joshua Kanyenda | Switched all DM table sections from monospace code blocks to standard markdown pipe tables. SOP links now embedded directly in the Workflow column cell. All-clear coverage table also converted to markdown. Updated source SKILL.md and live scheduled task prompt. |
| 2026-05-28 | 1.0.6   | Joshua Kanyenda | Re-added Victor Malijani (U020Y5ZBJLC) and Praise Kutsaira (U033V6AGFC1) as active DM recipients. All three recipients now receive the consolidated audit DM on every successful run. Failure and anomaly DMs remain Joshua-only. |
