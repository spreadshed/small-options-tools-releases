# Tool 2: Greeks Cheatsheet v1.2.1

A fix release for v1.2, from end-to-end tests in three browser engines (Chromium, Firefox, WebKit). Please use this file instead of v1.2.

**Open:** [spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet](https://spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/)

**Download:** [tool02-greeks-cheatsheet-v1.2.1.html](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool02-v1.2.1/tool02-greeks-cheatsheet-v1.2.1.html)

**Fixed**
- **Your P/L could pass the premium:** close to expiration, or after a big IV drop, the big P/L number could show more than a sold option can make (for example +$195.62 on a $135.39 premium) or more than a bought option can lose. In Market mode the big number is now the exact Black-Scholes P/L, which stays within those limits. The Greeks' estimate is on the line below it, and in the poster view's table, labelled as the estimate. In Greeks mode, where there is no price, the big number is still the estimate, and its caption says so.
- **Days passed past expiration:** the days-passed slider always went to 30 days. It now ends at the days to expiry, in both views. At expiration a warning says the option is worth its intrinsic value. Lowering the days to expiry below the days passed pulls the days passed back to it.
- **"−$0.00":** a P/L that rounds to zero now shows $0.00, with no sign.

**How to open:** in any modern browser, online or as a downloaded file (double-click it). It runs entirely in your browser: no account, no data sent anywhere, no internet connection needed. To get the poster, print in landscape on Letter or A4.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `2678dc182e17fe959ede338dff1383f4059f9aad12fb00a8788b1649ecd922c5`
