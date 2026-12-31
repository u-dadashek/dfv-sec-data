# Verifier failure triage, 2026-12-31

Verify run 2026-12-31 (verifier 1f6a3854c627): 5,307 tickers, 65 pass, 2,573 warn, 2,668 fail, 1 not checked.

Against 2026-12-30: pass +0, warn -3, fail -3; 19 new group(s), 7 gone.

1,717 failure groups hold 163,993 findings (18,388 red, 145,605 amber). A group is one fingerprint: check, field, SEC tag and kind of difference (the detail with amounts, dates and accessions taken out). Ranked by tickers touched, then red tickers. "Sole red" counts tickers whose every red finding is in that group: fixing that one cause takes them off fail.

## DQC (XBRL US Data Quality Committee rules)

rule set dqc-us-V31; top 25 groups, up to 5 tickers each, up to 2 filings per ticker: 194 filings in scope, 119 checked, 70 on a us-gaap taxonomy older than the DQC rule sets (0 run tonight, max 40 a night); 5 failed for good after 3 attempts or with no XBRL instance, 0 failed and will be retried; 24 group(s) tagged. Share = sampled tickers whose cited filing carries a DQC error on the group's element.

## Top 25 groups

| # | Group | Check | Field | Tag | Kind | Tickers | Share | Red / amber tickers | Sole red | Change | DQC |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `7d96cc7e67` | CT-7 | retained_earnings | RetainedEarningsAccumulatedDeficit | retained earnings change vs net income - dividends: <n>% apart | 3,761 | 70.9% | 0 / 3,761 | 0 | -7 | 0/4 |
| 2 | `eff52762be` | CT-4 | cash | CashAndCashEquivalentsAtCarryingValue | CFO + CFI + CFF vs change in cash: <n>% apart | 2,811 | 53.0% | 0 / 2,811 | 0 | -2 | 0/4 |
| 3 | `cbe154c775` | CP-3 | cash | CashAndCashEquivalentsAtCarryingValue | cash moved <n>x from the prior year | 2,114 | 39.8% | 0 / 2,114 | 0 | -5 | 0/3 |
| 4 | `d1ac62d0f5` | IN-2 | long_term_debt | - | blank, but the filing reports it: the README selection gives <n> (debt - short-term debt) | 2,012 | 37.9% | 0 / 2,012 | 0 | -9 | 0/4 |
| 5 | `588332e6dd` | IN-2 | short_term_debt | - | blank, while the filing reports zero (short-term debt) | 1,946 | 36.7% | 0 / 1,946 | 0 | -9 | 0/5 |
| 6 | `8dfbd76f10` | CT-6 | net_income | NetIncomeLoss | four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated) | 1,589 | 29.9% | 0 / 1,589 | 0 | -5 | 0/2 |
| 7 | `f14c3ff1b3` | CP-2 | net_income | NetIncomeLoss | restated: <tag> first filed <n> (<date>), latest <n> (<date>) | 1,548 | 29.2% | 0 / 1,548 | 0 | -3 | 0/3 |
| 8 | `abcf1993f6` | IN-3d | debt | LongTermDebt | <tag> at <date> is not reported again by the next 10-K (filed <date>), whose comparative balance sheet re-reports <n> other balances at that date | 1,471 | 27.7% | 0 / 1,471 | 0 | -4 | 0/4 |
| 9 | `d276205f55` | IN-3b | da | AmortizationOfIntangibleAssets | accepted by exception EX4 (raw A): <tag> <n> is reported beside a combined D&A (<fact>); no <tag> fact shows whether it is inside (D13) | 1,096 | 20.7% | 0 / 1,096 | 0 | +1 | 0/5 |
| 10 | `2e2493c7dc` | CP-3 | total_assets | Assets | total_assets moved <n>x from the prior year | 1,087 | 20.5% | 0 / 1,087 | 0 | -6 | 0/2 |
| 11 | `fbcfb9639f` | CP-3 | equity | StockholdersEquity | equity moved <n>x from the prior year | 965 | 18.2% | 0 / 965 | 0 | -1 | 0/2 |
| 12 | `e5dd6b95be` | SU-3 | shares_outstanding | CommonStockSharesOutstanding | shares outstanding <n> is <n>x the weighted count <n> | 958 | 18.1% | 502 / 456 | 103 | -3 | 0/4 |
| 13 | `4cc536c6b5` | CT-1 | total_assets | TemporaryEquityCarryingAmountAttributableToParent | balances only with redeemable or temporary equity (<tag> <n>), which the liabilities and equity leave out | 901 | 17.0% | 0 / 901 | 0 | -6 | 0/3 |
| 14 | `0f07380bf1` | CT-6 | net_income | NetIncomeLoss | four quarters vs the year: <n>% apart | 897 | 16.9% | 270 / 627 | 109 | +2 | 0/5 |
| 15 | `9cafc83213` | CT-5 | eps | EarningsPerShareBasic | EPS vs net income to common / weighted shares: <n>% apart | 883 | 16.6% | 580 / 303 | 160 | -1 | 1/1 |
| 16 | `e465e8835c` | CT-6 | cfo | NetCashProvidedByUsedInOperatingActivities | four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated) | 828 | 15.6% | 0 / 828 | 0 | -1 | 0/1 |
| 17 | `7cdc98af2b` | CP-2 | revenue | Revenues | restated: <tag> first filed <n> (<date>), latest <n> (<date>) | 794 | 15.0% | 0 / 794 | 0 | -1 | 0/2 |
| 18 | `f5409714f8` | CT-6 | revenue | Revenues | four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated) | 778 | 14.7% | 0 / 778 | 0 | +1 | 0/3 |
| 19 | `234c9c6c49` | CP-4 | interest_expense | InterestPaidNet | interest_expense changes definition from income-statement interest to cash interest paid | 718 | 13.5% | 0 / 718 | 0 | +0 | 0/4 |
| 20 | `544a8fc82e` | IN-2 | long_term_debt | - | another split of the debt total than the README export rule; the README selection gives <n> (debt - short-term debt) | 669 | 12.6% | 0 / 669 | 0 | +1 | 0/5 |
| 21 | `e51ed821b9` | CT-5 | eps | EarningsPerShareBasic | missing compatible shares_basic for the selected EPS concept; identity coverage unavailable | 660 | 12.4% | 0 / 660 | 0 | +0 | 1/3 |
| 22 | `339d7b8bdf` | SU-1 | acquisitions | PaymentsToAcquireBusinessesNetOfCashAcquired | acquisitions is positive (<n>); outlays are negative | 585 | 11.0% | 0 / 585 | 0 | +0 | 0/3 |
| 23 | `85e2c4c83b` | CT-1 | total_assets | LiabilitiesAndStockholdersEquity | assets vs liabilities + equity (+ minority interest): <n>% apart; ruling M1: assets, liabilities and equity are the filing's own facts (<acc>) and the filing balances (<tag> = assets); the <n> between them is redeemable or temporary equity the identity leaves out | 566 | 10.7% | 0 / 566 | 0 | -4 | 1/5 |
| 24 | `7a7afee902` | IN-3b | da | AmortizationOfIntangibleAssets | accepted by exception EX4 (raw A): <tag> <n> is reported beside a combined D&A (<tag> YTD <date> + FY <date> - YTD <date>); no <tag> fact shows whether it is inside (D13) | 553 | 10.4% | 0 / 553 | 0 | -1 | - |
| 25 | `e6bba5bc2d` | IN-2 | assets_avg | Assets | blank, but the filing reports it: the README selection gives <n> ((<tag> <date> + <tag> <date>) / <n>) | 516 | 9.7% | 0 / 516 | 0 | +6 | 0/2 |

## Red groups by tickers they alone keep on fail

| Group | Check | Field | Tag | Kind | Red tickers | Sole red |
|---|---|---|---|---|---|---|
| `0ff4a07785` (#27) | CT-2 | gross_profit | GrossProfit | gross profit vs revenue - cost: <n>% apart | 421 | 175 |
| `9cafc83213` (#15) | CT-5 | eps | EarningsPerShareBasic | EPS vs net income to common / weighted shares: <n>% apart | 580 | 160 |
| `0f07380bf1` (#14) | CT-6 | net_income | NetIncomeLoss | four quarters vs the year: <n>% apart | 270 | 109 |
| `e5dd6b95be` (#12) | SU-3 | shares_outstanding | CommonStockSharesOutstanding | shares outstanding <n> is <n>x the weighted count <n> | 502 | 103 |
| `43192965e3` (#36) | CT-1 | total_assets | Assets | assets vs liabilities + equity (+ minority interest): <n>% apart | 305 | 83 |
| `d88c0c3392` (#95) | CP-5 | basis | - | quarter <date>: basis <n> the README gives <n> (<n> break(s)) | 151 | 61 |
| `915657f6a3` (#32) | SU-2 | shares_outstanding | CommonStockSharesOutstanding | shares_outstanding <n> is more than <n>x away from the company median <n> | 462 | 53 |
| `0e3a03b3f5` (#88) | CT-5 | eps | EarningsPerShareBasic | EPS has the opposite sign to net income to common | 182 | 49 |
| `dfa49ceba1` (#91) | IN-2 | tangible_equity | - | blank, but the filing reports it: the README selection gives <n> (equity - goodwill and intangibles) | 169 | 20 |
| `9d918b8a57` (#287) | IN-2 | goodwill_intangibles | Goodwill | zero, but goodwill or intangibles are reported; the README selection gives <n> (<tag>) | 31 | 19 |
| `b00510e0ac` (#228) | IN-3b | debt | CapitalLeaseObligationsCurrent | <tag> <n> is reported at this date, more than the whole debt total (<tag>) | 45 | 18 |
| `77b9a6473d` (#115) | CT-6 | revenue | RevenueFromContractWithCustomerExcludingAssessedTax | four quarters vs the year: <n>% apart | 37 | 16 |
| `8e330e8c18` (#249) | CT-2 | gross_profit | Revenues | gross profit vs revenue - cost: <n>% apart | 36 | 14 |
| `e7d9a11562` (#306) | IN-2 | pretax_income | - | no reported fact or documented sum of facts equals this value | 27 | 14 |
| `ec7637aa93` (#101) | SU-3 | shares_diluted | WeightedAverageNumberOfDilutedSharesOutstanding | diluted <n> vs basic <n>: not the same split basis | 144 | 13 |

## New since 2026-12-30

| Group | Check | Field | Tag | Kind | Tickers | Red tickers |
|---|---|---|---|---|---|---|
| `d0656943c2` (#913) | IN-2 | pretax_income | IncomeLossFromContinuingOperationsBeforeIncomeTaxesExtraordinaryItemsNoncontrollingInterest | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 3 | 0 |
| `9cbd48b637` (#1086) | IN-2 | gross_profit | GrossProfit | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 2 | 0 |
| `6091653d9e` (#1110) | IN-2 | revenue | Revenues | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 2 | 0 |
| `df68f6d5bc` (#1172) | CP-5 | basis | - | TTM <date>: basis <n> the README gives <n> (<n> break(s)) | 1 | 1 |
| `0a5e364465` (#1173) | CP-5 | basis_break | - | annual flags basis_break:<n>:discontinued_operations, the README gives basis_break:<n>:recast | 1 | 1 |
| `1622fc3f21` (#1174) | CP-5 | basis_break | - | quarterly flags basis_break:<n>q4:discontinued_operations, the README gives basis_break:<n>q4:recast;basis_break:<n>q4:discontinued_operations | 1 | 1 |
| `98ee915e15` (#1367) | IN-2 | acquisitions | PaymentsToAcquireBusinessesNetOfCashAcquired | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `82b723d44e` (#1381) | IN-2 | cff | NetCashProvidedByUsedInFinancingActivities | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `c31464feab` (#1386) | IN-2 | cfo | NetCashProvidedByUsedInOperatingActivities | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `b68e0b9b45` (#1391) | IN-2 | cost_of_revenue | CostOfRevenue | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `a6d1967064` (#1460) | IN-2 | income_tax | IncomeTaxExpenseBenefit | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `3704fff2fa` (#1461) | IN-2 | income_tax | IncomeTaxExpenseBenefit | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> four quarters to <date>) | 1 | 0 |
| `c117871cfe` (#1465) | IN-2 | interest_expense | InterestExpenseNonoperating | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `a1d169c975` (#1467) | IN-2 | interest_expense | InterestExpenseNonoperating | equals <tag> four quarters to <date>, not the README selection; the README selection gives <n> (<tag> four quarters to <date> [cash paid]) | 1 | 0 |
| `1bb66dd53e` (#1475) | IN-2 | issuance | ProceedsFromIssuanceOfCommonStock | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `bacb0e2661` (#1508) | IN-2 | net_income | NetIncomeLoss | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <date> + FY <date> - YTD <date>) | 1 | 0 |
| `7a1229e15d` (#1509) | IN-2 | net_income | NetIncomeLoss | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |
| `29882e5a82` (#1512) | IN-2 | net_income_common | NetIncomeLoss | equals net income (no common figure), not the README selection; the README selection gives <n> (<tag> YTD <date> + FY <date> - YTD <date>) | 1 | 0 |
| `bb303eaee9` (#1513) | IN-2 | net_income_common | NetIncomeLoss | equals net income (no common figure), not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 | 0 |

## Gone since 2026-12-30

| Group | Check | Field | Tag | Kind | Tickers then |
|---|---|---|---|---|---|
| `422e780561` | IN-2 | shares_diluted | WeightedAverageNumberOfDilutedSharesOutstanding | blank, but the filing reports it: the README selection gives <n> (<tag> share-days: YTD <date> + FY <date> - YTD <date>) | 1 |
| `68bb1b5b11` | IN-2 | cfo | NetCashProvidedByUsedInOperatingActivitiesContinuingOperations | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 |
| `75083d139c` | IN-2 | net_income | ProfitLoss | equals <tag> YTD <date> + FY <date> - YTD <date>, not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 |
| `bc96474ef6` | IN-2 | net_income | NetIncomeLoss | equals <fact/A>, not the README selection; the README selection gives <n> (<fact/A>) | 1 |
| `bf0e5a8732` | IN-2 | net_income_common | NetIncomeLoss | equals net income (no common figure), not the README selection; the README selection gives <n> (<fact/A>) | 1 |
| `bfd1a6d21c` | IN-2 | interest_expense | InterestPaidNet | equals <tag> YTD <date> + FY <date> - YTD <date> [cash paid], not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters) [cash paid]) | 1 |
| `d1d9285339` | IN-2 | net_income_common | ProfitLoss | equals net income (no common figure), not the README selection; the README selection gives <n> (<tag> YTD <period> x <n> / <n> (annualized from <n> new-basis quarters)) | 1 |

## Examples (top groups)

### 1. CT-7 retained_earnings RetainedEarningsAccumulatedDeficit `7d96cc7e67`

Retained earnings corkscrew (amber only). Kind: retained earnings change vs net income - dividends: <n>% apart

- **ADSK** 2026 (A, 17 finding(s) in the group): published -99000000, expected 1124000000; filing 0000769397-26-000015 (RetainedEarningsAccumulatedDeficit). retained earnings change vs net income - dividends: 108.81% apart
- **AXP** 2025 (A, 17 finding(s) in the group): published 3339000000, expected 8562000000; filing 0000004962-26-000080 (RetainedEarningsAccumulatedDeficit). retained earnings change vs net income - dividends: 61.00% apart
- **BXP** 2025 (A, 17 finding(s) in the group): published -255420000, expected -366307000; filing 0001037540-26-000006 (RetainedEarningsAccumulatedDeficit). retained earnings change vs net income - dividends: 30.27% apart
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 2. CT-4 cash CashAndCashEquivalentsAtCarryingValue `eff52762be`

Cash-flow total vs change in cash (amber only). Kind: CFO + CFI + CFF vs change in cash: <n>% apart

- **FLR** 2025 (A, 18 finding(s) in the group): published -747000000, expected -694000000; filing 0001124198-26-000007 (CashAndCashEquivalentsAtCarryingValue). CFO + CFI + CFF vs change in cash: 7.10% apart
- **FMC** 2025 (A, 18 finding(s) in the group): published 280100000, expected 227200000; filing 0000037785-26-000041 (CashAndCashEquivalentsAtCarryingValue). CFO + CFI + CFF vs change in cash: 18.89% apart
- **MTEX** 2025 (A, 18 finding(s) in the group): published -4877000, expected -5211000; filing 0001437749-26-012430 (CashAndCashEquivalentsAtCarryingValue). CFO + CFI + CFF vs change in cash: 6.41% apart
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 3. CP-3 cash CashAndCashEquivalentsAtCarryingValue `cbe154c775`

Outlier jumps. Kind: cash moved <n>x from the prior year

- **NNN** 2024 (A, 10 finding(s) in the group): published 8731000, expected 1189000; filing 0000950170-25-017472 (CashAndCashEquivalentsAtCarryingValue). cash moved 7.34x from the prior year
- **CNX** 2025 (A, 9 finding(s) in the group): published 779000, expected 17198000; filing 0001070412-26-000038 (CashAndCashEquivalentsAtCarryingValue). cash moved 0.0453x from the prior year
- **CPT** 2024 (A, 9 finding(s) in the group): published 21045000, expected 259686000; filing 0000906345-25-000008 (CashAndCashEquivalentsAtCarryingValue). cash moved 0.081x from the prior year
- DQC: 0 of 3 checked tickers carry a matching DQC error.

### 4. IN-2 long_term_debt  `d1ac62d0f5`

Each input = the README selection from the SEC facts. Kind: blank, but the filing reports it: the README selection gives <n> (debt - short-term debt)

- **AFG** TTM (A, 18 finding(s) in the group): published blank, expected 1821000000; filing 0001042046-26-000033 (LongTermDebt via debt). blank, but the filing reports it: the README selection gives 1.821e+09 (debt - short-term debt)
- **AGO** TTM (A, 18 finding(s) in the group): published blank, expected 1707000000; filing 0001273813-26-000086 (LongTermDebt via debt). blank, but the filing reports it: the README selection gives 1.707e+09 (debt - short-term debt)
- **BRT** TTM (A, 18 finding(s) in the group): published blank, expected 516747000; filing 0000014846-26-000048 (LongTermDebtAndCapitalLeaseObligationsIncludingCurrentMaturities via debt). blank, but the filing reports it: the README selection gives 5.16747e+08 (debt - short-term debt)
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 5. IN-2 short_term_debt  `588332e6dd`

Each input = the README selection from the SEC facts. Kind: blank, while the filing reports zero (short-term debt)

- **AFG** TTM (A, 18 finding(s) in the group): published blank, expected 0; filing 0001042046-26-000033 (LongTermDebt via debt). blank, while the filing reports zero (short-term debt)
- **AGO** TTM (A, 18 finding(s) in the group): published blank, expected 0; filing 0001273813-26-000086 (LongTermDebt via debt). blank, while the filing reports zero (short-term debt)
- **BRT** TTM (A, 18 finding(s) in the group): published blank, expected 0; filing 0000014846-26-000048 (LongTermDebtAndCapitalLeaseObligationsIncludingCurrentMaturities via debt). blank, while the filing reports zero (short-term debt)
- DQC: 0 of 5 checked tickers carry a matching DQC error.

### 6. CT-6 net_income NetIncomeLoss `8dfbd76f10`

Four quarters = the year; TTM. Kind: four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated)

- **AHRT** 2024 (A, 12 finding(s) in the group): published 35645000, expected 42494000; filing 0001569187-25-000016 (NetIncomeLoss). four quarters vs the year: 16.12% apart (an older year: quarters may be as first filed, the year restated)
- **FPI** 2023 (A, 11 finding(s) in the group): published 30913000, expected 31681000; filing 0001558370-24-002182 (NetIncomeLoss). four quarters vs the year: 2.42% apart (an older year: quarters may be as first filed, the year restated)
- **AIV** 2020 (A, 10 finding(s) in the group): published -5041000, expected -4859000; filing 0001564590-21-012671 (NetIncomeLoss). four quarters vs the year: 3.61% apart (an older year: quarters may be as first filed, the year restated)
- DQC: 0 of 2 checked tickers carry a matching DQC error.

### 7. CP-2 net_income NetIncomeLoss `f14c3ff1b3`

Restatements. Kind: restated: <tag> first filed <n> (<date>), latest <n> (<date>)

- **BGC** 2024 (A, 10 finding(s) in the group): published 126988000, expected blank; filing 0001628280-25-009421 (NetIncomeLoss). restated: NetIncomeLoss first filed 126,988,000 (2025-03-03), latest 123,228,000 (2026-04-28)
- **CAPR** 2012 (A, 7 finding(s) in the group): published -1893037, expected blank; filing 0001144204-13-036078 (NetIncomeLoss). restated: NetIncomeLoss first filed -1,893,037 (2013-06-21), latest -2,071,255 (2014-05-15)
- **EQH** 2024 (A, 7 finding(s) in the group): published 1307000000, expected blank; filing 0001333986-25-000011 (NetIncomeLoss). restated: NetIncomeLoss first filed 1,307,000,000 (2025-02-24), latest 1,280,000,000 (2026-02-25)
- DQC: 0 of 3 checked tickers carry a matching DQC error.

### 8. IN-3d debt LongTermDebt `abcf1993f6`

A debt balance the next 10-K no longer reports. Kind: <tag> at <date> is not reported again by the next 10-K (filed <date>), whose comparative balance sheet re-reports <n> other balances at that date

- **TT** 2024 (A, 15 finding(s) in the group): published 4770300000, expected blank; filing 0001466258-25-000039 (LongTermDebt). LongTermDebt at 2024-12-31 is not reported again by the next 10-K (filed 2026-02-05), whose comparative balance sheet re-reports 75 other balances at that date
- **ARE** 2024 (A, 14 finding(s) in the group): published 12244374000, expected blank; filing 0001035443-25-000067 (LongTermDebt). LongTermDebt at 2024-12-31 is not reported again by the next 10-K (filed 2026-01-26), whose comparative balance sheet re-reports 53 other balances at that date
- **CCI** 2024 (A, 14 finding(s) in the group): published 24081000000, expected blank; filing 0001051470-25-000089 (LongTermDebt). LongTermDebt at 2024-12-31 is not reported again by the next 10-K (filed 2026-02-23), whose comparative balance sheet re-reports 64 other balances at that date
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 9. IN-3b da AmortizationOfIntangibleAssets `d276205f55`

A component reported but left out of the total. Kind: accepted by exception EX4 (raw A): <tag> <n> is reported beside a combined D&A (<fact>); no <tag> fact shows whether it is inside (D13)

- **ADBE** 2025 (A, 19 finding(s) in the group): published 818000000, expected blank; filing 0000796343-26-000003 (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 310,000,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization 2024-11-30..2025-11-28 (10-K 0000796343-26-000003)); no Depreciation fact shows whether it is inside (D13)
- **ADP** 2026 (A, 19 finding(s) in the group): published 585900000, expected blank; filing 0000008670-26-000030 (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 384,800,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization 2025-07-01..2026-06-30 (10-K 0000008670-26-000030)); no Depreciation fact shows whether it is inside (D13)
- **GPC** 2025 (A, 19 finding(s) in the group): published 538023000, expected blank; filing 0000040987-26-000003 (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 152,431,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization 2025-01-01..2025-12-31 (10-K 0000040987-26-000003)); no Depreciation fact shows whether it is inside (D13)
- DQC: 0 of 5 checked tickers carry a matching DQC error.

### 10. CP-3 total_assets Assets `2e2493c7dc`

Outlier jumps. Kind: total_assets moved <n>x from the prior year

- **BHLL** 2022 (A, 6 finding(s) in the group): published 32929892, expected 4071796; filing 0001493152-23-012475 (Assets). total_assets moved 8.09x from the prior year
- **NUTX** 2022 (A, 6 finding(s) in the group): published 431751985, expected 85733528; filing 0001558370-23-002713 (Assets). total_assets moved 5.04x from the prior year
- **BSAI** 2025 (A, 5 finding(s) in the group): published 2668200, expected 531; filing 0001493152-26-014362 (Assets). total_assets moved 5.02e+03x from the prior year
- DQC: 0 of 2 checked tickers carry a matching DQC error.

### 11. CP-3 equity StockholdersEquity `fbcfb9639f`

Outlier jumps. Kind: equity moved <n>x from the prior year

- **CLRB** 2020 (A, 7 finding(s) in the group): published 54794529, expected 9059409; filing 0001104659-21-030445 (StockholdersEquity). equity moved 6.05x from the prior year
- **BATL** 2024 (A, 5 finding(s) in the group): published 4120000, expected 68021000; filing 0001558370-25-004183 (StockholdersEquity). equity moved 0.0606x from the prior year
- **CHRN** 2026 (A, 5 finding(s) in the group): published 180025000, expected 9027000; filing 0001628280-26-058018 (StockholdersEquity). equity moved 19.9x from the prior year
- DQC: 0 of 2 checked tickers carry a matching DQC error.

### 12. SU-3 shares_outstanding CommonStockSharesOutstanding `e5dd6b95be`

Share counts on one split basis (basic vs diluted, outstanding vs weighted). Kind: shares outstanding <n> is <n>x the weighted count <n>

- **HEI** 2025 (R, 15 finding(s) in the group): published 55143000, expected 139048000; filing 0000046619-26-000016 (CommonStockSharesOutstanding). shares outstanding 55,143,000 is 0.40x the weighted count 139,048,000
- **HEI-A** 2025 (R, 15 finding(s) in the group): published 55143000, expected 139048000; filing 0000046619-26-000016 (CommonStockSharesOutstanding). shares outstanding 55,143,000 is 0.40x the weighted count 139,048,000
- **CLIR** 2020 (R, 10 finding(s) in the group): published 2670726.1, expected 277711.9; filing 0001104659-21-044241 (CommonStockSharesOutstanding). shares outstanding 2,670,726 is 9.62x the weighted count 277,712
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 13. CT-1 total_assets TemporaryEquityCarryingAmountAttributableToParent `4cc536c6b5`

Assets = liabilities + equity. Kind: balances only with redeemable or temporary equity (<tag> <n>), which the liabilities and equity leave out

- **CMRF** 2025 (A, 12 finding(s) in the group): published 5095097000, expected 5095097000; filing 0001498547-26-000013 (Assets). balances only with redeemable or temporary equity (TemporaryEquityCarryingAmountAttributableToParent 160,488,000), which the liabilities and equity leave out
- **KBSR** 2022 (A, 12 finding(s) in the group): published 2258987000, expected 2258987000; filing 0001482430-23-000016 (Assets). balances only with redeemable or temporary equity (TemporaryEquityCarryingAmountAttributableToParent 32,681,000), which the liabilities and equity leave out
- **NCRRP** TTM (A, 12 finding(s) in the group): published 3773000000, expected 3773000000; filing 0000070866-26-000039 (Assets). balances only with redeemable or temporary equity (TemporaryEquityCarryingAmountAttributableToParent 207,000,000), which the liabilities and equity leave out
- DQC: 0 of 3 checked tickers carry a matching DQC error.

### 14. CT-6 net_income NetIncomeLoss `0f07380bf1`

Four quarters = the year; TTM. Kind: four quarters vs the year: <n>% apart

- **BRSP** TTM (R, 6 finding(s) in the group): published 19092000, expected 15518000; filing no accession recorded (NetIncomeLoss). four quarters vs the year: 18.72% apart
- **CRTO** 2025 (R, 6 finding(s) in the group): published 144602000, expected 148355000; filing 0001576427-26-000014 (NetIncomeLoss). four quarters vs the year: 2.53% apart
- **CZR** TTM (R, 6 finding(s) in the group): published -533000000, expected -497000000; filing no accession recorded (NetIncomeLoss). four quarters vs the year: 6.75% apart
- DQC: 0 of 5 checked tickers carry a matching DQC error.

### 15. CT-5 eps EarningsPerShareBasic `9cafc83213`

EPS vs net income / shares. Kind: EPS vs net income to common / weighted shares: <n>% apart

- **RNR** 2010 (R, 15 finding(s) in the group): published 12.42, expected 12.7411914044791; filing 0001193125-11-045963 (EarningsPerShareBasic). EPS vs net income to common / weighted shares: 2.52% apart
- **CMP** 2020 (R, 14 finding(s) in the group): published 1.72, expected 1.8273991983022873; filing 0001227654-21-000037 (EarningsPerShareBasic). EPS vs net income to common / weighted shares: 5.88% apart
- **KRC** 2011 (R, 14 finding(s) in the group): published 0.87, expected 0.8960081030911283; filing 0001025996-12-000038 (EarningsPerShareBasic). EPS vs net income to common / weighted shares: 2.90% apart
- DQC: 1 of 1 checked tickers carry a matching DQC error (DQC.US.0227).

### 16. CT-6 cfo NetCashProvidedByUsedInOperatingActivities `e465e8835c`

Four quarters = the year; TTM. Kind: four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated)

- **HURA** 2024 (A, 5 finding(s) in the group): published -7176000, expected -8710245; filing 0000950170-24-113321 (NetCashProvidedByUsedInOperatingActivities). four quarters vs the year: 17.61% apart (an older year: quarters may be as first filed, the year restated)
- **IQST** 2018 (A, 5 finding(s) in the group): published -335638, expected -401880; filing 0001078782-18-001321 (NetCashProvidedByUsedInOperatingActivities). four quarters vs the year: 16.48% apart (an older year: quarters may be as first filed, the year restated)
- **LFCR** 2022 (A, 5 finding(s) in the group): published -24399000, expected -22593000; filing 0001005286-22-000047 (NetCashProvidedByUsedInOperatingActivities). four quarters vs the year: 7.40% apart (an older year: quarters may be as first filed, the year restated)
- DQC: 0 of 1 checked tickers carry a matching DQC error.

### 17. CP-2 revenue Revenues `7cdc98af2b`

Restatements. Kind: restated: <tag> first filed <n> (<date>), latest <n> (<date>)

- **GE** 2023 (A, 16 finding(s) in the group): published 67954000000, expected blank; filing 0000040545-24-000027 (Revenues). restated: Revenues first filed 67,954,000,000 (2024-02-02), latest 35,348,000,000 (2026-01-29)
- **DOC** 2019 (A, 9 finding(s) in the group): published 1997383000, expected blank; filing 0001628280-20-001456 (Revenues). restated: Revenues first filed 1,997,383,000 (2020-02-13), latest 1,240,339,000 (2022-02-09)
- **PBI** 2023 (A, 9 finding(s) in the group): published 3266348000, expected blank; filing 0000078814-24-000004 (Revenues). restated: Revenues first filed 3,266,348,000 (2024-02-20), latest 2,078,925,000 (2026-02-20)
- DQC: 0 of 2 checked tickers carry a matching DQC error.

### 18. CT-6 revenue Revenues `f5409714f8`

Four quarters = the year; TTM. Kind: four quarters vs the year: <n>% apart (an older year: quarters may be as first filed, the year restated)

- **FBP** 2024 (A, 14 finding(s) in the group): published 1225875000, expected 938201000; filing 0001057706-25-000002 (Revenues). four quarters vs the year: 23.47% apart (an older year: quarters may be as first filed, the year restated)
- **GE** 2023 (A, 10 finding(s) in the group): published 67954000000, expected 35349000000; filing 0000040545-24-000027 (Revenues). four quarters vs the year: 47.98% apart (an older year: quarters may be as first filed, the year restated)
- **IHT** 2025 (A, 8 finding(s) in the group): published 7600000, expected 6059490; filing 0001641172-25-007998 (Revenues). four quarters vs the year: 20.27% apart (an older year: quarters may be as first filed, the year restated)
- DQC: 0 of 3 checked tickers carry a matching DQC error.

### 19. CP-4 interest_expense InterestPaidNet `234c9c6c49`

Source tag switches. Kind: interest_expense changes definition from income-statement interest to cash interest paid

- **ACFN** 2022 (A, 2 finding(s) in the group): published blank, expected blank; filing 0001493152-23-007830 (InterestPaidNet). interest_expense changes definition from income-statement interest to cash interest paid
- **ARES** 2023 (A, 2 finding(s) in the group): published blank, expected blank; filing 0001628280-24-007014 (InterestPaidNet). interest_expense changes definition from income-statement interest to cash interest paid
- **BKD** 2025 (A, 2 finding(s) in the group): published blank, expected blank; filing 0001332349-26-000032 (InterestPaidNet). interest_expense changes definition from income-statement interest to cash interest paid
- DQC: 0 of 4 checked tickers carry a matching DQC error.

### 20. IN-2 long_term_debt  `544a8fc82e`

Each input = the README selection from the SEC facts. Kind: another split of the debt total than the README export rule; the README selection gives <n> (debt - short-term debt)

- **KMB** 2025 (A, 17 finding(s) in the group): published 6192000000, expected 6474000000; filing 0001628280-26-007567 (LongTermDebtAndCapitalLeaseObligationsIncludingCurrentMaturities via debt). another split of the debt total than the README export rule; the README selection gives 6.474e+09 (debt - short-term debt)
- **GPK** TTM (A, 16 finding(s) in the group): published 4666000000, expected 4780000000; filing 0001408075-26-000052 (ShortTermBorrowings+LongTermDebt+FinanceLeaseLiability via debt). another split of the debt total than the README export rule; the README selection gives 4.78e+09 (debt - short-term debt)
- **XRAY** 2025 (A, 16 finding(s) in the group): published 1963000000, expected 2015000000; filing 0000818479-26-000075 (LongTermDebt+FinanceLeaseLiabilityNoncurrent via debt). another split of the debt total than the README export rule; the README selection gives 2.015e+09 (debt - short-term debt)
- DQC: 0 of 5 checked tickers carry a matching DQC error.

### 21. CT-5 eps EarningsPerShareBasic `e51ed821b9`

EPS vs net income / shares. Kind: missing compatible shares_basic for the selected EPS concept; identity coverage unavailable

- **CBSH** 2025 (A, 18 finding(s) in the group): published 4.04, expected blank; filing 0000022356-26-000069 (EarningsPerShareBasic). missing compatible shares_basic for the selected EPS concept; identity coverage unavailable
- **GGG** 2025 (A, 18 finding(s) in the group): published 3.14, expected blank; filing 0000042888-26-000081 (EarningsPerShareBasic). missing compatible shares_basic for the selected EPS concept; identity coverage unavailable
- **SEIC** 2025 (A, 18 finding(s) in the group): published 5.76, expected blank; filing 0000350894-26-000013 (EarningsPerShareBasic). missing compatible shares_basic for the selected EPS concept; identity coverage unavailable
- DQC: 1 of 3 checked tickers carry a matching DQC error (DQC.US.0227).

### 22. SU-1 acquisitions PaymentsToAcquireBusinessesNetOfCashAcquired `339d7b8bdf`

Signs. Kind: acquisitions is positive (<n>); outlays are negative

- **FNB** 2016 (A, 8 finding(s) in the group): published 245762000, expected blank; filing 0001193125-17-053369 (PaymentsToAcquireBusinessesNetOfCashAcquired). acquisitions is positive (245,762,000); outlays are negative
- **UCB** 2025 (A, 8 finding(s) in the group): published 41246000, expected blank; filing 0000857855-26-000008 (PaymentsToAcquireBusinessesNetOfCashAcquired). acquisitions is positive (41,246,000); outlays are negative
- **CBU** TTM (A, 6 finding(s) in the group): published 443988000, expected blank; filing no accession recorded (PaymentsToAcquireBusinessesNetOfCashAcquired). acquisitions is positive (443,988,000); outlays are negative
- DQC: 0 of 3 checked tickers carry a matching DQC error.

### 23. CT-1 total_assets LiabilitiesAndStockholdersEquity `85e2c4c83b`

Assets = liabilities + equity. Kind: assets vs liabilities + equity (+ minority interest): <n>% apart; ruling M1: assets, liabilities and equity are the filing's own facts (<acc>) and the filing balances (<tag> = assets); the <n> between them is redeemable or temporary equity the identity leaves out

- **BXP** TTM (A, 19 finding(s) in the group): published 25173869000, expected 22599291000; filing 0001037540-26-000034 (Assets). assets vs liabilities + equity (+ minority interest): 10.23% apart; ruling M1: assets, liabilities and equity are the filing's own facts (0001037540-26-000034) and the filing balances (LiabilitiesAndStockholdersEquity = assets); the 2,574,578,000 between them is redeemable or temporary equity the identity leaves out
- **AMG** TTM (A, 18 finding(s) in the group): published 9605600000, expected 8702800000; filing 0001628280-26-072209 (Assets). assets vs liabilities + equity (+ minority interest): 9.40% apart; ruling M1: assets, liabilities and equity are the filing's own facts (0001628280-26-072209) and the filing balances (LiabilitiesAndStockholdersEquity = assets); the 902,800,000 between them is redeemable or temporary equity the identity leaves out
- **SLG** TTM (A, 18 finding(s) in the group): published 11758750000, expected 10933540000; filing 0001628280-26-029075 (Assets). assets vs liabilities + equity (+ minority interest): 7.02% apart; ruling M1: assets, liabilities and equity are the filing's own facts (0001628280-26-029075) and the filing balances (LiabilitiesAndStockholdersEquity = assets); the 825,210,000 between them is redeemable or temporary equity the identity leaves out
- DQC: 1 of 5 checked tickers carry a matching DQC error (DQC.US.0167).

### 24. IN-3b da AmortizationOfIntangibleAssets `7a7afee902`

A component reported but left out of the total. Kind: accepted by exception EX4 (raw A): <tag> <n> is reported beside a combined D&A (<tag> YTD <date> + FY <date> - YTD <date>); no <tag> fact shows whether it is inside (D13)

- **ACCH** TTM (A, 1 finding(s) in the group): published 230897000, expected blank; filing no accession recorded (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 93,000,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization YTD 2026-09-30 + FY 2025-12-31 - YTD 2025-09-30); no Depreciation fact shows whether it is inside (D13)
- **ACCHD** TTM (A, 1 finding(s) in the group): published 230897000, expected blank; filing no accession recorded (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 93,000,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization YTD 2026-09-30 + FY 2025-12-31 - YTD 2025-09-30); no Depreciation fact shows whether it is inside (D13)
- **ACIC** TTM (A, 1 finding(s) in the group): published 1134000, expected blank; filing no accession recorded (DepreciationDepletionAndAmortization). accepted by exception EX4 (raw A): AmortizationOfIntangibleAssets 2,439,000 is reported beside a combined D&A (DepreciationDepletionAndAmortization YTD 2026-09-30 + FY 2025-12-31 - YTD 2025-09-30); no Depreciation fact shows whether it is inside (D13)

### 25. IN-2 assets_avg Assets `e6bba5bc2d`

Each input = the README selection from the SEC facts. Kind: blank, but the filing reports it: the README selection gives <n> ((<tag> <date> + <tag> <date>) / <n>)

- **CLDX** 2022 (A, 12 finding(s) in the group): published blank, expected 398694500; filing 0001104659-23-026701 (Assets via total_assets). blank, but the filing reports it: the README selection gives 3.98694e+08 ((Assets 2021-12-31 + Assets 2022-12-31) / 2)
- **DKS** 2023 (A, 12 finding(s) in the group): published blank, expected 9016936000; filing 0001089063-23-000023 (Assets via total_assets). blank, but the filing reports it: the README selection gives 9.01694e+09 ((Assets 2022-01-29 + Assets 2023-01-28) / 2)
- **TRUP** TTM (A, 12 finding(s) in the group): published blank, expected 900896000; filing 0001371285-26-000240 (Assets via total_assets). blank, but the filing reports it: the README selection gives 9.00896e+08 ((Assets 2025-09-30 + Assets 2026-09-30) / 2)
- DQC: 0 of 2 checked tickers carry a matching DQC error.

Groups 26 to 1717 are in groups.csv and groups.json.

Diagnosis: not drafted (hook `verify.triage.diagnose`); fixes stay reviewed changes at their general cause.
