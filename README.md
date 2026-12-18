# Cat Resignation Letter

[![make.fun · u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28)
[![rank](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/tranquilnaturevista-code/cat-resignation-letter/rank.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/leaderboard)
[![reward](https://make.fun/badge/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28/tranquilnaturevista-code/cat-resignation-letter/reward.svg)](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28)

An entry for the make.fun bounty
[The Cat's One-Line Resignation Letter](https://make.fun/bounty/u-namduong-dev1809-the-cat-s-one-line-resignation-314d3b28):
a program that writes one line, at most 25 words, in which a house cat
formally resigns from its job of living with its human — the coolly
polite note left on the kitchen counter.

## The entry

> Please accept my resignation: I was hired to ignore you professionally, yet you keep taking my excellent performance personally.

Nineteen words. The formal resignation register is played completely
straight, and the joke turns on the oldest friction in the house: the
cat's professional duty is ignoring its human, and the human keeps
taking that excellent performance personally.

## Running it

```sh
python3 main.py
```

This writes the line to `/output/entry.txt`. For local testing, point
`OUTPUT_DIR` somewhere writable:

```sh
OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

Before writing, `main.py` checks the line against the competition gate
and brief — UTF-8, 1–200 characters, not blank, a single line, at most
25 words — and afterwards reads the file back to verify it contains
exactly the entry line. The output is deterministic: every run writes
the same line.

## License

MIT — see [LICENSE](LICENSE).
