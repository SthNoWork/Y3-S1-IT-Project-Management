# Lab-05 · Activity List, Network Diagram, Critical Path and Gantt Chart

Complete schedule package for the **Realtime Quiz** project (14 weeks, Mon 28 Sep 2026 – Fri 1 Jan 2027, 70 working days). Pre-pilot work completes in **60 working days** (`Fri 18 Dec 2026`); a **5-day visible reserve** (`21–25 Dec 2026`) protects the **50-student pilot** on **Mon 28 Dec – Wed 30 Dec 2026** (Week 14). Total team effort: **1,208 hours**.

## Deliverables

| File | Description |
| :--- | :--- |
| [activity-list.csv](activity-list.csv) | 22 verb-phrase activities (`A01`–`A22`) covering all 16 WBS work packages with `FS`, `SS+3`, `FF+0`, `FS-2`, `FS+5` reserve, and external `VPS` markers. |
| [milestones.csv](milestones.csv) | Four measurable milestones (`M1`–`M4`) with observable exit criteria and target weeks. |
| [check.py](check.py) | Self-check script verifying activity count, unique start/end, valid predecessors, and acyclicity. |
| [estimates.csv](estimates.csv) | Three-point PERT estimates (`O`, `M`, `P`) with live spreadsheet formulas for `E`, `sigma`, `var`, `duration_days`, `effort_h`, and `TOTAL`. |
| [network.md](network.md) | Mermaid AON precedence network diagram highlighting the critical path and all non-FS links/lags. |
| [cpm-table.csv](cpm-table.csv) | Forward/backward pass results (`ES`, `EF`, `LS`, `LF`, `TF`, `FF`, `critical`) for all 22 activities. |
| [critical-path.md](critical-path.md) | All 11 paths from Start to End, critical & near-critical paths, PERT variance sum, and `Z` probabilities for day 70 (`94.4 %`) and day 65 (`83.4 %`). |
| [gantt.md](gantt.md) | Mermaid Gantt chart fallback (ProjectLibre not installed on host) with milestones, critical path, reserve bar, and levelled dates. |
| [gantt.png](gantt.png) | Rendered PNG Gantt chart showing Weeks 1–14, critical path in red, reserve in amber, and Week 14 pilot window. |
| [histogram-before.png](histogram-before.png) | Resource allocation histogram before levelling highlighting S1, S3, and S4 over-allocations (>100 %). |
| [histogram-after.png](histogram-after.png) | Resource allocation histogram after levelling confirming 0 over-allocated days. |
| [levelling-notes.md](levelling-notes.md) | Table of all 3 levelling decisions (float used, end-date impact) and Task 3 vs. Task 4 CPM cross-check. |
| [sprint-plan.md](sprint-plan.md) | Hybrid sprint mapping (Sprint 0–5 + pilot fortnight) totaling 120 story points with capacity checks and 20–25 pt velocity forecast. |
| [burnup.md](burnup.md) | Mermaid `xychart-beta` release burnup (S0–S6) with average velocity (`22.0`), remaining work (`25 pts`), and descoping decision. |
| [baseline.csv](baseline.csv) | Locked schedule baseline v1.0 dates (untouched by the simulated slip). |
| [variance-report.md](variance-report.md) | Variance report as of Fri 20 Nov 2026 (`A10 -4 d`, `A05 +2 d`, `A11 -3 d`), merge-point impact, updated `Z` probability, and dated proposal. |
| [schedule-management-plan.md](schedule-management-plan.md) | 8-section schedule management plan covering method, tools, calendar, estimating, reserve, thresholds, cadence, and baseline change control. |
| [challenge/compression.csv](challenge/compression.csv) | Extra credit: crash slopes (`formula`), max savings, and fast-track candidates for critical activities. |
| [challenge/monte-carlo.csv](challenge/monte-carlo.csv) | Extra credit: 10-run triangular-distribution simulation vs. day 60 target and PERT comparison. |
| [challenge/memo.md](challenge/memo.md) | Extra credit: one-page sponsor memo with 3 costed options, step-by-step compression table, risks, and recommendation. |

## Inputs Reused

| Input | Source / Version | Facts Reused |
| :--- | :--- | :--- |
| `lab01/project-charter.md` | Lab-01 `v1.0` | Sponsor (Head of IT), PM (Dr. Alex Vance), 4 student developers, 14-week target window, 50-student pilot |
| `lab03/tailoring-decision-record.md` | Lab-03 `v0.1` | Hybrid life cycle model with predictive stage gates and 2-week Scrum sprints |
| `lab03/scrum-setup.md` | Lab-03 `v0.1` | Team roles, 2-week sprint cadence, DoR/DoD guardrails |
| Lab-04 WBS recap (brief) | `lab04/wbs.csv v1.1` *(note: Lab-04 folder not committed in this branch; 16 work packages from Lab-05 brief used)* | Work packages `1.1.1`–`1.6.3`, 120 story-point MVP backlog, velocity 20–25 pts/sprint |

## Change Log

| Date | Version | Summary |
| :--- | :---: | :--- |
| 2026-10-08 | `v1.0` | Schedule baseline v1.0 added; MVP milestone placed at week 10; visible reserve of 5 working days placed before the week 14 pilot; Task 1–5 and Challenge artifacts created. |
