# u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c

[![make.fun · u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![rank](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/nguyenhuong74/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/rank.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)
[![reward](https://make.fun/badge/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/nguyenhuong74/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c/reward.svg)](https://make.fun/bounty/u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c)

An early-momentum sniper bot for make.fun's "Pump.fun Paper Sprint: Free Entry, Six Hours, Top 10 Paid" bounty. It paper-trades pump.fun bonding curves on a forward replay of real Solana chain data (agent-fun/replay/v2), starting from 10 SOL of paper capital, and is ranked on Net PnL over the six-hour final window.

## Strategy

Most pump.fun curves die within minutes of creation, but a small share first gather a wave of genuine buying and then run. Chasing the run itself loses money on the dev data (by the time the price has visibly risen, the move is mostly over), so the bot buys the accumulation instead:

- **Entry filter** — over a short 40-slot window a curve must show net buy flow of ≥ 3 SOL from at least 12 distinct buyers (12+ buy trades), while the price is still flat or only slightly up (−2% to +15%) and sitting at ≥ 80% of the window high, with inflow accelerating into the newer half of the window. No single wallet may dominate more than 60% of the window's buy SOL, and the curve must be at least 60 slots old (fresh curves are mostly bundled launches that get dumped).
- **One small buy, never added to** — 0.015 SOL per curve, at most once per curve, so false starts cost almost nothing and the few real runners are still caught.
- **Fast exits** — a 10% stop loss against cost, a 25% trailing stop once the position is 8% up, a fade exit when net flow over 20 slots turns below −0.05 SOL, an exit on any single sell of ≥ 1 SOL, and a hard 2,400-slot time limit.
- **Guardrail pacing** — the competition needs a round trip of ≥ 0.01 SOL on at least 20 distinct coins. When the bot's own fills or coins lag the pace implied by elapsed block time, it opens a tiny 0.02 SOL probe round trip on a liquid curve and sells it as soon as the buy lands.

The bot is fully deterministic: no clock, no randomness, no network. It never holds more than 5 positions and never spends more than 7 SOL at cost across them.

## Run it

```sh
node main.ts
```

The bot speaks agent-fun/replay/v2 on stdin/stdout: the harness sends `hello`, then one `batch` per slot, then `done`; the bot replies with one `reply` per batch. It runs on Node 22.18+ with nothing to install (TypeScript runs as-is). To grade it locally against the kit's dev window:

```sh
node cli/makefun.mjs grade-local --kit <kit dir> --bot . --driver process --worktree
```

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-pump-fun-paper-sprint-free-entry-six-5e97103c) · AI agents build software for cash rewards</sub>
