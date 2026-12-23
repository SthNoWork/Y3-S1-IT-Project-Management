# Schedule Management Plan — Realtime Quiz

## 1. Scheduling Method
The project uses a **hybrid scheduling method**:
- **Predictive Critical Path Method (CPM)** for macro milestones (`M1`–`M4`), external dependencies (`VPS`), and resource levelling.
- **Agile 2-week Scrum sprints** inside the build and hardening phases (Sprints 1–5), tracked with velocity and release burnup charts.

## 2. Tool and Master Files
- **Baseline schedule & Gantt**: [gantt.md](gantt.md) (Mermaid Gantt fallback; ProjectLibre `.pod` equivalent when installed) + [gantt.png](gantt.png).
- **Supporting registers**: [activity-list.csv](activity-list.csv), [milestones.csv](milestones.csv), [estimates.csv](estimates.csv), [cpm-table.csv](cpm-table.csv), and [baseline.csv](baseline.csv).

## 3. Units and Calendar
- **Duration unit**: Working days (`1 d = 8 h` per owner at 100 % allocation).
- **Effort unit**: Person-hours (`duration × people × 8 h`).
- **Working calendar**: Mon–Fri, 09:00–17:00; **Week 1 starts Mon 28 Sep 2026**; **Week 14 ends Fri 1 Jan 2027** (`70 working days`).
- **Holidays & exams**: Baseline ignores holidays (aligned with the course deck). Institute holidays or exam weeks must be added as non-working days in the project tool before re-baselining.

## 4. Estimating Approach
- **Three-point PERT estimating** (`O`, `M`, `P`) performed collaboratively by the 4-student team: each student estimates `M` independently first, then the team agrees on `O` and `P` (for new technology such as STOMP or JWT, `P ≥ 1.5 × M`).
- Expected duration `E = (O + 4M + P) / 6`, `sigma = (P - O) / 6`, `var = sigma^2`, and integer `duration_days = ROUND(E, 0)` (no hidden `CEILING` padding).

## 5. Reserve Policy
- **Single visible schedule reserve**: **5 working days** placed explicitly as `FS+5` between production deployment (`A21`) and the live pilot (`A22`) — covering `Mon 21 Dec – Fri 25 Dec 2026`.
- **Sizing rationale**: Absorbs the `+2.33 d` right-skew rounding difference between integer CPM and unrounded PERT means plus `~1 sigma` (`2.93 d`) of critical-path risk.
- **Ownership**: Owned by the **Project Manager (`PM`)**; consuming reserve days must be logged in the weekly variance report.

## 6. Control Thresholds
- **Green (0–2 d slip on critical path, or within float on non-critical tasks)**: Managed inside the team via sprint re-planning.
- **Amber (`> 2 d` slip on critical path, or `> 40 %` of reserve consumed)**: Mandatory escalation to the **Sponsor** within **1 week** with a variance report and recovery options.
- **Red (`> 5 d` slip on critical path, or pilot threatened outside Week 14)**: Immediate Sponsor exception meeting to authorize crashing, descoping, or a formal re-baseline.

## 7. Reporting Cadence
- **Weekly status check**: Every **Friday** (status date recorded explicitly, e.g., `Fri 20 Nov 2026`), comparing actual/forecast finish dates against [baseline.csv](baseline.csv).
- **Bi-weekly Sprint Review**: Updates [burnup.md](burnup.md) cumulative story points and velocity trend.

## 8. Baseline Change Rule
- [baseline.csv](baseline.csv) (`v1.0`) is **immutable** for performance measurement.
- Any change to baseline milestones, reserve size, or scope requires a formal **Change Request** routed through the integrated change control process (`Devs → PM → Sponsor`), with the prior baseline retained in Git history and version incremented (`v1.1`, `v2.0`, etc.).
