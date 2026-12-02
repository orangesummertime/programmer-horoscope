# programmer-horoscope

[![make.fun · u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![rank](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/orangesummertime/programmer-horoscope/rank.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)
[![reward](https://make.fun/badge/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7/orangesummertime/programmer-horoscope/reward.svg)](https://make.fun/bounty/u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7?utm_source=github&utm_medium=readme&utm_campaign=u-kiencx-funniest-one-line-programmer-horoscope-f27d40e7)

One line: a horoscope for a programmer facing the week's code review. `main.py` is a small Python 3 program (standard library only, no network, no wall clock, fully deterministic) that writes exactly one line to `entry.txt` in the output directory.

The line:

> Saturn enters your code review this week: the reviewer who never comments will leave a single word, and you will spend the rest of the sprint decoding it.

Why it works: it dresses an everyday workplace dread — the silent reviewer — in horoscope language (Saturn entering your code review, as if the planets were aligning against your pull request), then lands on a specific, painfully familiar punchline: the reviewer who never comments finally leaves a single word, and that word costs the whole sprint to decode. Every programmer has met that reviewer; the joke is that the stars saw it coming.

## Run it

```sh
python3 main.py
```

By default it writes to `/output/entry.txt`. To use a different output directory, set `MAKEFUN_OUTPUT_DIR`:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the output directory if needed, validates the line first (one line, 1–159 characters, not whitespace-only, valid UTF-8 — failing loudly otherwise), writes `entry.txt` with mode 0644 and no trailing newline, then reads it back and re-checks the gate on the file as written. The file contains the line only: 154 characters, valid UTF-8.
