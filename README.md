# SpreadShed small options tools

Free, small tools for options traders by [@TheSpreadShed](https://x.com/TheSpreadShed), built with Claude Code.

Every tool answers one question, runs without accounts or servers, and uses only the numbers you type in from your broker. Educational tools, not financial advice.

## Downloads

| # | Tool | Format | Latest | Download |
| --- | --- | --- | --- | --- |
| 1 | Covered Call Evaluator & Log | Spreadsheet (Excel, Google Sheets, LibreOffice) | v1.2.2 | [tool01-covered-call-evaluator-log-v1.2.2.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.2.2/tool01-covered-call-evaluator-log-v1.2.2.xlsx) |
| 2 | Greeks Cheatsheet | Browser app (one HTML file, prints as a one-page poster) | v1.1 | [Open in your browser](https://spreadshed.github.io/small-options-tools-releases/greeks-cheatsheet/) · [tool02-greeks-cheatsheet-v1.1.html](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool02-v1.1/tool02-greeks-cheatsheet-v1.1.html) |

The latest version of each tool is listed under [Latest release notes](#latest-release-notes) below. Older versions and their notes stay on the [Releases page](https://github.com/spreadshed/small-options-tools-releases/releases).

## Opening a spreadsheet

- **Excel:** open the `.xlsx` file.
- **Google Sheets:** in Google Drive, choose **New → File upload**, then open the file with Google Sheets.
- **LibreOffice Calc:** open the `.xlsx` file.

The spreadsheets use formulas only: no macros, no add-ons, no internet connection. Your trades stay in your own file.

## Opening a browser app

- **Online:** click **Open in your browser**. The page runs entirely in your browser and sends nothing anywhere.
- **Offline:** download the `.html` file and double-click it. It opens in any modern browser and needs no internet connection.
- **Poster:** print the page (Ctrl+P or Cmd+P) in landscape. It fits on one Letter or A4 page; save it as a PDF to keep a copy.

## Tool 1: Covered Call Evaluator & Log

Checks a covered call before you sell it, then logs every leg and adds up your profit and loss.

- **Evaluator:** two verdicts, assignment risk (PASS / WARN / FAIL) and trade quality (GO / CAUTION / NO-GO), plus the expected move and Black-Scholes probabilities
- **Trade Log:** one row per leg, with automatic position IDs, P/L and status
- **Summary:** total, realized and open P/L, win rate and activity
- **Positions:** one row per position with P/L, return on capital and days held
- **Rules:** every threshold the checks use, plus the market holidays, all editable
- **Example:** a filled-in log with two made-up trades

## Tool 2: Greeks Cheatsheet

What each option Greek measures, and what it does to your option's price. Move a slider and watch the numbers change.

- **Dial the market:** enter stock, strike, days to expiry, IV and rate; Black-Scholes works out the premium and every Greek
- **Dial the Greeks:** choose call or put and short or long, set delta, gamma, theta, vega and rho, and see the estimated price change for a stock move, days passing, an IV change or a rate change
- **Five Greek cards:** what each Greek measures, its sign for long and short calls and puts, a rule of thumb, the formula and a chart of the Greek across stock prices
- **GR1 theta/gamma balance (PASS / WARN / FAIL):** whether the moves you expect cost a seller more in gamma than the theta collected, or earn a buyer enough to pay the theta
- **GR2 delta after a move against you (PASS / WARN / FAIL):** how close one typical day's move against a seller brings the option to the money
- **Worked example:** a short 30-day call, with every Greek in dollars per contract
- **One-page poster:** prints on a single landscape page

## Latest release notes

| Tool | Version | Released | Notes |
| --- | --- | --- | --- |
| 2 | v1.1 | YYYY-MM-DD | [Tool 2 v1.1](release-notes/tool02-v1.1.md) |
| 1 | v1.2.2 | 2026-12-03 | [Tool 1 v1.2.2](release-notes/tool01-v1.2.2.md) |

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md). You can use, change and share these tools for any noncommercial purpose. You may not sell them or use them in a commercial product.

This repository holds the released files only.
