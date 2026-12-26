# Rare currency falls since 1999, and what followed

One CSV: every time one of 29 currencies had one of its worst months against the US dollar, with its change one month,
three months and one year later. <!-- rows -->729<!-- /rows --> rows; the newest fall is dated
**<!-- newest -->4 December 2026<!-- /newest -->**.

Three months after a rare fall, the currency was lower in 359 of 719 cases (49.9%), against 50.0% after any day
(rates to 24 December 2026). The article:
https://crisisboard.app/en/guides/what-happens-after-a-currency-falls

- **Each currency's page, with a chart:** https://crisisboard.app/en/currencies
- **The file:** [`rare-currency-falls.csv`](rare-currency-falls.csv) (UTF-8, comma-separated, one header row), the same
  data as https://crisisboard.app/api/currencies/falls. A workflow copies it from there once a month when it has changed.
- **Also on:** [Hugging Face](https://huggingface.co/datasets/SimpleProductsStudio/rare-currency-falls) and
  [Kaggle](https://www.kaggle.com/datasets/simpleproductsllc/rare-currency-falls-since-1999), copies uploaded on
  26 December 2026. The site and this repository have the latest rows.

## Columns

| Column | What it holds |
|---|---|
| `currency` | ISO 4217 code of the currency that fell |
| `base` | The currency it is measured against, always `USD` |
| `fall_date` | The first day the fall was rare |
| `change_month_pct` | Change in the currency's value over the 21 working days to that date, % |
| `after_month_pct` | Change over the next 21 working days, %; empty when it is too early or rates are missing |
| `after_quarter_pct` | The same over 63 working days |
| `after_year_pct` | The same over 252 working days |
| `source` | Where the figures come from |

## How a fall gets in

- A day's fall is **rare** when its 21-working-day change was among the worst 5% of all 21-working-day changes that
  currency had had up to then. Later data never decides it.
- A currency needs 500 earlier changes before any fall is judged, so the first dates are in 2001.
- After a rare fall, the next one of the same currency can start 63 working days later at the earliest.
- Lone bad quotes in the source, such as the Hong Kong dollar on 20 August 1999, are left out.

## Limits

- Only currencies the European Central Bank still quotes are included. The Argentine peso, the Russian rouble and others
  that collapsed or were dropped are missing.
- Falls cluster in the same weeks of the same crises, so the rows are not independent cases.
- The euro and the Danish krone move together, and the Hong Kong dollar is pegged.
- Interest is not included. The rates are daily reference rates, not prices you can trade at.
- This describes the past. It is not a forecast or advice.

## Source and licence

Calculated by CrisisBoard from the European Central Bank's
[euro foreign exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html),
which are free on the ECB's website. The ECB has not reviewed or endorsed this file.

The dataset is under [CC BY 4.0](LICENSE): use it for anything, and credit "CrisisBoard (crisisboard.app), from ECB
euro reference rates".

Found a wrong row? Open an issue.
