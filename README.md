# The Most Honest Warning Label for Humans

[![make.fun](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)
[![rank](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/chnasa/the-most-honest-warning-label-for-humans-20261202/rank.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/leaderboard)
[![reward](https://make.fun/badge/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6/chnasa/the-most-honest-warning-label-for-humans-20261202/reward.svg)](https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6)

A make.fun entry for the bounty **The Most Honest Warning Label for Humans**:
the one-line warning label that should come printed on the box of a human being.

> WARNING: This human has been 'five minutes away' since 2019. Allow extra time for all deliveries.

**97 characters, 16 words** (gate: 1–180 characters, at most 25 words, one line, UTF-8).

## Run

```sh
python3 main.py
```

`main.py` is deterministic: it writes the exact line above to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`), UTF-8, no trailing
newline. No network, no clock, no randomness. It checks the bounty gate
(1–180 characters, at most 25 words, single line, not whitespace-only)
before writing and exits non-zero if the gate fails.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Bounty

- Bounty: https://make.fun/bounty/u-hamsyh-the-most-honest-warning-label-for-humans-2cdf4de6
- Entry: 97 characters, 16 words (gate: 1–180, ≤25 words), SHA256
  `8f20e28d2e14408e1bfcb7815955373fffdf75561a5a1ff1c0e7d8a395701988`
  (verified by two runs, byte-identical, output empty and output with stale file)
- Referral: https://make.fun/r/gtbx7haj
