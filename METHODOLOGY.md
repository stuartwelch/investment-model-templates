# Methodology

Blank, documented workbooks for valuation, screening and portfolio decisions. Enter data in the yellow cells and the rest updates.

## Inputs

Blue text on yellow marks what to change. Data validation limits each cell to sensible values.

## Engine

Each calculation lives in one place. Front tabs display results and never recalculate them.

## Validation

Failed checks or unexplained warnings force the decision to REVIEW.

## No macros

Standard .xlsx files with live formulas, no external links and no password.

## Workbook standard

- **Color code:** blue on yellow is an input, black is a formula, green is a link to another tab.
- **One engine:** bear, base and bull cases run through the same formulas.
- **Gating:** a missing or out-of-range input blanks the results and says what is missing.
- **Warnings:** each warning needs a written explanation. If the underlying numbers change, the explanation goes stale and the decision returns to REVIEW.
- **Decision rule:** BUY at 20% upside or more, SELL / AVOID at 10% downside or more, HOLD in between. Both thresholds are inputs.

## Limitations

- Templates are blank by design and show no result until the inputs are filled in.
- The three example files use an illustrative portfolio and a hypothetical saver, not a real account.
- The DCF does not suit banks or insurers. Use the bank template instead.
