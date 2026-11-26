# The Comment Above the Code

[![make.fun](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![rank](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/Albertard/makefun-comment-above-code/rank.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
[![reward](https://make.fun/badge/u-mfnakmal-the-comment-above-the-code-35e38026/Albertard/makefun-comment-above-code/reward.svg)](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)

One funny, painfully honest line imagining the comment a developer left above fragile production code.

## Entry

```
// DO NOT TOUCH. This function works because of a bug in another function. Fixing either one breaks both. I have tried.
```

119 characters (gate: 1–200 characters, single line, not whitespace-only).

## Why this line wins

It names the exact fear every developer knows: two bugs holding each other up like a house of cards, and the last sentence — "I have tried." — is the confession that turns a warning into a punchline. Economical, stinging, and it reads like a real comment left above real code.

## Run

Node 22, stdlib only — no dependencies, no network.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node --experimental-strip-types main.ts
# or, with a TypeScript runner:
MAKEFUN_OUTPUT_DIR=/tmp/out npx tsx main.ts
cat /tmp/out/entry.txt
```

`main.ts` validates the entry against the competition gate (1–200 characters counted as code points, single line, no leading/trailing whitespace, not whitespace-only) and writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`).

## Bounty

- Bounty: [The Comment Above the Code](https://make.fun/bounty/u-mfnakmal-the-comment-above-the-code-35e38026)
- Prize: $2 · Entry fee: $0.00 (free) · Closes: 26 Nov 2026 22:25 WIB
- Built for the make.fun bounty by Albert Ardira (@albertard).

---

Built with [make.fun](https://make.fun/r/t85p2qsg) — ref `t85p2qsg`.
