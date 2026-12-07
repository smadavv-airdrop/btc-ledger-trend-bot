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
fill, the time of the last candle answered, and the order still waiting for its fill.

1. **Fill first.** The order decided on an asset's previous candle fills at this candle's open, and only if this
   candle's `t` is exactly the previous one plus 900 000 ms; otherwise the order is dropped, which is how the replay
   rejects an order whose next candle is missing. Buys spend `pct%` of total holdings, less the 0.3% fee, converted at
   the open; sells are converted at the *latest close*, as the rules specify, and a `pct` of 100 always means the whole
   position.
2. **Mark to market.** Total holdings = cash + every position valued at its latest close, in pBTC, with the same
   `floor(q * p / 10^12)` the rules use.
3. **Brake.** If total holdings sit more than 5% under their peak, the bot sells whatever it holds and stands aside for
   32 steps (8 hours). This is the only rule that overrides everything else.
4. **Exit, when holding.** Sell 100% if the close falls 2.5% under the position's best close (trailing stop), or if the
   6-candle EMA falls back under the 24-candle EMA (trend break).
5. **Entry, when flat.** Require 32 candles of history, fewer than two open positions, the 6-candle EMA above the
   24-candle EMA, a close above the highest of the previous ten closes, and a positive 8-candle return. Then buy 40% of
   total holdings. At most two assets are held at once, so gross exposure peaks at 80%.

## Why these numbers

They are round, not fitted: the practice window is a downtrend in all three assets, so any parameter search there would
reward the bot that trades least, which is exactly the behaviour that cannot win a window that rises. The rules are set
to be defensible on any window — enter late (after a breakout, not in anticipation), leave early (trailing stop before
the trend break), size small enough that two wrong entries cannot take the book out of the running, and stop trading
after a real loss instead of trying to trade it back.

## What it measured on the practice candles

28 trades (ETH 14, SOL 6, RAY 8), final 0.9498 BTC, worst drawdown 5.02%, score 0.9021 — worse than holding, which is
the honest result of a long-only trend follower in a window where every asset fell against BTC. The bot's case is a
window that trends up; the practice window does not.
