# Gantt Chart — Realtime Quiz (Baseline v1.0)

> **Tool note:** ProjectLibre was not installed in this environment, so this Mermaid Gantt chart is provided as the specified fallback (`schedule.pod` substitute), accompanied by rendered PNG images ([gantt.png](gantt.png), [histogram-before.png](histogram-before.png), [histogram-after.png](histogram-after.png)).

```mermaid
gantt
  title Realtime Quiz · Baseline v1.0 (28 Sep – 30 Dec 2026)
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  excludes weekends

  section 1 Plan
  A01 Charter (PM)                :crit, a01, 2026-09-28, 4d
  A02 WBS and baseline plan (PM)  :crit, a02, after a01, 5d
  M1 Plan approved                :milestone, m1, 2026-10-09, 0d

  section 2 Build
  A03 Repo, CI & Docker (S2)      :crit, a03, after a02, 3d
  A04 DB schema & Flyway (S1)     :crit, a04, after a03, 6d
  A20 Staging VPS & TLS (S2)      :a20, after a03, 3d
  A05 Auth & JWT (S3, lev. 10d)   :a05, after a04, 10d
  A06 Quiz REST API (S2)          :a06, after a04, 6d
  A07 Quiz editor pages (S4)      :a07, 2026-10-27, 5d
  A08 Session state machine (S1)  :crit, a08, after a04, 3d
  A09 SessionRegistry (S1)        :crit, a09, after a08, 5d
  A10 Open/close & timer (S1)     :crit, a10, after a09, 7d
  A11 WS STOMP client (S3)        :crit, a11, 2026-11-06, 8d
  A12 Scoring engine (S2)         :a12, after a10, 4d
  A13 Host console (S4)           :crit, a13, after a11, 8d
  A14 Student play page (S3 lev.) :a14, 2026-11-18, 7d
  A15 Leaderboard broadcast (S2)  :a15, after a12, 3d
  A16 Results & CSV/PDF (S2 lev.) :a16, after a15, 3d
  M2 MVP end-to-end               :milestone, m2, 2026-11-27, 0d

  section 3 Verify and pilot
  A17 E2E tests (S2+team)         :crit, a17, after a13, 5d
  A18 User guide & runbook (S4)   :a18, 2026-12-01, 4d
  A19 Load test & harden (S1+S2)  :crit, a19, after a17, 7d
  A21 Prod deploy on VPS (S2)     :crit, a21, after a19, 3d
  M3 Ready for pilot              :milestone, m3, 2026-12-18, 0d
  Reserve 5 d (visible buffer)    :res, after a21, 5d
  A22 Pilot 50 students (PM+team) :crit, a22, after res, 3d
  M4 Pilot done                   :milestone, m4, 2026-12-30, 0d
```

## Notes

- **Critical path (`crit`)**: `A01 → A02 → A03 → A04 → A08 → A09 → A10 (SS+3) → A11 → A13 → A17 → A19 → A21 (FS+5 reserve) → A22`.
- **Levelled dates reflected**: `A05` (reassigned to S3, `8 d -> 10 d`, 22 Oct–4 Nov), `A14` (delayed inside 3 d float to 18 Nov), and `A16` (reassigned to S2, 23–25 Nov) match [levelling-notes.md](levelling-notes.md).
- **Pilot window**: Mon 28 Dec – Wed 30 Dec 2026 (week 14, inside 28 Dec – 1 Jan 2027), protected by the 5-day visible reserve (`21–25 Dec 2026`).
