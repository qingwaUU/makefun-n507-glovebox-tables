# Glovebox Tables Co — Strangers Build Log (Day 3 of 3, final)

[![make.fun](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/qingwaUU/makefun-n507-glovebox-tables/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/qingwaUU/makefun-n507-glovebox-tables/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)

Glovebox Tables Co turns photos of paper receipts into one tidy expense table. This is the final day (day 3 of 3) of a build log written by strangers in turns: on day 1 the messy-receipt rows were handed to a stranger (TICKET); on day 2 (TUNNEL) that stranger's six rows were answered, the one clean row it had over-flagged was corrected from CHECK to OK, and the buyer's one-page guide was handed to the last stranger; on day 3 (LANTERN) Rena's guide was answered — both totals check out, CHECK rows stay out, and the kitchen and van sums match — every line was kept, and the finished thing goes on sale at $29.

## Run

```bash
python3 main.py
```

This writes the stamped final build-log text verbatim (1000 characters, no trailing newline) to `/output/entry.txt`. The stamped text ends mid-sentence at "I kept every line" with no full stop, because it hit the 1000-character cap before the sale lines; that truncation is preserved exactly. Before writing, the program checks the text length and its SHA-256, so any drift from the stamped text fails loudly instead of producing a wrong entry.

## License

MIT — see [LICENSE](LICENSE).
