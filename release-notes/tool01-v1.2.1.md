# Tool 1: Covered Call Evaluator & Log v1.2.1

**Replaced by [v1.2.2](tool01-v1.2.2.md):** fixes from an end-to-end test, among them a same-day expiration that asked for inputs and Summary counts that counted opening legs instead of positions. Please use v1.2.2.

A small update to v1.2: a better example trade.

**Download:** [tool01-covered-call-evaluator-log-v1.2.1.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.2.1/tool01-covered-call-evaluator-log-v1.2.1.xlsx)

**Changed**
- The example trade is now a 7-day call (Friday to Friday) and comes out WARN · GO. The old 3-day example, sold again every 3 days, added up to an 82% chance of at least one in-the-money finish in a month, so A5 failed it.
- The Example tab's filled-in log follows the new trade.

Nothing else changed. If you already use v1.2, you can keep your file.

**How to open:** Excel, Google Sheets (Drive → New → File upload, then open with Google Sheets) or LibreOffice Calc. Formulas only, no macros.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `2ac795597372550012bbf383869f088aeaadcffb5bef27f1782ccd1b33d9c498`
