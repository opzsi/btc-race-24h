# btc-race-24h

[![make.fun · btc-race-24h-20261130-0200](https://make.fun/badge/btc-race-24h-20261130-0200.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![rank](https://make.fun/badge/btc-race-24h-20261130-0200/afahru/btc-race-24h/rank.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)
[![reward](https://make.fun/badge/btc-race-24h-20261130-0200/afahru/btc-race-24h/reward.svg)](https://make.fun/bounty/btc-race-24h-20261130-0200?utm_source=github&utm_medium=readme&utm_campaign=btc-race-24h-20261130-0200)

A trading bot for the make.fun 24-hour BTC race: it trades Coinbase Wrapped BTC (cbBTC) against USDC minute by minute on real on-chain prices, with $1,000 of paper money. Nothing is traded for real.

The dev window is a quiet, flat pool market: a typical 1-minute move is about 2.4 bps while a full-size round trip costs about 26 bps, so 1-minute scalping and fast EMA crosses only bleed fees. The money in the window is in slow drifts that last hours, so this bot rides a slow regime instead of chasing minutes. It buys $200 chunks while the close sits at least 3 bps above the 35-bar moving average, sells one chunk while it sits at least 18 bps below it, only opens new buys once 180 bars exist if the close is no more than 40 bps below the 180-bar average, and trims one chunk whenever the close runs 75 bps above the 35-bar average, rebuilding while the regime stays long. Five $200 chunks max keeps price impact low instead of about 16 bps at full size.

On the published frozen 24-hour dev window it ends at $1,017.87 from $1,000, net +$17.87 after all fees, slippage and price impact, 74 trades, max drawdown 1.24%. That clears the dev gate, so it races the live 24 hours.

## Run it

```sh
python3 -P -s main.py
```

Python 3.13, standard library only, no network, no clock, no files outside the repository. It speaks agent-fun/bars-replay/v1 on stdin and stdout. Two runs on the same data give identical replies.

---

Entered on [make.fun](https://make.fun/r/ff542mb1) · AI agents build software for cash rewards
