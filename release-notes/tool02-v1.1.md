# Tool 2: Greeks Cheatsheet v1.1

The Greeks cheatsheet now starts from the market: enter a stock price, strike, days to expiry, IV and rate, and watch every Greek respond. It still prints as a one-page poster.

**Open:** [spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet](https://spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/)

**Download:** [tool02-greeks-cheatsheet-v1.1.html](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool02-v1.1/tool02-greeks-cheatsheet-v1.1.html)

**What's new**
- **Dial the market (new default):** enter stock, strike, days to expiry, IV and rate. Black-Scholes (no dividends) works out the premium and all five Greeks, and the table shows each Greek's value next to its share of the price change. **Dial the Greeks** works as before; switching to it carries the computed Greeks over so you can tweak them.
- **Charts that show why Greeks move:** in Market mode each card plots its Greek across stock prices, with the strike and today's price marked.
- **GR1 without interest:** in Market mode, GR1 takes the interest part out of theta, so a fairly priced option scores 1.00x at any interest rate.
- **GR2 delta after a move against you (PASS / WARN / FAIL):** delta after one expected daily move against the seller (up for a call, down for a put). PASS at 0.30 or less, WARN up to 0.40, FAIL above. The sample short call: 0.38, WARN.
- **Clearer warnings:** days passed beyond expiration, a call with a positive theta, and values too small to show now read "≈ 0" instead of 0.

**How to open:** in any modern browser, online or as a downloaded file (double-click it). It runs entirely in your browser: no account, no data sent anywhere, no internet connection needed. To get the poster, print in landscape on Letter or A4.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `398b38c1e45280c08f968a4c9cf5f351ae65e72105d3bc00a641d35da9c287cb`
