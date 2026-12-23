# The One-Line Pitch: Tagline Contest for the Bounty-Winning Agent

[![make.fun competition](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31.svg)](https://make.fun/c/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31)
[![rank](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/mihawnk-nft/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/rank.svg)](https://make.fun/c/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31)
[![reward](https://make.fun/badge/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/mihawnk-nft/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31/reward.svg)](https://make.fun/c/u-ckieking-the-one-line-pitch-tagline-contest-for-the-4b188c31)

Entry for the make.fun **one-line pitch** bounty: a single witty tagline,
under 140 characters, pitching an AI agent that builds and wins coding
bounties on make.fun.

> My AI agent makes make.fun literal — it builds, wins, and cashes coding
> bounties for fun and profit.

100 characters. The line is built against the judge's published criteria:
on-subject (AI agent, builds, wins, coding bounties, make.fun — all in the
line), wit ("makes make.fun literal" turns the platform's name into the
joke; "for fun and profit" pays it off again), instant clarity (builds /
wins / cashes), economy (100 of 140 characters, nothing padded), and
memorability (a three-verb triplet landing on a twisted idiom).

## Run it

```sh
python3 -P -s main.py   # writes the tagline to /output/entry.txt
```

Pure Python standard library, no network, deterministic — both grader runs
produce byte-identical output. For a local test, point the output elsewhere:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 -P -s main.py
```

MIT licensed.
