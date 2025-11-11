# 📊 Bug Trend Analysis Report

This report summarises the bug trends, automation candidates, suggested test cases, and a risk-based prioritisation created from the provided Jira export.

Date: 2025-11-11

## 1. High Bug Trend Modules

| Module | Bug Count | Critical Count | Automation Gap |
|---|---:|---:|---|
| Scheduling / Calendar UI (Visits area column) | 3 | 0 | High |
| FSM input validation (feedback quantity & error messaging) | 3 | 0 | High |
| Integration / Sync (RCH → ECC) | 1 | 0 | Medium-High |
| FSM workflow / state refresh (NCT/QA review) | 1 | 0 | Medium-High |
| Attachments rendering & download | 1 | 0 | Medium |
| LGSR PDF generation / reporting | 1 | 0 | Medium |

Notes:
- "Automation Gap" rates the absence of automated tests that would have detected the issue earlier (High = tests absent or insufficient; Medium = partial coverage; Low = tests likely exist).

---

## 2. Bug Metrics Summary

- Total bugs analysed: 10
- Critical bugs: 0 (Priority field in CSV shows "Medium" for these rows)
- Average resolution time: Not computed (resolved timestamps are incomplete / inconsistent in the export). Recommendation: compute precisely from full dataset (Resolved - Created) and add to CI dashboard.

### Severity distribution

All analysed issues show Priority = Medium in the CSV.

- Medium: 10 (100%)
- High: 0
- Critical: 0
- Low: 0



### Bugs by status (simple bar)

From the provided rows, the majority are Closed/Done.

| Status | Count |
|---|---:|
| Closed / Done | 10 |

Closed/Done: ██████████ (10)

---

## 3. Automation Candidates Table (quick mapping)

This table lists the defects that could be detected by automated tests (type suggested: UI/API/Unit). Use Case 5 mapping.

| Bug ID | Title | Component | Type of Automation |
|---|---|---|---|
| PRE-1956 | New column not present when date interval start is set 2 weeks ahead | Scheduling / Calendar UI | UI (E2E) |
| PRE-1920 | New column not present when date interval set for one day | Scheduling / Calendar UI | UI (E2E) |
| PRE-1919 | New column not present when date interval set for one day | Scheduling / Calendar UI | UI (E2E) |
| PRE-957 | Engineers must not be able to use decimal points on FSM app | FSM validation | Unit + API |
| PRE-1104 | The same error message appears for every case | FSM validation / errors | Unit |
| PRE-1103 | Feedback code quantity can be set to 0 and saved | FSM Desktop / ECC sync | API (integration) |
| PRE-992 | Changes from RCH are not transferred to ECC | Integration / Sync | API (integration / contract) |
| PRE-1346 | Work order doesn't refresh in FSM after NCT and QA Manager review | FSM workflow / UI refresh | API + UI (integration E2E) |
| PRE-1220 | Changes are not reflected in LGSR generated pdf | PDF generation | API (integration / snapshot) |
| PRE-987 | Multiple attachments are shown and download is not working | Attachments rendering & download | UI (E2E) + API |

---

## 4. Test Cases to Create (generated from past incidents)

High-level tests (title + steps). These detect the historical issues earlier. Implement as unit, component and E2E tests as appropriate.

| Bug ID | Test Title | Steps (high-level) |
|---|---|---|
| PRE-1956 | Scheduling grid: Visits column visible for future date ranges | 1) Login and open Scheduling grid. 2) Set date range start to two weeks ahead. 3) Mock API to return 0 appointments. 4) Assert "Visits area" column is present and shows "No visits" placeholder. |
| PRE-1920 | Scheduling grid: Visits column visible for one-day range | 1) Open Scheduling grid. 2) Set date range to single day. 3) Mock API to return 0 appointments. 4) Assert column present with placeholder; repeat with 1 appointment to assert data rendering. |
| PRE-1919 | Scheduling: 1-day range regression test | 1) Add as regression: mock empty and non-empty datasets and assert column presence and content. |
| PRE-957 | Quantity validation: disallow decimals | 1) Unit-test validator with 1 (pass), 1.5 (fail), "abc" (fail); assert correct error codes/messages. 2) API test asserting server rejects decimals. |
| PRE-1104 | Field validation: distinct error messages per failure | 1) Enter inputs: letters, special chars, decimal, empty. 2) Assert each produces a specific, non-generic field-level message. |
| PRE-1103 | Prevent saving feedback quantity = 0 | 1) Enter 0 in feedback form and attempt save. 2) Assert client blocks and/or server returns 4xx. 3) Ensure ECC does not show 0 after sync. |
| PRE-992 | End-to-end RCH → ECC status propagation | 1) Trigger Cancel/NoAccess in RCH. 2) Poll ECC until status updates (timeout). 3) Fail if no update. 4) Assert correlation IDs/payload fields. |
| PRE-1346 | Workflow transition and UI refresh after NCT/QA review | 1) Move work order to NCT Review; approve as QA Manager. 2) Assert backend state changes and UI reflects new state via push or poll. |
| PRE-1220 | LGSR PDF generation contains expected fields and units | 1) Generate PDF for canonical payload. 2) Extract text and assert presence of units (millibars/kW) and question text. |
| PRE-987 | Attachments list dedupe and download verification | 1) Mock attachments API to return duplicates. 2) Assert UI renders unique items only. 3) Download each and assert HTTP 200 + correct Content-Type. |

---

## 5. Risk-Based Prioritization Table

| Module | Risk Score (1–5) | Recommended Action |
|---|---:|---|
| Scheduling / Calendar UI | 5 | Add component unit tests + one E2E for date-range variants; show "No data" placeholders; quick UX patch to always show column. |
| FSM input validation | 5 | Implement shared validation library; add unit tests, server-side validation, and UI E2E checks. |
| Integration / Sync (RCH→ECC) | 4 | Add consumer-driven contract tests (Pact), integration smoke test and synthetic monitoring. |
| FSM workflow / state refresh | 4 | Add end-to-end workflow tests and UI subscription/polling tests; instrument workflow transitions. |
| Attachments rendering & download | 3 | Add API and UI dedupe tests; add download E2E test asserting response headers and content. |
| LGSR PDF generation | 3 | Add PDF snapshot tests and template binding unit tests. |

Recommended execution order: Focus on FSM validation and Scheduling UI first (highest ROI), then integration/contracts and workflow tests.

---

## 6. Charts & Visuals

### Bug Count by Module (text bar)
- Scheduling UI: ███ (3)
- FSM validation: ███ (3)
- Integration/Sync: █ (1)
- Workflow: █ (1)
- Attachments: █ (1)
- PDF generation: █ (1)

### Bug Split by Category (FE, BE, Integration, Other)
- FE (UI, validation): 6 (Scheduling + FSM validation + Attachments)
- BE (PDF, Workflow): 2
- Integration (RCH→ECC): 1
- Other: 1

### Bug Count by Priority & Status
- Priority: Medium (10)
- Status: Closed/Done (10)
