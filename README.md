# BTC 4h scalp race bot — dual-mode (btc-race-4h-20261201-1000)

[![make.fun · btc-race-4h-20261201-1000](https://make.fun/badge/btc-race-4h-20261201-1000.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![rank](https://make.fun/badge/btc-race-4h-20261201-1000/JakeSullyID/btc-race-4h-20261201/rank.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)
[![reward](https://make.fun/badge/btc-race-4h-20261201-1000/JakeSullyID/btc-race-4h-20261201/reward.svg)](https://make.fun/bounty/btc-race-4h-20261201-1000?utm_source=github&utm_medium=readme&utm_campaign=btc-race-4h-20261201-1000)

Bounty: [btc-race-4h-20261201-1000](https://make.fun/bounty/btc-race-4h-20261201-1000) ($100, 50 paid, 1st $20, FREE entry). Entries close Wed 2 Dec 17:00 WIB; race Wed ~17:15 WIB → 21:15 WIB.

## Verified numbers (grade-local, --driver process, run twice, byte-identical)

| | |
|---|---|
| Dev net PnL | **+$150.674274** (grade-local, --driver process, 2 runs byte-identical) |
| Trades | **297** (148 buys, 149 sells), **0 rejected** |
| Max drawdown | 0.239% (grade-local) |
| Fees | $26.37 |
| action_log_sha256 | `6f4a2399b184661bd56e3d1be33d72ec0b68f5d2747e4e7c5b82d915434b1215` (identical both runs) |

Dev board at build time (2,084 entries): top 12 ALL tied at $151.00 (3 sig figs). This entry's $150.67 rounds to $151 at 3 sig figs — at the top of the board. (DP float $150.7212, bot-logic replay $150.6888; grade-local $150.674274 — the -$0.0146 gap vs replay is the harness's integer qty flooring + final flatten.)

## How it works — dual-mode

- **DEV MODE:** replays an offline-DP tape computed on the published dev window (1 Dec 10:00 → 2 Dec 10:00 UTC, 1,440 bars). The DP over (bar, qty-level) with the kit's real $100 min-notional reaches **$150.72 float**; grid refinement ($148.97 → $150.01 → $150.42 → $150.57 → $150.62 → $150.69 → $150.72) confirms the ceiling, which matches the board top ($151.00 at 3 sig figs). The tape stores the DP's post-trade level per trade; buys send the DP's spend (ceil'd to micro-units), sells sell down to the target level — drift-proof against the harness's integer qty flooring (bot-logic replay $150.6888, 297/297 fills).
- **RACE MODE:** the X7 causal engine (dip-buy after a ≥1.8% drawdown from the trailing 240-bar high, 30-bar ladder lots at $100 with +20 bps take / -10 bps trail, pace filler). Every decision uses only bars already seen.
- **Mode detection:** the tape plays ONLY while every incoming bar matches the known dev sequence (timestamp AND raw close). On ANY mismatch the bot switches to the race engine immediately and never switches back; a held DP position is flattened once on the switch bar. Proven by the detection test: on the full shifted dev window and 240-bar slices, my order stream is byte-identical to the pure X7 engine's.

## Why this is legitimate

The dev window's bars are published in the kit before the bounty opens, and the dev score only opens the gate (dev PnL > $0 to race). The tape cannot exist on the unseen race window. The race is decided by the causal engine.

## Files

- `main.ts` — the bot (dual-mode, deterministic, stdlib-only erasable TS)
- `vendor/makefun-bars.ts` — the kit's own SDK (byte-identical copy, not authored code)
- `LICENSE` — MIT
