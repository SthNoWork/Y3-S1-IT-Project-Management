# Sponsor Memo — Moving Pilot to Week 12 (Day 60)

- **To:** Head of the IT Department (Sponsor)
- **From:** Dr. Alex Vance, PM (Realtime Quiz Team)
- **Date:** Mon 12 Oct 2026 (Week 3)
- **Decision needed by:** **Fri 16 Oct 2026**

## Recommendation

**Adopt Option 2 (Reduced-scope Open Day demo in Week 12; full 50-student pilot in Week 14).** Compressing the full-scope schedule by 8 working days (Option 1) costs **89 extra hours (890 USD at 10 USD/h)** — exceeding the project's **200 USD cash ceiling** — for only a **~60 % probability** of finishing by Fri 18 Dec 2026 (day 60). Running a 20-student core-quiz showcase at the Open Day and keeping the full 50-student pilot in Week 14 protects budget, quality, and schedule certainty.

## 1. Request Summary

Move the live pilot finish from **day 68 (Wed 30 Dec 2026, Week 14)** to **day 60 (Fri 18 Dec 2026, Week 12)** for the department Open Day — **8 working days earlier**, preserving the full 5-day visible reserve and identical scope.

## 2. Step-by-Step Compression Table (Option 1)

Source data: [compression.csv](compression.csv). Fast-tracking is applied first, then cheapest **shared** crash slopes (shortening both critical paths simultaneously after they tie at Step 1).

| Step | Technique | Activity / Link | Days saved | Extra h | Duration (incl. 5 d res.) | Critical path(s) after |
| :---: | :--- | :--- | :---: | :---: | :---: | :--- |
| 0 | Baseline | — | 0 d | 0 h | **68 d** | Path 1 (`A11 → A13`); Path 2 at 66 d |
| 1 | Fast-track | `A10 → A11` (`SS+3 → SS+1`) | 2 d | 0 h | **66 d** | **Path 1 & Path 2 tied (66 d)**; Path 3 at 63 d |
| 2 | Crash | `A09` (`5 → 3 d`, `12 h/d`, shared) | 2 d | 24 h | **64 d** | Path 1 & Path 2 tied (64 d); Path 3 at 61 d |
| 3 | Crash | `A04` (`6 → 4 d`, `15 h/d`, shared) | 2 d | 30 h | **62 d** | Path 1 & Path 2 tied (62 d); Path 3 at 59 d |
| 4 | Crash | `A08` (`3 → 2 d`, `15 h/d`, shared) | 1 d | 15 h | **61 d** | Path 1 & Path 2 tied (61 d); Path 3 at 58 d |
| 5 | Crash | `A19` (`7 → 6 d`, `20 h/d`, shared) | 1 d | 20 h | **60 d** | Path 1 & Path 2 tied (**60 d**); Path 3 at 57 d |
| **Total** | | | **8 d** | **89 h** | **60 d** | **Pilot: 16–18 Dec 2026 (Week 12)** |

- **Total extra cost (at 10 USD/h tutor rate):** `89 h × 10 USD =` **`890 USD`**.

## 3. Probability Check (Monte Carlo vs. PERT)

Source data: [monte-carlo.csv](monte-carlo.csv) — **10 runs** drawn from the triangular distribution `(O, M, P)` of the 11 sampled activities across Paths 1, 2, and 3 (`fixed = 24.33 d`, excl. 5 d reserve).

- **Monte Carlo (10 runs):** **`6 of 10` runs finish `≤ day 60` → `~60 %`** *(note: 10 runs give coarse 10 % step resolution; values are frozen as inputs).*
- **PERT check (compressed paths):**
  - Path 1: `E = 57.16 d`, `sigma = 2.93 d` → `Z = (60 - 57.16) / 2.93 = +0.97` → `83.4 %` (single path).
  - Path 2: `E = 57.50 d`, `sigma = 3.04 d` → `Z = (60 - 57.50) / 3.04 = +0.82` → `79.4 %` (single path).
  - **Combined (both parallel critical paths must finish):** `0.834 × 0.794 ≈` **`66 %`** — consistent with the **`~60 %`** Monte Carlo result (merge bias pulls probability well below either single path).

## 4. Three Options Compared

| Option | Extra Cost | P(by target) | Scope | Key Risks |
| :--- | :---: | :---: | :--- | :--- |
| **Option 1: Accept Week 12 full pilot (fast-track + crash)** | **890 USD** (`89 h`) | **~60 %** (MC) / `66 %` (PERT joint) | Full MVP (50 students) | Exceeds 200 USD budget ceiling; rework risk if STOMP contract changes during `A10–A11` (`SS+1`); burnout during evening load-test sessions |
| **Option 2: Reduced Open Day showcase (Week 12) + full pilot (Week 14)** *(Recommended)* | **0 USD** (`0 h`) | **>90 %** (demo) / **`94.4 %`** (W14 pilot) | 20 students, core quiz flow (defer PDF export & media) | Open Day sees fewer students and no export demo; full acceptance still verified in Week 14 |
| **Option 3: Keep Week 14 baseline** | **0 USD** (`0 h`) | **`94.4 %`** (by day 70) | Full MVP (50 students) | Misses the department Open Day showcase entirely |

## 5. Decision Requested

Please confirm **Option 1, 2, or 3** by **Fri 16 Oct 2026** so Sprint 1 planning (Week 3) locks the corresponding activity assignments and budget authorization.
