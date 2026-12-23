# Release Burnup (Status: End of Sprint 5)

```mermaid
xychart-beta
  title "Realtime Quiz MVP: scope vs done (story points)"
  x-axis [S0, S1, S2, S3, S4, S5, S6]
  y-axis "Story points" 0 --> 150
  line [120, 120, 125, 125, 135, 135, 135]
  line [0, 21, 44, 63, 88, 110, 132]
```

*Upper line: cumulative scope (120 at S0, +5 in S2 = 125, +10 in S4 = 135). Lower line: cumulative story points done (`S1: 21`, `S2: 23`, `S3: 19`, `S4: 25`, `S5: 22`; `S6` projected at `110 + 22 = 132`).*

## Velocity & Forecast Calculation

- **Average velocity (S1–S5)**: `(21 + 23 + 19 + 25 + 22) / 5 = 110 / 5 =` **`22.0 pts / sprint`**
- **Remaining scope after S5**: `135 - 110 =` **`25 pts`**
- **Sprints still needed at average velocity**: `25 / 22.0 =` **`1.14 → 2 sprints`**
- **Projected cumulative done at end of S6**: `110 + 22 =` **`132 / 135 pts`** (at low velocity `20 pts/sprint`: `110 + 20 = 130 / 135 pts`)
- **Fits before the pilot (only S6 = Weeks 13–14 remains)?** **No** — 25 remaining points exceed one sprint of average velocity (`22 pts`) by **3 points** (and exceed the conservative `20 pts/sprint` velocity by **5 points**).

## Descoping Decision

To hold the **Week 14 pilot** without slipping the release date:
- Move **at least 3 story points** (recommended: **5 story points** to protect against a `20 pt` sprint) of non-critical `"Could"` backlog items (e.g., secondary chart theme, optional PDF styling polish) out of the pilot release and back into the post-pilot backlog.
- This reduces the pilot scope target from **135 → 130 points**, allowing Sprint 6 to finish cleanly before the pilot session.
