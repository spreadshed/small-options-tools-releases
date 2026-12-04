# Tool 1: Covered Call Evaluator & Log v1.2.2

A fix release for v1.2.1, from an end-to-end test in Google Sheets and LibreOffice. Please use this file instead of v1.2.1.

**Download:** [tool01-covered-call-evaluator-log-v1.2.2.xlsx](https://github.com/spreadshed/small-options-tools-releases/releases/download/tool01-v1.2.2/tool01-covered-call-evaluator-log-v1.2.2.xlsx)

**Fixed**
- **Same-day expiration:** an expiration on the trade date showed ENTER INPUTS although every input was filled. The Input check now says "Expiration must be after the trade date."
- **Summary counts:** Positions opened, open and closed counted Sell to Open legs, so a position with two opening legs counted twice. They now count positions and match the Positions tab.
- **Rules:** a blank, text, zero or negative value on Rules, a WARN limit stricter than its PASS limit, or a holiday that isn't a date silently changed the checks. The verdicts now show CHECK INPUTS and the Input check names the problem. So does a trade with no trading days before expiration.
- **Typos:** the Input check also flags an IV under 5% (0.4% typed for 40%) and a strike more than 50% away from the stock price.
- **Google Sheets:** a sheet converted to Google Sheets and downloaded again as .xlsx showed #NAME? in other apps, because MAXIFS lost its prefix. The workbook no longer uses MAXIFS. The Summary's "Entries below the log" warning now also works after rows are added in Google Sheets.
- **Printing:** the Evaluator prints on one page.
- The time to expiration in the Model block stays blank without IV, like the rest of the block.

**New**
- **Rows with broken formulas** on the Summary: inserting or moving Trade Log rows breaks the formulas, and this line shows how many rows are affected. It also counts a leg moved above the first log row, which no total includes.
- How to Use now says to add legs in date order and not to insert, delete, sort or move Trade Log rows. Filtering is safe.

**Moving your log from v1.2.1:** copy the blue cells (columns B to O) of your Trade Log and paste them into the same cells of the new file. Copy any Rules you changed the same way.

**How to open:** Excel, Google Sheets (Drive → New → File upload, then open with Google Sheets) or LibreOffice Calc. In Google Sheets, use File → Save as Google Sheets and work in that copy. Editing the uploaded .xlsx directly makes Google Sheets rewrite it, which drops the Evaluator's one-page print setting. Either way, Google Sheets doesn't keep the Example tab's protection. Formulas only, no macros.

Free for noncommercial use under the PolyForm Noncommercial License 1.0.0. Educational tool, not financial advice.

SHA-256: `7b84e2d2ebf360a0b55d8d10cc09993a8ea831229c78d8fd52e7ea63137a8203`
