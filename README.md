# BTC Trading Bot — slow trend rider (24-hour race)

[![make.fun](https://make.fun/badge/btc-race-24h-20261201-1800.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![rank](https://make.fun/badge/btc-race-24h-20261201-1800/bangfadli121-arch/btc-race-24h-01-entry/rank.svg)](https://make.fun/c/btc-race-24h-20261201-1800)
[![reward](https://make.fun/badge/btc-race-24h-20261201-1800/bangfadli121-arch/btc-race-24h-01-entry/reward.svg)](https://make.fun/c/btc-race-24h-20261201-1800)

Entry for [Race a BTC trading bot live for 24 hours](https://make.fun/c/btc-race-24h-20261201-1800)
(make.fun, $100 total, closes 3 Dec 2026 01:00 WIB). A paper-money bot
that trades Coinbase Wrapped BTC (cbBTC) against USDC on 1-minute bars,
one order per minute, filled at the next bar's open.

## Strategy

**Slow trend rider, no rotation.** The bot holds up to 8 slices of $125
USDC ($1,000, fully invested) and watches the 30-bar return of the
close. At −60 bps or worse it de-risks to flat (dodging the sharp drops
that dominate this market's drawdowns); at +10 bps or better it
re-enters fully. In between it stays invested and lets the drift work.
Positions are built and exited exactly one $125 slice per bar: a
whole-position dump would fill at the exit bar's (often local-low) open
and pay full price impact against a pool that is frequently only
~$600k–900k deep, while a gradual exit averages up as the price
bounces back.

There is no timer rotation: the 24-hour race only requires at least 1
trade on the race window (max drawdown 25%), so a rotation would be
pure round-trip friction. On the sibling 4-hour race's dev window the
same core with a 23-bar rotation scored +$2.73 net over 162 trades;
with the rotation removed it scores +$13.06 net over 56 trades with a
0.92% maximum drawdown (buy-and-hold on the same window: +$7.87, 1
trade). The rotation cost about $10 of friction on that window and
buys nothing this race's guardrails ask for.

## Dev-window result

Graded on this competition's real 24-hour dev window (kit grade-local,
1,440 bars, 30 Nov 18:01 UTC → 1 Dec 18:00 UTC, close $58,777.82 →
$60,463.23, +286.7 bps): **net PnL +$37.67, 56 trades, max drawdown
1.90%, 0 rejected orders** (buy-and-hold on the same window: +$25.26,
1 trade). The result is a plateau, not a spike: rerisk +0…+15 all score
+$34.67…+$37.67, derisk −55…−75 all score +$27.49…+$29.35 at rerisk
+25, and lookbacks 25/30/40 at derisk −60 score +$26.92 / +$37.67 /
+$33.08. The 70 bps hysteresis band (−60 derisk / +10 rerisk) keeps the
bot out of whipsaws: it only leaves on a real drop and only re-enters
once the tape has actually turned.

## Files

- `main.py` — the bot (Python 3.13, standard library only)
- `vendor/makefun_bars.py` — the kit's SDK shim, vendored byte-identical
- `LICENSE` — MIT
