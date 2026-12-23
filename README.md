# Personal finance: statement reader and budget

Turns bank and credit card statement PDFs into a monthly budget and variance report. It is one web page, and everything runs in the browser: statements and passwords are never uploaded.

![Budget and actual on the page](docs/page.png)

## The problem

Spending is spread across bank accounts, credit cards and UPI. Card bill payments get counted twice, and small payments are hard to trace. I wanted the same view of my own money that FP&A gives a business: a budget, actuals, and a clear explanation of the difference.

## What it does

- **Reads statement PDFs**, including password-protected ones, from several accounts at once.
- **Checks itself.** For bank accounts, every transaction is compared with the running balance, and any mismatch is shown.
- **Sorts transactions into budget categories.** Anything it does not recognise goes to a review list, and each choice is remembered.
- **Avoids double counting.** Card bill payments and transfers between your own accounts are left out.
- **Compares budget with actual** for income, spending and investments, and warns about overspending.
- **Picks out the differences worth explaining.** A difference counts if it is at least ₹1,000 or 10% of budget, and small ones under ₹200 are ignored. The limits can be changed in the Excel file.
- **Records why.** Each one shows its biggest payment and takes a type (one-time, timing, lasting, choice or error) and a short comment. The type suggests the next step, such as updating the budget.
- **Compares with last month** as well as with budget.
- **Exports a live Excel workbook** with four sheets: Budget, Transactions, Variance analysis and Charts. The figures are formulas and the charts are native Excel charts, so both update when you edit a budget or a category.

![Explaining the differences on the page](docs/explain.png)

![Variance analysis sheet in the Excel export](docs/variance.png)

![Charts sheet in the Excel export](docs/excel.png)

## Try it

1. Open the [live page](https://nagateja10.github.io/Personal---Finance-/).
2. Add the two PDFs in [`samples`](samples). The password for both is `sample`.
3. Choose a category for the names it does not recognise.
4. Set a few monthly budgets, choose one month, and explain the differences.
5. Click **Download Excel**.

The samples are made up and contain no real data.

## How it works

| Part | How |
|---|---|
| PDF text and passwords | [pdf.js](https://mozilla.github.io/pdf.js/) |
| Reading transactions | Rebuilds table rows from text positions, then uses the change in balance to tell debits from credits |
| Categories | Keyword rules, plus the choices you make |
| Excel file | [ExcelJS](https://github.com/exceljs/exceljs) for cells and formulas, with chart files added using [JSZip](https://stuk.github.io/jszip/) |
| Storage | The browser's local storage |

There is no server and no build step. The whole project is [`docs/index.html`](docs/index.html).

## Limits

- Tested on mock statements in several layouts. Banks change their formats, so check the totals against your statement.
- Credit card statements have no running balance, so they cannot be checked in the same way.
- Scanned statements are not supported.
- Investments show money put in, not market value.
- Clearing browser data deletes saved transactions.

## About

Designed by Nagateja: the problem, budget categories, variance rules and report layout. Built with Claude (AI) writing the code.
