# Sprint Plan — Realtime Quiz (Hybrid Life Cycle)

Maps all 22 activities from [activity-list.csv](activity-list.csv) onto 2-week Scrum sprints inside the 14-week calendar (Week 1 starts **Mon 28 Sep 2026**). Every build activity (`A03`–`A16`) appears **exactly once**.

## 1. Capacity Assumptions

- **Team capacity per 2-week sprint**: `4 students × 10 working days × 4 h/day = 160 h`
- **Focus factor**: `75 %` → `120 effective h/sprint`
- **Effort per story point**: `5 h/point` → **`24 story points / sprint`** (planning ceiling)
- **Observed velocity range (similar teams)**: **`20–25 points / sprint`**

## 2. Sprint Mapping Table

| Sprint | Weeks & Dates | Goal | Activities (ES-compliant) | Story Points | Capacity Check (vs. 24 pts) |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **Sprint 0** | W1–W2 (`28 Sep – 9 Oct`) | Charter, WBS, schedule baseline v1.0 (`M1`), architecture spike | `A01`, `A02` *(plan)* | 0 *(non-MVP setup)* | Predictive inception |
| **Sprint 1** | W3–W4 (`12 Oct – 23 Oct`) | CI green, DB schema ready, staging VPS up, session state machine designed | `A03`, `A04`, `A20`, `A08` | **22** | 22 ≤ 24 pts (OK) |
| **Sprint 2** | W5–W6 (`26 Oct – 6 Nov`) | Auth/JWT, Quiz CRUD API + editor UI, SessionRegistry join by code | `A05`, `A06`, `A07`, `A09` | **26** | **+2 pts over cap** (`A05` floats `9 d`; move Auth polish to S3 if needed) |
| **Sprint 3** | W7–W8 (`9 Nov – 20 Nov`) | Authoritative timer, WebSocket STOMP client library, scoring engine | `A10`, `A11`, `A12` | **24** | 24 ≤ 24 pts (OK) |
| **Sprint 4** | W9–W10 (`23 Nov – 4 Dec`) | Host console, student play page, leaderboard, CSV/PDF export (`M2` MVP) | `A13`, `A14`, `A15`, `A16` | **28** | **+4 pts over cap** (move `A16` export / `Should` stories to S5 if velocity ≤ 24) |
| **Sprint 5** | W11–W12 (`7 Dec – 18 Dec`) | E2E tests, user guide & runbook, load test (100 clients), prod deploy (`M3`) | `A17`, `A18`, `A19`, `A21` | **20** | 20 ≤ 24 pts (OK; absorbs +4 pts overflow from S4) |
| **Pilot Fortnight** | W13–W14 (`21 Dec – 1 Jan`) | 5-day visible reserve (`21–25 Dec`) + 50-student live pilot (`28–30 Dec`, `M4`) | Reserve (`FS+5`), `A22` | 0 *(release/pilot)* | Protected buffer + live pilot |
| **Total (S1–S5)** | | | **All 14 build + 4 verify activities** | **120** | Average **24.0 pts/sprint** |

### Network Consistency Check (ES ≤ Sprint Start)

- `A03` (`ES=9`, W2/W3), `A04` (`ES=12`, W3), `A20` (`ES=12`, W3), `A08` (`ES=18`, W4) → all start inside S1 (`d10–d19`).
- `A05` (`ES=18`, W4/W5), `A06` (`ES=18`), `A07` (`ES=21`, W5), `A09` (`ES=21`, W5) → respect `A04`/`A06` predecessors.
- `A10` (`ES=26`, W6), `A11` (`ES=29`, W6/W7), `A12` (`ES=33`, W7) → core real-time work executes in S3.
- `A13` (`ES=37`, W8), `A14` (`ES=37` levelled), `A15` (`ES=37`), `A16` (`ES=40`, W9) → complete MVP UI & export before hardening.
- `A17` (`ES=45`, W10), `A18` (`ES=46`), `A19` (`ES=50`, W11), `A21` (`ES=57`, W12) → finish by `Fri 18 Dec 2026`.

## 3. Release Forecast (Range: Velocity 20 to 25 pts/sprint)

- **At velocity 20 pts/sprint**: `120 / 20 = 6.0 sprints` → completes at end of **Week 14** (no margin before pilot).
- **At velocity 25 pts/sprint**: `120 / 25 = 4.8 → 5 sprints` → completes at end of **Week 12** (`Fri 18 Dec 2026`, leaving Week 13 as reserve).
- **Forecast range**: **5 to 6 sprints (Weeks 12 to 14)**.
- **Does the Week 10 MVP milestone (`M2`) hold?** It holds **only if** the team hits `≥ 24 pts/sprint` across S1–S4 **or** defers lower-priority `Should/Could` stories (such as PDF Khmer formatting or `A16` export polish) into Sprint 5. If velocity drops to `20 pts/sprint`, Week 10 cannot contain all 120 points and requires scope triage at the end of Sprint 2.
