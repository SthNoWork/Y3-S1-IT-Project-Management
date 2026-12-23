# Precedence Network Diagram — Realtime Quiz

Activity-on-Node (AON) precedence diagram built from [activity-list.csv](activity-list.csv) and [estimates.csv](estimates.csv). Red nodes and thick arrows denote the **critical path** (`TF = 0`, 68 working days including the 5-day visible reserve before the pilot). All unlabeled links are Finish-to-Start with 0 lag (`FS+0`).

```mermaid
flowchart LR
  S((Start)) ==> A01["A01 Charter<br/>4 d"]
  A01 ==> A02["A02 WBS & Plan<br/>5 d"]
  A02 ==> A03["A03 Repo & CI<br/>3 d"]
  A03 ==> A04["A04 DB Schema<br/>6 d"]
  A03 --> A20["A20 Staging VPS & TLS<br/>3 d (ext: VPS)"]

  A04 --> A05["A05 Auth & JWT<br/>8 d"]
  A04 --> A06["A06 Quiz REST API<br/>6 d"]
  A04 ==> A08["A08 Session Design<br/>3 d"]

  A06 -- "SS+3" --> A07["A07 Quiz Editor<br/>5 d"]

  A08 ==> A09["A09 SessionRegistry<br/>5 d"]
  A09 ==> A10["A10 Open/Close & Timer<br/>7 d"]

  A10 == "SS+3" ==> A11["A11 WS STOMP Client<br/>8 d"]
  A10 --> A12["A12 Scoring Engine<br/>4 d"]
  A12 --> A15["A15 Leaderboard<br/>3 d"]
  A15 --> A16["A16 Results & Export<br/>3 d"]

  A05 --> A13["A13 Host Console<br/>8 d"]
  A11 ==> A13
  A11 -- "FS-2" --> A14["A14 Student Play Page<br/>7 d"]

  A07 --> A17["A17 E2E Tests<br/>5 d"]
  A13 ==> A17
  A14 --> A17
  A16 --> A17

  A17 -- "FF+0" --> A18["A18 User Guide & Runbook<br/>4 d"]
  A17 ==> A19["A19 Load Test & Harden<br/>7 d"]

  A18 --> A21["A21 Prod Deploy<br/>3 d"]
  A19 ==> A21
  A20 --> A21

  A21 == "FS+5 (reserve)" ==> A22["A22 Pilot (50 students)<br/>3 d (ext: VPS)"]
  A22 ==> Z((End))

  classDef crit fill:#ffe3e3,stroke:#c92a2a,stroke-width:2px,color:#5c0000;
  classDef norm fill:#f1f3f5,stroke:#495057,stroke-width:1px,color:#212529;
  classDef term fill:#e7f5ff,stroke:#1971c2,stroke-width:2px,color:#0b3954;

  class A01,A02,A03,A04,A08,A09,A10,A11,A13,A17,A19,A21,A22 crit;
  class A05,A06,A07,A12,A14,A15,A16,A18,A20 norm;
  class S,Z term;
```

## Legend & Link Summary

| Style / Label | Meaning |
| :--- | :--- |
| Red node / thick arrow (`==>`) | Critical path activity (`TF = 0`) |
| Grey node / thin arrow (`-->`) | Non-critical activity (`TF > 0`) |
| Unlabeled arrow | Finish-to-Start, 0 lag (`FS+0`) |
| `SS+3` | Start-to-Start with 3-day lag (`A06 -> A07`, `A10 -> A11`) |
| `FF+0` | Finish-to-Finish with 0 lag (`A17 -> A18`) |
| `FS-2` | Finish-to-Start with 2-day lead (`A11 -> A14`) |
| `FS+5 (reserve)` | 5-day visible schedule reserve before pilot (`A21 -> A22`) |
| `(ext: VPS)` | External dependency: VPS provisioned by IT department |
