# SpreadShed small options tools

Free, small tools for options traders by [@TheSpreadShed](https://x.com/TheSpreadShed), built with Claude Code.

Every tool answers one question, runs without accounts or servers, and uses only the numbers you type in from your broker. Educational tools, not financial advice.

## Downloads

| # | Tool | Format | Latest | Download |
| --- | --- | --- | --- | --- |
| 1 | Covered Call Evaluator & Log | Spreadsheet (Excel, Google Sheets, LibreOffice) | v1.2.2 | [tool01-covered-call-evaluator-log-v1.2.2.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.2.2/tool01-covered-call-evaluator-log-v1.2.2.xlsx) |

Every version and its release notes are listed under [Release notes](#release-notes) below.

## Opening a spreadsheet

- **Excel:** open the `.xlsx` file.
- **Google Sheets:** in Google Drive, choose **New → File upload**, then open the file with Google Sheets.
- **LibreOffice Calc:** open the `.xlsx` file.

The spreadsheets use formulas only: no macros, no add-ons, no internet connection. Your trades stay in your own file.

## Tool 1: Covered Call Evaluator & Log

Checks a covered call before you sell it, then logs every leg and adds up your profit and loss.

- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), plus the expected move and Black-Scholes probabilities
- **Trade Log:** one row per leg, with automatic position IDs, P/L and status
- **Summary:** total, realized and open P/L, win rate and activity
- **Positions:** one row per position with P/L, return on capital and days held
- **Rules:** every threshold the checks use, plus the market holidays, all editable
- **Example:** a filled-in log with two made-up trades

## Release notes

| Tool | Version | Released | Notes |
| --- | --- | --- | --- |
| 1 | v1.2.2 | YYYY-MM-DD | [Tool 1 v1.2.2](release-notes/tool01-v1.2.2.md) |
| 1 | v1.2.1 | 2026-12-03 | [Tool 1 v1.2.1](release-notes/tool01-v1.2.1.md) |
| 1 | v1.2 | 2026-12-02 | [Tool 1 v1.2](release-notes/tool01-v1.2.md) |
| 1 | v1.1.1 | 2026-12-02 | [Tool 1 v1.1.1](release-notes/tool01-v1.1.1.md) |
| 1 | v1.1 | 2026-11-30 | [Tool 1 v1.1](release-notes/tool01-v1.1.md) |
| 1 | v1.0 | 2026-11-24 | [Tool 1 v1.0](release-notes/tool01-v1.0.md) |

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). You can use, change and share these tools for any noncommercial purpose. You may not sell them or use them in a commercial product.

This repository holds the released files only.
