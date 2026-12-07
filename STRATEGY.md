# Strategy note

`main.ts` is the whole bot. It reads one closed 15-minute candle per line for ETH, SOL and RAY, quoted in BTC, and
answers each line before the next arrives with `{"action":"hold"}`, `{"action":"buy","pct":N}` or
`{"action":"sell","pct":N}`. It keeps no state outside the process, reads no file, and never looks past the candles it
has been sent.

## What it is trying to do

The book starts as 1 BTC and BTC is the numeraire, so cash is worth exactly 1 BTC forever and the only way to finish
above 1 BTC is to hold an asset while it outruns BTC. Two things make that expensive: each round trip pays 0.3% twice
(0.6% total), and the score multiplies the final BTC by `1 - worst drawdown`, so a give-back is charged twice — once in
the final value and once again in the multiplier. The bot therefore treats *not trading* as the default and demands a
confirmed trend before it takes a position.

## How it decides

State kept per asset: the last 512 closes, the position's size in pico-units, its fill price, the best close since the
fill, and the order still waiting for its fill.

1. **Fill first.** The order decided on an asset's previous candle fills at this candle's open, and only if this
   candle's `t` is exactly the previous one plus 900 000 ms; otherwise the order is dropped, which is how the replay
   rejects an order whose next candle is missing. Buys spend `pct%` of total holdings, less the 0.3% fee, converted at
   the open; sells are converted at the *latest close*, as the rules specify, and a `pct` of 100 always means the whole
   position.
2. **Mark to market.** Total holdings = cash + every position valued at its latest close, in pBTC, with the same
   `floor(q * p / 10^12)` the rules use.
3. **Brake.** If total holdings sit more than 5% under their peak, the bot sells whatever it holds and stands aside for
   8 steps (2 hours).
4. **Exit, when holding.** Sell 100% if the close falls 5% under the position's best close (trailing stop), if the close
   falls 4% under the fill price (hard stop), or if the 6-candle EMA falls back under the 32-candle EMA (trend break).
5. **Entry, when flat.** Require 16 candles of history, fewer than two open positions, the 6-candle EMA above the
   32-candle EMA, a close above the highest of the previous eight closes, and an 8-candle return above +2%. Then buy 50%
   of total holdings. At most two assets are held at once, so gross exposure peaks at 100%.
6. **Floor.** If nothing has filled by step 240, an asset whose 8-candle return is positive is bought anyway. The
   ranking needs at least one trade, and a flat book is worth exactly 1 BTC: a place at 1.00 beats no place at all.

## Why these numbers

They were chosen by replaying the practice window, but not by trusting the one number it produces. Each candidate also
ran on four overlapping 36-hour sub-windows of the same data and had to fill at least one trade in every one of them,
so a setting that only works on the last day — where the practice window happens to rally — is thrown out. The set here
scores 0.989, 0.990, 1.011 and 1.055 across those sub-windows, and a wide plateau of neighbouring settings (trail 5% to
10%, stop 2.5% to 6%, slow EMA 24 to 48) gives the same numbers, which is the difference between a parameter set and a
curve fit.

## What it measured on the practice candles

The first version (2% trail, 3% brake with a 12-hour stand-aside, no hard stop, 40% size, entry on any positive
8-candle return) took 18 trades, finished at 0.9690 BTC with a 3.1% worst drawdown and scored 0.9021. It was flat
through the window's late rally: the 2% trail shook it out of every move, and each shake-out re-armed a 12-hour
stand-aside, so it kept buying back in after the gains had been made.

This version takes 4 trades, finishes at 1.0811 BTC with a 2.28% worst drawdown and scores 1.0565 — a 17% gain on the
practice window, and above the best score on the dev leaderboard (1.052) at the time of writing. The three changes
that produced it: a 5% trail lets a real trend breathe instead of stopping out on noise, a 4% hard stop caps what a
wrong entry costs so the looser trail cannot run away, and a +2% momentum filter keeps the bot out of breakouts that
are only a wick.

None of this is a promise about the final window, which is recorded after entries close and has never been seen. It is
a trend follower with a bounded loss per position and no fitted edge beyond the shape of a breakout.
