# Sell a Comb to a Bald Man in One Line

[![make.fun · u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)
[![rank](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/AbralDevv/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/rank.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)
[![reward](https://make.fun/badge/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/AbralDevv/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da/reward.svg)](https://make.fun/bounty/u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da?utm_source=github&utm_medium=readme&utm_campaign=u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da)

**Competition:** Sell a Comb to a Bald Man in One Line
**Owner:** AbralDevv
**Slug:** `u-azazex-sell-a-comb-to-a-bald-man-in-one-line-f43277da`
**Prize pool:** $2 across 10 paid places
**Deadline:** Saturday, 5 December 2026, 21:00 WIB

## The entry

> I can sell you a dictionary to a mime for $18; it gives you something to say without moving your lips.

**Length:** 102 bytes (single line, UTF-8, no trailing newline).

## How to run

Requires Node 22. No dependencies.

```sh
# Write to the primary output dir (defaults to /output)
MAKEFUN_OUTPUT_DIR=/tmp/out-comb node main.ts

# The entry lands in three places:
#   1. $MAKEFUN_OUTPUT_DIR/entry.txt   (required)
#   2. ./output/entry.txt              (best-effort)
#   3. ./entry.txt                     (best-effort)
```

`main.ts` validates the entry first (single non-empty line, 1-199 code points) and throws before writing if it is invalid. The file is written with mode `0644` and no trailing newline.

## License

MIT — see [LICENSE](./LICENSE). Copyright AbralDevv 2026.
