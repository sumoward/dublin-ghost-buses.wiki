# Data Guide

How to verify the archive's headline figures yourself. Clone the repository,
open the workbooks named below, and recompute — every number on
[[Key-Findings]] should fall out. Terms in [[Glossary]]; provenance in
[[FOI-Requests]]; full tables in the Master Collated Dossier §4
(`00_Master_Dossier_and_Drafts/`).

```bash
git clone https://github.com/sumoward/dublin-ghost-buses
```

`MANIFEST.md` (repo root) lists every file with its size and SHA-256 hash, so
you can confirm your copy matches the published one. Note: FOI-released
workbooks are reproduced as released; where the NTA's own tab names or labels
are wrong (e.g. the Route 14 lost-km tab is named "Route 15"), that is noted
in the dossier rather than silently fixed.

## 1. Route 14 lost kilometres (the 6.49% figure)

**File:** `02_NTA_Performance_and_Runtime_Data/Record 1 - Route 14 Lost KMs
P1-13 2025.xlsx` (FOI 2026-0030).

Each row is one 4-week reporting period (P1–P13) with planned km, operated km,
cancelled km, and the split between *deductible* cancellations (operator's
fault) and *non-deductible* cancellations (excused). Check:

- Sum planned km: **1,170,297.63**; operated: **1,094,312.43**; cancelled:
  **75,985.20**.
- Actual lost % = 75,985.20 / 1,170,297.63 = **6.49%**.
- Non-deductible total **25,435.71 km** = 33.47% of cancellations; deductible
  lost % = (75,985.20 − 25,435.71) / 1,170,297.63 = **4.32%** — the figure
  published in NTA reliability reports.
- Per period: actual lost % exceeds the 2.0% standard in all 13 periods
  (2.71% P1 … 9.32% P10); deductible exceeds it in 12 of 13; excused share
  rises to 60.3% in P13.

Cross-check the published percentages against the NTA Reliability Report PDFs
in the same folder — they show the deductible figure only.

## 2. Excess Wait Time (EWT)

**Files:** `Record 2 - Route 14 EWT P1-9 2025.xlsx` plus the P1–P9
performance workbooks and NTA punctuality/reliability PDFs in
`02_NTA_Performance_and_Runtime_Data/`.

Target: **1.40 minutes**. Route 14 failed in 27 of 29 periods (P7 2023–P9
2025), passing only P4 2024 (1.36) and P1 2025 (1.05), peaking at 2.42 in
P7 2025. Q4 2025 EWT was withheld under s.30(1)(a) — see [[FOI-Requests]].
The same PDFs give Route 74 punctuality (failed 80% standard in 19/19 periods)
and Route 116 (failed 18/26). Longitudinal table: dossier §4.2.

## 3. Runtime creep

**File:** `02_NTA_Performance_and_Runtime_Data/Running Times Export - Dublin
Bus high frequency routes February - 2023-2025.xlsx` (FOI 2026-0060).

For each route/direction and February (2023, 2024, 2025), AM peak
(07:00–09:30): planned (timetabled) running time and actual detected duration.
Compare 2023 → 2025:

- Every unchanged high-frequency route: planned +2% to +16% (Route 15
  +12.83 min/+16.4%; 39A +12.30; 27 +12.16; 16 +9.37; Route 14 Dundrum→Kilmore
  +7.58/+9.5%, Kilmore→Dundrum +5.97/+7.3%).
- Actual durations rose further (Route 14 +9.38 and +6.69 min). BusConnects E1
  (new route): 112.91 min actual vs 102.02 planned.

Caution: route changes (BusConnects) make some routes non-comparable; the
"unchanged" filter and per-route table are in dossier §4.3.

## 4. RTPI street audits

**Files:** `03_NTA_Quarterly_RTPI_Audits_2023-2025/` — 11 Tracsis workbooks,
Q1 2023–Q4 2025 (Q2 2024 absent; see [[FOI-Requests]]). Each observation row
classifies a bus at a stop-window as Correct / Incorrect / **Ghost** (arrived,
never on RTPI) / **No Show** (on RTPI, vanished), with error weights Ghost 0.5,
No Show 1.0, Incorrect 1.0.

Summing all 11 workbooks: **14,459 observations** — 14,031 Correct (97.04%),
83 Incorrect, 297 Ghost, 48 No Show. Route 14 subset: 646 observations
(630 Correct, 6 Incorrect, 9 Ghost, 1 No Show). Stop 2848 (Broadford Road,
Ballinteer): 134 observations in 2023–2024, none in 2025. Worked summary:
`03_RTPI_Audit_Summary_2023-2025/NTA_RTPI_11_Quarter_Audit_Analysis_2023-2025.md`;
dossier §4.4.

Sampling caution: audits observe selected stops/windows, not the whole
network; a 97% "Correct" rate in audits coexists with 6.49% cancelled km and
6,656 complaints — that tension is itself a finding (Inconsistency 3).

## 5. Complaints, survey and correspondence

- **6,656 ghost-bus cases:** FOI 2026-0076 Record 044, evidenced by the
  decision letter and schedule in `01_FOI_Decisions_and_Schedules/`. The
  51-record bundle is not yet in the repo (TODO, expires 17 April 2027).
- ***Left Waiting* survey:** `04_TD_Survey_and_Original_Google_Docs/Left
  Waiting Dublin - Rathdown Bus Survey - Shay Brennan TD (002).pdf`
  (852 respondents; methodology and 58 actions in the report itself).
- **Correspondence:** `05_Email_Correspondence_Archive/` — 32 threads (NTA FOI
  unit, Information Commissioner, TDs, Dublin Bus via TDs, school). Original
  campaign documents as PDFs in `04_.../`.
- **s.30(1)(a) statistics:** `FOI Requests 2024/2025 - Section 30(1)(a).xlsm`
  in `01_.../` (FOI 2026-0061): 5 uses / 598 requests 2023–2025 vs 3/43 in
  early 2026.

## 6. Caveats and known gaps

- Headline figures are campaign computations from released data; the raw
  workbooks are included so you can recompute before citing.
- Redactions (personal emails, staff mobiles, a payment IBAN, bundle
  credentials) are marked `[REDACTED]`; no documents were withheld.
- Missing: FOI 2026-0076 bundle records; Q2 2024 RTPI audit (in the 0076
  schedule, not yet in repo); Q4 2025 EWT; P1 2026 lost km from the NTA
  (Dublin Bus disclosed 2.4% via TDs).
- Licence: CC BY 4.0 unless a file states otherwise; attribute FOI records to
  the NTA release reference. Corrections welcome via GitHub issue or
  brian.g.ward@gmail.com.
