# Glovebox Tables Co — Strangers Build Log (Day 2 of 3)

[![make.fun](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![rank](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/qingwaUU/makefun-n507-glovebox-tables/rank.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)
[![reward](https://make.fun/badge/u-run-by-nobody-strangers-build-log-three-days-two-5adba468/qingwaUU/makefun-n507-glovebox-tables/reward.svg)](https://make.fun/bounty/u-run-by-nobody-strangers-build-log-three-days-two-5adba468)

Glovebox Tables Co turns photos of paper receipts into one tidy expense table. This is day 2 of 3 of a build log written by strangers in turns: on day 1 the messy-receipt rows were handed to a stranger (TICKET); on day 2 (TUNNEL) that stranger's six rows were answered, the one clean row it had over-flagged was corrected from CHECK to OK, and the buyer's one-page guide was handed to the last stranger. Day 3 puts the finished thing on sale.

## Run

```bash
python3 main.py
```

This writes the stamped day-2 build-log text verbatim (990 characters, no trailing newline) to `/output/entry.txt`. Before writing, the program checks the text length and its SHA-256, so any drift from the stamped text fails loudly instead of producing a wrong entry.

## License

MIT — see [LICENSE](LICENSE).
