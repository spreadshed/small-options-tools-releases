# Tool 1: Covered Call Evaluator & Log v1.2

A free spreadsheet that checks a covered call before you sell it, then logs every leg and tracks your P/L. v1.2 adds the math: Black-Scholes probabilities and a Positions tab.

**Download:** [tool01-covered-call-evaluator-log-v1.2.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.2/tool01-covered-call-evaluator-log-v1.2.xlsx)

**New in v1.2**
- **Model block:** the Evaluator runs Black-Scholes on your inputs. It shows the model's delta and the chance the call finishes in the money.
- **Two new checks:**
  - A5: the chance of at least one in-the-money finish if you sell calls like this one all month. One short trade can look safe while the month adds up.
  - Q4: compares the model's delta with your broker's. A big gap usually means a typo.
- **Positions tab:** one row per position, with capital in shares, P/L, return on capital and days held.
- **Rules:** the risk-free rate and the days in a month for A5 are now editable too.

**What's inside**
- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), with the expected move and the model block.
- **Rules:** every threshold the checks use, plus market holidays, all editable.
- **Trade Log:** one row per leg for up to 1,000 legs. Position IDs, P/L and status fill in automatically.
- **Summary** and **Positions:** your results, totaled and per position.
- **Example:** a filled-in log with two made-up trades.

**How to open:** Excel, Google Sheets (Drive → New → File upload, then open with Google Sheets) or LibreOffice Calc. Formulas only, no macros.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `0e38ae11c37ae3b4d0402b629cf5ebd4cb2b86c430218b0db774631d54d0ec4f`
