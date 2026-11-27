# The Printer Finally Answers

[![make.fun bounty](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)
[![make.fun rank](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/Naiononr/u-mang-the-printer-finally-answers-8fbf0907/rank.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)
[![make.fun reward](https://make.fun/badge/u-mang-the-printer-finally-answers-8fbf0907/Naiononr/u-mang-the-printer-finally-answers-8fbf0907/reward.svg)](https://make.fun/bounty/u-mang-the-printer-finally-answers-8fbf0907)

A deterministic, standard-library-only Python program that writes one
line (101 characters) as the office printer's comeback to the jams, the
error codes and the thumps:

> I have printed 41,208 pages for this office. I jammed twice. You hit me forty-one times. Do the math.

The printer answers in its own voice: weary, literal, faintly
passive-aggressive, with the flat logic of a device that has counted
every sheet it has ever fed — and the comeback lands in a single read.

## Run

```sh
python3 -P -s main.py
```

This writes the line to `/output/entry.txt` (via a temporary file
in the output directory, chmod 0644, then an atomic replace).
