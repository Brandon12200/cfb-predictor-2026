# 2026 Season Report — to date

_340/340 games graded across 14 week(s)._

_Capture cadence changed at **week 04** (D44). Close-age and timeliness figures below are reported per era and never blended across it._

### Games of interest, by lean side (D27 — read this before the blended numbers)

_314 of 340 games carry a gradable lean (217 home / 97 away, 2.24:1)._

_**These are hypothetical leans, not placed bets.** All 314 graded games were NO_BET — this is what the model would have done had it bet, which is how selectivity gets measured (3c.5). No wager was recommended._

| lean | leans | graded | W-L-P | ATS win% | Wilson 95% | avg CLV |
|---|---|---|---|---|---|---|
| home | 217 | 217 | 125-92-0 | 57.6% | [51%–64%] | +0.06 pts (beat close 47.5%, n=217) |
| away | 97 | 97 | 60-36-1 | 62.5% | [53%–72%] | +0.09 pts (beat close 51.5%, n=97) |
| _naive: always lean home_ | 314 | 314 | 161-152-1 | 51.4% | [46%–57%] | +0.01 pts (beat close 46.5%, n=314) |

_Model 59.1% vs naive baseline 51.4% on the same games: **+7.7%** — **above** always taking the home team._

_26 neutral games: no side taken — CLV is defined from the bet side's perspective, so it is null rather than 0.0 (D22 f3). Their own selectivity bucket, never win-rated._

_Leans are structurally home-skewed: TravelBurden/ConsecutiveRoad only penalise the visitor and Altitude only advantages the host (D27). Read the away cell's Wilson interval before drawing anything from it._

### Placeable strategy — blended (secondary; see the lean split above)

_Blended across both lean sides. Per D27 this is **not** the headline: with a structurally home-skewed lean, a single number here is dominated by how home teams did against the spread._

| metric | value |
|---|---|
| ATS record | 0-0-0 |
| ATS win% | —  — |
| ROI @ -110 | — ($0.00 on 0 bets) |
| Sharpe | — |
| max drawdown | 0.0 units |
| longest losing streak | 0 |
| avg CLV | — (no placed bets) |

_No bets placed — the model declined the slate. Selectivity working as designed (dormancy-as-design, 3c.9), not breakage._

### Calibration by tier

Brier score: **—** (n=0; lower is better, 0.25 = no-skill).

| tier | n | ATS win% | mean conf | Wilson 95% |
|---|---|---|---|---|
| A | 0 | — | — | — |
| B | 0 | — | — | — |
| C | 0 | — | — | — |

_No graded bets in these tiers yet — tier separation unmeasured. An empty breakdown here is the honest state (e.g. an all-NO_BET slate), not a bug._

### Selectivity (was the skip right?)

| bucket | games | ATS win% |
|---|---|---|
| placed bets | 0 | — |
| NO_BET (hypothetical lean) | 314 | 59.1% |
| NO_BET (neutral, no lean) | 26 | — (no side) |

_Entire slate NO_BET — selectivity working as designed (dormancy-as-design, 3c.9), not breakage._

### Per-factor attribution (converts `reasoned` → `measured` for 2027)

| factor | fired | ATS (W-L) | ATS win% | avg CLV |
|---|---|---|---|---|
| Altitude | 16 | 13-3 | 81.2% | +0.44 |
| ByeAdvantage | 67 | 43-24 | 64.2% | -0.13 |
| CloseGamePerformance | 86 | 49-37 | 57.0% | -0.16 |
| ConsecutiveRoad | 70 | 43-27 | 61.4% | -0.02 |
| DesperationIndex | 5 | 4-1 | 80.0% | +0.62 |
| PointDifferentialTrends | 127 | 71-55 | 56.4% | -0.01 |
| Sandwich | 155 | 89-66 | 57.4% | +0.07 |
| ShortWeek | 54 | 32-22 | 59.3% | +0.16 |
| TravelBurden | 168 | 104-64 | 61.9% | +0.10 |

_read the Wilson intervals — first-season per-factor cells are small_

### CLV by close age (D44)

_Close age is kickoff − `close_as_of`: how stale the last pre-kickoff observation was when the market closed for that game. Derived from the committed line store, so weeks before the cadence change bucket correctly with no relabel of any append-only file._

**Weeks 01–03 — pre-D44 cadence**

| close age | games with CLV | avg CLV | beat the close |
|---|---|---|---|
| ≤3 h | 23 | +0.13 | 47.8% |
| 3–12 h | 2 | -0.15 | 50.0% |
| >12 h | 8 | +0.01 | 50.0% |

_12 further graded game(s) are not counted here: a neutral lean takes no side, so it has no CLV to age (D22 f3) — the close itself may well have been fresh._

**Week 04 onward — D44 cadence**

| close age | games with CLV | avg CLV | beat the close |
|---|---|---|---|
| ≤3 h | 278 | +0.07 | 48.9% |
| 3–12 h | 1 | -0.70 | 0.0% |
| >12 h | 2 | -0.40 | 50.0% |

_14 further graded game(s) are not counted here: a neutral lean takes no side, so it has no CLV to age (D22 f3) — the close itself may well have been fresh._

_The two eras are reported separately and never summed: weeks 1–3 ran one capture wave per kickoff window, week 4 onward runs D44's guarantee + best-effort pair. A single season row would average a fixed cadence with the one that replaced it (D44 §(4))._


### Capture timeliness (D44 tier 3)

| week | guarantee slots | landed before their window | missed |
|---|---|---|---|
| 04 | 8 | 8 | 0 |
| 05 | 8 | 8 | 0 |
| 06 | 8 | 8 | 0 |
| 07 | 8 | 8 | 0 |
| 08 | 8 | 7 | 1 |
| 09 | 8 | 8 | 0 |
| 10 | 8 | 8 | 0 |
| 11 | 8 | 8 | 0 |
| 12 | 8 | 8 | 0 |
| 13 | 8 | 6 | 2 |
| 14 | 8 | 5 | 3 |

_A guarantee slot is judged by the capture run it produced — the earliest observation at or after its scheduled time — and counts as covered when that run landed before the kickoff window it precedes. Best-effort slots are designed to miss and are not counted (D44 implementation ruling 1)._
_Week 08: the Tue 12:50 ET slot before the 19:00 ET window was served by Tue 10-20 21:39 ET._
_Week 13: the Wed 12:50 ET slot before the 19:00 ET window was served by Wed 11-25 19:42 ET._
_Week 13: the Thu 12:50 ET slot before the 19:00 ET window was served by Thu 11-26 19:50 ET._
_Week 14: the Tue 12:50 ET slot before the 19:00 ET window was served by Wed 12-02 06:51 ET._
_Week 14: the Wed 12:50 ET slot before the 19:00 ET window was served by Thu 12-03 13:30 ET._
_Week 14: the Sat 05:50 ET slot before the 12:00 ET window was served by Sat 12-05 13:26 ET._

> **D44 tier 4 — escalation to the owner.** A guarantee slot missed in 2 weeks of the 3-week window 12–14 (weeks 13, 14). D44 sets the threshold at 2 of any 3: the cadence is not holding, and the lead is the owner's to rule on.

