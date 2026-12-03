# Tool 1: Covered Call Evaluator & Log v1.1

**Replaced by [v1.1.1](tool01-v1.1.1.md):** v1.1 left out parts of v1.0, such as the Input check and the Example tab. Please use v1.1.1.

A free spreadsheet that checks a covered call before you sell it, then logs every leg and tracks your P/L. v1.1 lets you set your own rules.

**Download:** [tool01-covered-call-evaluator-log-v1.1.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.1/tool01-covered-call-evaluator-log-v1.1.xlsx)

**New in v1.1**
- **Rules tab:** every threshold the checks use is now a cell you can change, plus the market holidays used to count trading days (NYSE 2026-2027 included; add later years yourself).
- **Expected move:** the Evaluator counts trading days to expiration (weekends and holidays skipped) and shows the stock's expected move over that time.
- **Three new checks:**
  - A3: how many expected moves your strike sits above the stock.
  - A4: whether another major event (CPI, FOMC, a key supplier's earnings) falls before expiration. A Yes tightens the delta limits.
  - Q3: whether the premium clears a minimum scaled to the days to expiration.
- The example trades now expire on Fridays.

**Still inside**
- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO).
- **Trade Log:** one row per leg for up to 500 legs. Position IDs, P/L and status fill in automatically.
- **Summary:** total, realized and open P/L, win rate, money in and out, activity.

**How to open:** Excel, Google Sheets (Drive → New → File upload, then open with Google Sheets) or LibreOffice Calc. Formulas only, no macros.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `b51ebb99a2fbf55fa85eb458cb22d6c1e76367825f33e0874681266cb6d5181e`
