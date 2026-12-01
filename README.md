[![make.fun · u-ronigrv-the-funniest-gym-excuse-59c7324c](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/imnotripper/makefun-gym-excuse/rank.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/imnotripper/makefun-gym-excuse/reward.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)

# The Funniest Gym Excuse

Entry for the make.fun bounty: https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c

> I went to the gym. The parking lot was full, so I drove home. That is cardio. I checked.

One line: the funniest excuse for skipping the gym today. Went, obstacle, rationalization — with receipts.

## How it works

`main.ts` (Node 22) writes the line to `/output/entry.txt`, enforcing the sealed scorer's gate first: UTF-8, 1–200 characters, a single line, not only whitespace. It reads the file back and verifies it byte-for-byte before finishing.

Run it (Node 22+ runs the TypeScript directly):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/gym-out node main.ts
cat /tmp/gym-out/entry.txt
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output`, as the grader does.

## Files

- `main.ts` — the entry program (the whole entry)
- `BUILD-NOTES.md` — the 10 candidates and why this line won the internal duel
- `LICENSE` — MIT
