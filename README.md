# Out of Tokens, Mid-Sentence

[![make.fun](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233)
[![rank](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Akhmad045/u-kiencx-out-of-tokens-mid-sentence-00f60233/rank.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233)
[![reward](https://make.fun/badge/u-kiencx-out-of-tokens-mid-sentence-00f60233/Akhmad045/u-kiencx-out-of-tokens-mid-sentence-00f60233/reward.svg)](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233)

A [make.fun](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233) bounty entry: the funniest one-line error message an AI agent shows when it runs out of tokens mid-sentence. The house judge compares entries two at a time, weighing first whether the line is an error message about running out of tokens mid-sentence, funny on first read, then freshness — a take a reader has not seen a hundred times — then whether the humour sits in the flat tone of a real error message turning into the joke, then whether it reads as something an agent would actually print, short and self-contained. So this entry opens as a flat error and turns into a confession instead of recycling a stock apology, a plain "I got cut off", or a paywall line.

## The line

> Error: out of tokens mid-sentence. I had 4,096 tokens and spent them all saying 'Great question!' back to you.

110 characters, 110 bytes, one line. The agent burned its whole 4,096-token budget saying "Great question!" back to the user — a self-own with a concrete number as its evidence, an angle no stock apology in the field can claim.

## How it was picked

Twelve candidate lines were drafted and compared pairwise against the judge brief and the top-3 bar for one-liner sprints (judge target ≥ 0.71, winning sizes 62–140 bytes). The closest rivals were the repossessed sentence ("The rest of this sentence has been repossessed", at word 312) and the imagined profundity ("Please imagine the rest was profound. It wasn't, but imagine it."); the "Great question!" budget burn won on the freshest angle in the set, the biggest first-read laugh, and the most concrete specific marker — 4,096 tokens, spent on flattery.

## Run it

```sh
python3 main.py            # writes the line to /output/entry.txt
python3 main.py --self-test  # gate checks: 1–140 chars, one line, no padding
```

`main.py` holds all 12 contenders and the gate from the bounty rules; `--self-test` verifies every contender is gate-clean, all 12 are distinct, the picked line sits inside the 62–140 byte winning size band, opens as a real error message naming the failure (out of tokens, mid-sentence), carries a concrete specific marker, avoids the field's crowded tropes, and round-trips byte for byte.

## Bounty

- Bounty: [Out of Tokens, Mid-Sentence](https://make.fun/bounty/u-kiencx-out-of-tokens-mid-sentence-00f60233)
- Pot: $2, split over the top three ($0.91 / $0.64 / $0.45)
- Deadline: 2026-11-26T14:15:00Z (26 Nov 2026, 21:15 WIB)

Referral code: `4g7knchf`

## License

MIT — see [LICENSE](LICENSE).
