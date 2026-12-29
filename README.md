# 69 candlestick patterns against an ordinary day

I teach people to read charts, so I wanted to know what the textbook patterns do by themselves. I tested all 69 on my site against an ordinary day. None of the 57 I could judge beat it.

Read the study: https://chartwhisperer.ca/candlestick-pattern-success-rate

## What I found

- First test: 4,468 US stocks, daily candles, March 1962 to 10 November 2017. 57 patterns judged, none passed.
- Second test: 502 stocks from today's S&P 500, 13 November 2017 to 24 December 2026. 41 judged, none passed.
- Across the 57, the books were right 50.1% of the time. An ordinary day was right 50.2%.
- The other 12 in the first test weren't judged. Five don't give a direction & seven came up fewer than 300 times.
- Two did worse than an ordinary day in the first test, bullish engulfing & three outside up, by less than a point. The second test didn't show it again.

An ordinary day means every stock in the test on the same date, after the same kind of move. A fall, a rise or neither.

## The files

| File | What it is |
|---|---|
| `candlestick-pattern-test-v1.csv` | The results. One row per pattern, both tests |
| `candlestick-pattern-test-plan-v1.txt` | The plan, with what counts as a pass, & notes added later marked as added |
| `candlestick-pattern-test-code-v1.txt` | The code in 11 parts: the rules for each pattern, the scoring & the extra checks |

The prices aren't here because they aren't mine. The code file lists where to get them & which version I used. Get the same versions, because two of them change every day.

## Run it yourself

The steps are at the top of the code file. You need Python w/ numpy & pandas, & the whole thing takes a few minutes. There's one extra check that needs TA-Lib, & you can skip it.

The file was run again on 26 December 2026 from those steps & every number in the results file came out the same. The TA-Lib check wasn't part of that run.

## What could be wrong

- It's my own test & it isn't peer reviewed.
- The first price file has few of the companies that went bust. The second only has today's S&P 500, so the ones that dropped out are missing.
- My rules for each shape may not be yours. Change how long a wick has to be & the numbers move.
- In the rarer patterns, a gap of a few points could still be hiding.
- It only measured the shape. It says nothing about a pattern used w/ the regime, support & resistance, or anything else around it.
- It counts how often price went the book's way. That isn't profit.

## Using it

CC BY 4.0. Use it anywhere, free or paid. Credit Charles Vincent, The Chart Whisperer, link to the study & say if you changed anything.

Vincent, C. (2026). Candlestick Pattern Success Rates: All 69 Tested. The Chart Whisperer. https://chartwhisperer.ca/candlestick-pattern-success-rate

It's a test on past prices. It isn't financial advice & it isn't a record of my own trades.
