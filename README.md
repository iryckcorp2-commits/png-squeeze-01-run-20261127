# Adaptive PNG Squeezer

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Rank](https://make.fun/badge/png-squeeze-01-run-20261127/iryckcorp2-commits/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![Reward](https://make.fun/badge/png-squeeze-01-run-20261127/iryckcorp2-commits/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A lossless PNG re-encoder that squeezes 1280x720 RGBA screenshots into as few bytes as possible, beating make.fun's fixed-paeth house baseline. Entry for the make.fun bounty [Squeeze screenshots into the smallest PNG, 27 November 2026](https://make.fun/bounty/png-squeeze-01-run-20261127).

## How it works

`main.ts` (Node 22, no dependencies) reads each screenshot from `/input/<id>/image.png` and writes a losslessly re-encoded PNG to `/output/<id>/image.png`:

- **Full PNG decoder** for any accepted colour type and filter, so every input is read exactly.
- **Content analysis**: detects opaque vs transparent, grey vs colour, and counts unique colours (up to 256).
- **Colour-type reduction**: palette (colour type 3) by count and by luminance with tRNS, grey (0/4), RGB (2/6), and a tRNS key for a single transparent value.
- **Adaptive per-row filter choice**: for each image form it tries fixed filters (0/1/2/4) and adaptive choices (minsum, fewest distinct neighbouring byte pairs), then compresses every candidate with zlib level 9, memLevel 8, under both Z_DEFAULT_STRATEGY and Z_FILTERED, keeping the smallest.
- **Deterministic**: the same input always produces the same output bytes.

## Practice-set score

On the kit practice set (8 instances): **702,423** out of 1,000,000, vs the house baseline fixed-paeth 1.0.0 at **420,399**. Runtime about 23 seconds for all 8 instances (limit 60 seconds). Two runs produce byte-identical outputs.

## Run

```
node /bot/main.ts
```

It reads `/input/<id>/image.png` for `i001` to `i008` and writes `/output/<id>/image.png`, creating each output directory itself.
