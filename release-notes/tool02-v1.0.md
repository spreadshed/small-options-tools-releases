# Tool 2: Greeks Cheatsheet v1.0

A one-page cheatsheet of the option Greeks that you can play with: move a slider and see what each Greek does to your option's price. It prints as a one-page poster.

**Open:** [spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet](https://spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/)

**Download:** [tool02-greeks-cheatsheet-v1.0.html](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool02-v1.0/tool02-greeks-cheatsheet-v1.0.html)

**What's inside**
- **Dial the Greeks:** choose call or put and short or long, set the long option's delta, gamma, theta, vega and rho (per share, as your broker quotes them), and set a stock move, days passed, an IV change or a rate change. It shows each Greek's share of the estimated price change, per share and per contract, using dP ≈ Δ·dS + ½Γ·dS² + Θ·dt + V·dσ + ρ·dr, and warns about values a single option can't have.
- **Five Greek cards:** delta, gamma, theta, vega and rho, each with what it measures, its sign for long and short calls and puts, a rule of thumb, the Black-Scholes formula, a chart of your P/L and its own sliders. Hover a Greek's name to highlight it everywhere.
- **GR1 theta/gamma balance:** the daily move at which gamma's P/L equals one day's theta, against the move you expect from the volatility you enter (for example the stock's historical volatility). If you enter the option's own IV, a fairly priced short-dated option is balanced at about 1.00x; a lower volatility favors sellers, a higher one buyers. A note appears when interest makes up a big part of theta, which skews the ratio. It follows short or long. PASS at 1.00x or more, WARN from 0.75x, FAIL below.
- **Worked example:** short one 30-day $105 call, stock $100, IV 30%, rate 4%. The sliders start here.

**How to open:** in any modern browser, online or as a downloaded file (double-click it). It runs entirely in your browser: no account, no data sent anywhere, no internet connection needed. To get the poster, print in landscape on Letter or A4.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `0bbb43e797dc0ef26b5f3f203948b2e44ba0b442e678196df22b9f163ddba88a`
