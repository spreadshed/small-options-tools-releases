# Tool 1: Covered Call Evaluator & Log v1.1.1

A fix release for v1.1. Please use this file instead of v1.1.

**Download:** [tool01-covered-call-evaluator-log-v1.1.1.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.1.1/tool01-covered-call-evaluator-log-v1.1.1.xlsx)

**Fixed**
- v1.1 left out parts of v1.0. They are back:
  - the **Input check**, which flags inputs that can't all be right, such as an expiration before the trade date or a bid above the ask
  - the **Example** tab
  - an empty Trade Log with room for 1,000 legs
  - the Trade Log flags Over-closed, No match and Check action
- **A1 and Q2:** values right at a threshold, such as a spread of exactly 10%, are graded correctly again. A crossed market (bid above ask) no longer passes Q2.
- **IV is optional:** without it, A3 shows "Needs IV" and is left out of the assignment-risk verdict instead of blocking it.

**What's inside**
- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), with the expected move over trading days to expiration.
- **Rules:** every threshold the checks use, plus the market holidays used to count trading days, all editable.
- **Trade Log:** one row per leg for up to 1,000 legs. Position IDs, P/L and status fill in automatically.
- **Summary:** total, realized and open P/L, win rate, money in and out, activity.
- **Example:** a filled-in log with two made-up trades.

**How to open:** Excel, Google Sheets (Drive → New → File upload, then open with Google Sheets) or LibreOffice Calc. Formulas only, no macros.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `b4ff40b2b5604955c11224f163311a74b58eea52ae9ceaa139f05e7715195fde`
