# Schedule Variance Report

- **Status date:** Fri 20 Nov 2026 (end of Week 8 = day 40)
- **Baseline:** v1.0 ([baseline.csv](baseline.csv), locked at M1, untouched)

## 1. Activity Variance Table

| id | Activity | Baseline finish | Actual / Forecast finish | Variance (d) | Status | Cause |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- |
| A05 | Auth & JWT (S3, lev. 10 d) | 2026-11-04 | 2026-11-02 (actual) | **+2** | done | Reused Spring Security starter config |
| A10 | Open/close & server timer | 2026-11-11 | 2026-11-17 (actual) | **-4** | done | Server-side timer race conditions |
| A11 | WS STOMP client library | 2026-11-17 | 2026-11-20 (forecast) | **-3** | active | S3 ill for 3 days in week 8 |
| A12 | Scoring calculation engine | 2026-11-17 | 2026-11-24 (forecast) | **-4** | active | Pushed by A10 late finish (`FS+0`) |
| A13 | Host console page | 2026-11-27 | 2026-12-03 (forecast) | **-3** | forecast | Waits on A11 (`max(A05, A11) = d40`) |
| A14 | Student play page (lev.) | 2026-11-26 | 2026-12-02 (forecast) | **-3** | forecast | Pushed by A11 late finish |
| A15 | Leaderboard broadcast | 2026-11-20 | 2026-11-27 (forecast) | **-4** | forecast | Pushed by A12 |
| A16 | Results & CSV/PDF export | 2026-11-25 | 2026-12-02 (forecast) | **-4** | forecast | Pushed by A15 (consumed 2 d float + 2 d slip) |
| A17 | E2E tests | 2026-12-04 | 2026-12-10 (forecast) | **-3** | forecast | Merge point: `max(A07, A13, A14, A16) = d48` |
| A18 | User guide & runbook | 2026-12-04 | 2026-12-10 (forecast) | **-3** | forecast | `FF+0` with A17 |
| A19 | Load test & harden | 2026-12-15 | 2026-12-21 (forecast) | **-3** | forecast | Pushed by A17 |
| A21 | Prod deploy on VPS | 2026-12-18 | 2026-12-24 (forecast) | **-3** | forecast | Pushed by A19 |
| A22 | Pilot (50 students) | 2026-12-30 | 2026-12-30 (forecast) | **0** | forecast | **Absorbed by 5-day visible reserve** |

*Sign convention: `+` = ahead of baseline, `-` = behind baseline.*

## 2. Net Impact at Merge Points & Reserve Status

- **Overlapping slips do not add:** `A10` slipped `-4 d` and `A11` slipped `-3 d`, but they run partly in parallel:
  - Branch `A10 → A12 → A15 → A16` finished at day `47` (used `2 d` float, pushed `A17` by only `+2 d`).
  - Branch `A11 → A13` finished at day **`48`**, controlling the `A17` merge point.
  - `A05` finishing `+2 d` early did not recover any critical-path time because `A13` waited for `A11`.
- **Critical path forecast (pre-pilot):** **`63 d`** (baseline `60 d`, net **`-3 d` variance**).
- **Reserve status:** `5 d` total → **`3 d` consumed**, **`2 d` remaining**.
- **Pilot (`A22`) forecast:** **Holds** (`Mon 28 Dec – Wed 30 Dec 2026`, inside Week 14).

## 3. Updated Completion Probability (PERT)

Using the Task 3 path standard deviation (`sigma = 2.93 d`) and shifting the unrounded work mean by the net `+3.00 d` slip (`E_work = 65.33 + 3.00 = 68.33 d`, `E_prepilot = 62.17 + 3.00 = 65.17 d`):

- **All work incl. pilot by day 70 (Fri 1 Jan 2027):**
  $$Z_{70} = \frac{70 - 68.33}{2.93} = +0.57 \implies P \approx \mathbf{71.6\,\%} \quad (\text{down from } 94.4\,\%)$$
- **Pre-pilot work by day 65 (Mon 28 Dec 2026):**
  $$Z_{65} = \frac{65 - 65.17}{2.93} = -0.06 \implies P \approx \mathbf{47.6\,\%} \quad (\text{down from } 83.4\,\%)$$

## 4. Escalation & Proposal

Because the variance on the critical path (`-3 d`) exceeds the **2-day control threshold** in [schedule-management-plan.md](schedule-management-plan.md), this report is escalated to the Sponsor.

| Option | Action | Effect |
| :--- | :--- | :--- |
| **A (Recommended)** | **Use 3 d of reserve + fast-track `A14` (restore `FS-2`) & trim non-critical media stories from `A19` load-test scope** | Recovers `2 d` of buffer (4 d reserve left); raises `P(by day 70)` back above `88 %`; zero extra cash cost |
| B | Consume 3 d of reserve with no scope/link change | Pilot still lands 28–30 Dec, but only 2 d buffer remains (`P ≈ 71.6 %`) |
| C | Re-baseline pilot to Week 15 | Violates locked Week 14 course deadline; requires formal sponsor CR |
| D | Paid evening crash sessions on `A19` | Saves up to 3 d but costs extra tutor hours (`60 h`) |

- **Decision needed by:** **Mon 23 Nov 2026** (start of Week 9), approved by **Dr. Alex Vance (PM)** and **Head of IT (Sponsor)**.
- **Note:** `baseline.csv` was **not** modified; any approved re-baseline will be versioned separately as `v1.1` through integrated change control.
