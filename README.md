# QMS Pulse

Live dashboard for QMS Testnet 2 block rewards, difficulty and finality — QMS Builder Cohort II project.

## What is QMS Pulse?

QMS Pulse is a single-page live dashboard that makes the health and economics of QMS Testnet 2 easy to read at a glance. Instead of digging through raw explorer data, it surfaces the latest block, finality, block timing, difficulty, and how each block reward is split — updated automatically every 10 seconds.

## Features

- **Latest block, finalized block, and finality lag** — see the current head, the most recent finalized block, and how far finality trails behind the head.
- **Block time vs. the 10-second target** — average block time is shown against the 10-second target so slow or fast periods are obvious.
- **Difficulty** — the current network difficulty, formatted compactly.
- **Reward breakdown chart (last 30 blocks)** — a stacked chart of how rewards are split between the miner share, the proof share, and the burnt share for each of the last 30 blocks.
- **Block table with per-block intervals** — recent blocks listed with height, time, the interval since the previous block, reward, difficulty, miner, and transaction count.
- **"Pending" label for uncomputed rewards** — when a block's reward has not been computed yet, the dashboard labels it "Pending" instead of showing a misleading zero.
- **Finality status** — each block is marked as finalized or still pending finality, so it is clear which blocks are settled.

## How to run

Open `index.html` in a browser — no build step or server is required. The dashboard fetches live data from the official QMS explorer API every 10 seconds and refreshes all panels, the chart, and the block table automatically. If a fetch fails, the dashboard shows an error state and keeps retrying on the next cycle.

## Context: QMS Builder Cohort II

QMS Pulse was built as a QMS Builder Cohort II project to give testnet participants and builders a quick, honest view of Testnet 2: whether blocks are arriving on target, whether finality is keeping up, and where block rewards actually go.

Three pieces of testnet feedback were applied in this dashboard:

1. **Don't show zero for rewards that aren't computed yet** — uncomputed rewards are now labeled "Pending" rather than displayed as 0.
2. **Make finality visible** — the finalized block, finality lag, and per-block finality status are shown explicitly instead of leaving users to infer them.
3. **Show block timing against the target** — average block time is compared with the 10-second target, and every row in the block table shows its own interval since the previous block.
