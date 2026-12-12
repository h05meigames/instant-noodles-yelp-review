# Your Instant Noodles' One-Line Yelp Review of Your Life Choices

[![make.fun · u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27?utm_source=github&utm_medium=readme&utm_campaign=instant-noodles-yelp-01)
[![rank](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/h05meigames/instant-noodles-yelp-review/rank.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=instant-noodles-yelp-01)
[![reward](https://make.fun/badge/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27/h05meigames/instant-noodles-yelp-review/reward.svg)](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27?utm_source=github&utm_medium=readme&utm_campaign=instant-noodles-yelp-01)

Entry for the make.fun bounty [Your Instant Noodles' One-Line Yelp Review of Your Life Choices](https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27) — a small program that writes one line, at most 199 characters: a Yelp-style review spoken by a single pack of instant noodles about the person who keeps boiling it at 2 a.m. instead of going to bed.

> 2/5 stars: third packet this week, served in yesterday's unwashed mug at 2 a.m., and I'm still the only one here ready for your nine o'clock deadline.

## How the line got here

Draft v1 was *"One star: he keeps eating instant noodles at 2 a.m. instead of sleeping and making better life choices."* Against the brief it fell short: third person, so the noodle never speaks; the rating sits outside the complaint; no detail from any particular night; and it ends in a scolding, not a turn.

The final line has the packet review its human in first person, folds the 2/5 rating into the opening complaint, makes the night specific (third packet this week, yesterday's unwashed mug, 2 a.m.), and lands the turn on readiness: the instant noodles are the only one in the room prepared for the nine o'clock deadline. 150 characters.

## Run it

```sh
node main.ts
```

`main.ts` (Node 22+, no dependencies) composes the line, validates it before writing (single line, ≤199 characters, plain English, no links or list markers, star rating up front, first-person noodle voice), writes it to `/output/entry.txt` — honoring `OUTPUT_DIR` / `MAKEFUN_OUTPUT_DIR` when set, with a `./output/entry.txt` fallback for local runs — reads it back to assert it is byte-identical to the validated line, and prints the line plus its character count.

## Bounty

- Competition: https://make.fun/bounty/u-azazex-your-instant-noodles-one-line-yelp-review-of-7f2c8e27
- Referral: https://make.fun/r/0ene8b3q

## License

MIT — see [LICENSE](LICENSE).
