# Resource Levelling Notes — Realtime Quiz

Resource calendar: Mon–Fri, 8 h/day, Week 1 starts **Mon 28 Sep 2026**. Students `S1`–`S4` allocated at 100 %; Lecturer (`PM`) at 10 % (oversight capacity; owns `A01`, `A02`, `A22` coordination).

## 1. Over-Allocations Found & Resolved

Compare [histogram-before.png](histogram-before.png) (3 over-allocated windows totaling 13 resource-days at 200 %) with [histogram-after.png](histogram-after.png) (0 over-allocated days).

| # | Over-allocation | Window | Option chosen | Duration change | Float change | End date impact |
| :---: | :--- | :--- | :--- | :---: | :---: | :--- |
| 1 | **S1** (`A05` Auth/JWT + `A08` Session design + `A09` SessionRegistry) | d18–d25 (22 Oct – 2 Nov, 8 d) | Reassign `A05` to **S3** (free on d18–d28 before `A11` starts on d29) | `A05`: `8 d → 10 d` *(Spring Security ramp-up)* | `11 d → 9 d` | **None** (30 Dec 2026) |
| 2 | **S3** (`A11` WS STOMP client + `A14` Student play page via `FS-2`) | d35–d36 (16–17 Nov, 2 d) | Delay `A14` by 2 d inside its free float (`d35 → d37`, removing effective overlap) | None (`7 d`) | `3 d → 1 d` | **None** (30 Dec 2026) |
| 3 | **S4** (`A13` Host console + `A16` Results & export) | d40–d42 (23–25 Nov, 3 d) | Reassign `A16` to **S2** (free on d40–d43 right after `A15` finishes on d40) | None (`3 d`) | `2 d → 2 d` | **None** (30 Dec 2026) |

- **Result**: All student workloads stay at ≤ 100 % across all 68 working days. Project finish date remains **Wed 30 Dec 2026** (day 68, inside Week 14: 28 Dec – 1 Jan 2027).

## 2. CPM Cross-Check (Task 3 vs. Gantt Schedule)

| Check | Task 3 (`cpm-table.csv`) | Task 4 (`gantt.md` / `gantt.png`) | Difference explained |
| :--- | :---: | :---: | :--- |
| Pre-pilot finish (`A21`) | Day 60 (`Fri 18 Dec 2026`) | `Fri 18 Dec 2026` | **0 d** — exact match (no institute holidays subtracted in baseline calendar) |
| Reserve (`FS+5`) | Days 60–65 (`21–25 Dec 2026`) | `21–25 Dec 2026` | **0 d** — exact match |
| Pilot (`A22`, 3 d) | Days 65–68 (`28–30 Dec 2026`) | `28–30 Dec 2026` | **0 d** — exact match |
| `A05` duration | `8 d` (`S1`, unlevelled) | `10 d` (`S3`, levelled) | Intentional +2 d learning-curve adjustment recorded in row #1 above |
| Critical path | `A01-A02-A03-A04-A08-A09-A10-A11-A13-A17-A19-A21-A22` | Same | **Exact match** |

> **Tool note:** ProjectLibre was not installed on the build machine, so Task 4 uses the lab's Mermaid Gantt fallback ([gantt.md](gantt.md)) paired with Java-rendered PNG charts ([gantt.png](gantt.png), [histogram-before.png](histogram-before.png), [histogram-after.png](histogram-after.png)). No hand-typed start/finish constraints were used to mask negative slack.
