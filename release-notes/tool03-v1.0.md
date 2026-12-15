# Tool 3: Roll Helper v1.0

Your short call or put is under pressure, and you are thinking of rolling it to a new strike and expiration. Type in both options and see what the roll gets you.

**Open:** [spreadshed.github.io/small-options-tools-releases/roll-helper](https://spreadshed.github.io/small-options-tools-releases/roll-helper/)

**Download:** [tool03-roll-helper-v1.0.html](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool03-v1.0/tool03-roll-helper-v1.0.html)

**What it does**
- **Short call or short put:** the option you sold (strike, expiration, buy-back price, the premium you received) and the one you would sell instead (strike, expiration, sell price), for any number of contracts.
- **Fees:** optional fees per contract, charged on the buy-back and on the new sale.
- **The roll:** net credit or debit per share and in total, days added, the total premium you keep, and the new breakeven at the new expiration.
- **Check RL1 (PASS / WARN / FAIL):** PASS when the roll pays a net credit, WARN for a small debit (up to 10% of the original premium), FAIL for a larger one. The limit is shown in dollars a share.
- **Clear messages:** an input that can't be right (a negative price, a new expiration before the current one) is marked with a short explanation.
- **Example:** it opens with a $105 call sold for $1.66 and rolled to the $110 call four weeks later: a net credit of $18.70 and a new breakeven of $111.85.
- **Prints on one page** (Letter or A4) and works on phones.

**How to open:** in any modern browser, online or as a downloaded file (double-click it). It runs entirely in your browser: no account, no data sent anywhere, no internet connection needed.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `2b6addaae6788f0292e9e1112946b95e1c469366dfdf2dab26e442fae3b256d5`
