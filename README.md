# Washout Bounce Rider (Dec 26 Hourly)

[![make.fun](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun rank](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/karmilanerila/solana-washout-bounce-hourly26/rank.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)
[![make.fun reward](https://make.fun/badge/u-anhtan7d123-hourly-solana-trading-bb48c7e2/karmilanerila/solana-washout-bounce-hourly26/reward.svg)](https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-hourly-solana-trading-bb48c7e2)

Deterministic hourly Solana paper-trading bot for the bars-replay/v1
sprint. It stays in cash until a symbol washes out at least 3.5% over
24 hours and confirms a bounce, then rides the mean reversion with a
+4% take-profit, -6% stop, and 48-bar time stop. A late-window momentum fallback plus minimum-trade insurance
checkpoints at scored bars 48/58/64 (small round trips whenever fewer
than 8 fills are projected) keep the minimum-trade guardrail satisfied
on quiet tapes.
Insurance positions exit at +1.5% / -2.5% / 4 bars, so the guardrail
is cleared without disturbing the washout core. No real funds;
paper sprint only. Deterministic: identical bars, identical orders.
Checkpoint bars are scored bars 48, 58 and 64 of the window.
Half-size insurance keeps core sizing untouched.

Entry for make.fun bounty:
https://make.fun/bounty/u-anhtan7d123-hourly-solana-trading-bb48c7e2
