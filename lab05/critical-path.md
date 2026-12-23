# Critical Path Analysis — Realtime Quiz

Computed from [activity-list.csv](activity-list.csv) and [estimates.csv](estimates.csv) using the working-day convention (`day 0` = start of Mon 28 Sep 2026; `EF = ES + duration`).

## 1. All Paths from Start to End

| Path (Start … End) | Length (incl. 5 d reserve) | Pre-pilot finish | Note |
| :--- | :---: | :---: | :--- |
| `A01-A02-A03-A04-A08-A09-A10-A11-A13-A17-A19-A21-A22` | **68 d** | 60 d | **Critical (`TF = 0`)** |
| `A01-A02-A03-A04-A08-A09-A10-A12-A15-A16-A17-A19-A21-A22` | **66 d** | 58 d | Near-critical (`TF = 2 d`) |
| `A01-A02-A03-A04-A08-A09-A10-A11-A14-A17-A19-A21-A22` | **65 d** | 57 d | Near-critical (`TF = 3 d`) |
| `A01-A02-A03-A04-A08-A09-A10-A11-A13-A17-A18-A21-A22` | 61 d | 53 d | `TF = 7 d` |
| `A01-A02-A03-A04-A08-A09-A10-A12-A15-A16-A17-A18-A21-A22` | 59 d | 51 d | `TF = 9 d` |
| `A01-A02-A03-A04-A08-A09-A10-A11-A14-A17-A18-A21-A22` | 58 d | 50 d | `TF = 10 d` |
| `A01-A02-A03-A04-A05-A13-A17-A19-A21-A22` | 57 d | 49 d | `TF = 11 d` |
| `A01-A02-A03-A04-A05-A13-A17-A18-A21-A22` | 50 d | 42 d | `TF = 18 d` |
| `A01-A02-A03-A04-A06-A07-A17-A19-A21-A22` | 49 d | 41 d | `TF = 19 d` |
| `A01-A02-A03-A04-A06-A07-A17-A18-A21-A22` | 42 d | 34 d | `TF = 26 d` |
| `A01-A02-A03-A20-A21-A22` | 26 d | 18 d | `TF = 42 d` |

- **Critical path**: `A01 → A02 → A03 → A04 → A08 → A09 → A10 (SS+3) → A11 → A13 → A17 → A19 → A21 (FS+5 reserve) → A22`
- **Project duration (rounded CPM durations)**:
  - Pre-pilot work (`A01`–`A21`): **60 working days** (finishes **Fri 18 Dec 2026**)
  - Visible schedule reserve (`FS+5` before `A22`): **days 60–65** (Mon 21 Dec – Fri 25 Dec 2026)
  - Pilot (`A22`, 3 d): **days 65–68** (Mon 28 Dec – Wed 30 Dec 2026, inside week 14)
- **Near-critical paths (within 3 days)**:
  - Scoring/export branch (`A12-A15-A16`): **66 d** (`TF = 2 d`)
  - Student play page branch (`A14` via `FS-2`): **65 d** (`TF = 3 d`)
- **Note on `A10` (`SS+3` link)**: Because `A11` starts 3 days after `A10` starts (`ES = 26 + 3 = 29`), only the fixed 3-day `SS+3` lag from `A10` drives the critical path to `A11`. However, `A10`'s own `LF` is constrained by `A12` (`LS = 35`) and `A11` (`LS = 29` → `29 - 3 + 7 = 33`), so `A10` still has `TF = 0` and stays marked critical.

## 2. PERT Variance and Completion Probability

### Sum of Variances Along the Critical Path

| Activity | O | M | P | E (d) | sigma (d) | var | Contribution to path mean |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| A01 Charter | 3 | 4 | 5 | 4.00 | 0.33 | 0.11 | 4.00 |
| A02 WBS & plan | 4 | 5 | 8 | 5.33 | 0.67 | 0.44 | 5.33 |
| A03 Repo & CI | 2 | 3 | 5 | 3.17 | 0.50 | 0.25 | 3.17 |
| A04 DB schema | 4 | 6 | 10 | 6.33 | 1.00 | 1.00 | 6.33 |
| A08 Session design | 2 | 3 | 5 | 3.17 | 0.50 | 0.25 | 3.17 |
| A09 SessionRegistry | 4 | 5 | 8 | 5.33 | 0.67 | 0.44 | 5.33 |
| A10 → A11 (`SS+3`) | — | — | — | — | — | — *(fixed 3 d lag)* | 3.00 |
| A11 WS STOMP client | 5 | 8 | 13 | 8.33 | 1.33 | 1.78 | 8.33 |
| A13 Host console | 5 | 8 | 12 | 8.17 | 1.17 | 1.36 | 8.17 |
| A17 E2E tests | 4 | 5 | 8 | 5.33 | 0.67 | 0.44 | 5.33 |
| A19 Load test & harden | 4 | 6 | 12 | 6.67 | 1.33 | 1.78 | 6.67 |
| A21 Prod deploy | 2 | 3 | 6 | 3.33 | 0.67 | 0.44 | 3.33 |
| A22 Pilot | 2 | 3 | 5 | 3.17 | 0.50 | 0.25 | 3.17 |
| **Total (excl. 5 d reserve)** | | | | | | **8.56** | **65.33 d** |

- **Path standard deviation**: $\sigma_{\text{path}} = \sqrt{8.56} = \mathbf{2.93\text{ d}}$
  *(Conservative sensitivity check if `A10`'s variance `1.36` is included: $\text{var} = 9.92$, $\sigma = 3.15\text{ d}$.)*
- **Rounding observation**: Rounded integer CPM durations sum to `63.00 d` (excl. 5 d reserve), whereas unrounded PERT means sum to **`65.33 d`** — a `+2.33 d` right-skew difference because 10 of 12 critical activities have `P - M > M - O`. The 5-day visible reserve explicitly absorbs this skew rather than hiding padding inside individual estimates.

### Probability Calculations

1. **All work including pilot (`A22`) finishes by end of week 14 (day 70, Fri 1 Jan 2027)** — evaluated against unrounded work duration `E_work = 65.33 d` (no reserve counted twice):
   $$Z_{70} = \frac{70 - 65.33}{2.93} = \frac{4.67}{2.93} = +1.59 \implies P(T \le 70) \approx \mathbf{94.4\,\%}$$

2. **Pre-pilot work (`A01`–`A21`) finishes by day 65 (Mon 28 Dec 2026, latest day pilot can start)**:
   - `E_prepilot = 65.33 - 3.17 = 62.17 d`
   $$Z_{65} = \frac{65 - 62.17}{2.93} = \frac{2.83}{2.93} = +0.97 \implies P(T_{\text{pre-pilot}} \le 65) \approx \mathbf{83.4\,\%}$$

## 3. Schedule Feasibility Note

Pre-pilot rounded duration is **60 d ≤ 65 d**, so the pilot starts on **day 65 (Mon 28 Dec 2026)** and finishes on **day 68 (Wed 30 Dec 2026)** with a 5-day visible reserve. No silent estimate changes are needed. If future slips push pre-pilot work past day 60, the top variance risks to monitor and potentially shorten first are `A11` (`var = 1.78`), `A19` (`var = 1.78`), and `A10` (`var = 1.36`).
