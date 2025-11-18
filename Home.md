# How to build your own spending visualization

Here's how to create a [visualization](https://canadaspends.com/spending) for your province or city. At a high-level:

1. Find the data source
2. Convert the data into a usable format
3. Create the visualization
4. Verify the data

## Context
Visualizations are built based on revenue (what the government makes) and expenses (what the government spends). To make them engaging, we go as granular as possible – especially on the spending side – typically 2-4 levels deep.

We use **actual** data from the most recent fiscal year, not budgeted projections. That is, what did the government actually spend, not what did they plan to spend. Fiscal years run from April 1 to March 31, with a delay before the data is released. As of July 2025, the most recent actual data available is for for 2023-2024. 


## Find the data source
These are usually in the government's *Public Accounts*. They're public and searchable. Here's where we found [federal](https://www.canada.ca/en/public-services-procurement/services/payments-accounting/public-accounts/2024.html) and [Ontario](https://www.ontario.ca/page/public-accounts-ontario-2023-24).

We're typically looking for two things:

1. **Granular spending data** – Ideally, line-by-line expenses by ministry. For example, Ontario breaks down each ministry's spending [here](https://www.ontario.ca/page/public-accounts-ontario-2023-24#section-3).
2. **Audited reports** – These are reviewed by an independent third-party and serve as the source of truth. Ontario's [Annual Reports](https://www.ontario.ca/page/public-accounts-2023-24-annual-report) and [Consolidated Financial Statements](https://www.ontario.ca/page/public-accounts-2023-24-consolidated-financial-statements) are a good example.

Note 1: Ontario's Annual Report summarizes figures by sector (e.g. health) whereas the line-by-line data is by ministry (e.g. Ministry of Health). These can't be directly compared. We had to dig in to find *Schedule 4: Expense by Ministry* from the *Consolidated Financial Statements* to reconcile the two.

Note 2: We used unaudited line-by-line expenses as the baseline for the visualization. We added an `Unreported` line item to every ministry to make the totals match up to the audited reports. See spreadsheet [here](https://docs.google.com/spreadsheets/d/13IXbEx_Lu9FxYSOZkM9BHzHDICauj3TyRXfiGQHHnTU/edit?gid=1120240224#gid=1120240224). It's not clear why the numbers are different – presumably the expenses reported by each Ministry is not audited.

## Turn the data into a usable format
If you're lucky, the data comes in CSV or JSON. If it's in a PDF, then you'll need to extract the data.


## Create the visualization
Create a script (or ask an LLM) to generate the Sankey diagram. Refer to [federal](https://github.com/BuildCanada/CanadaSpends/blob/main/src/components/Sankey/index.tsx) or [Ontario](https://github.com/BuildCanada/CanadaSpends/blob/main/data/ontario/sankey.json) examples for structure.

## Verify the data
* [ ] Are all figures actuals, not budgeted?
* [ ] Does `Revenue = Spending + Deficit/Surplus`?
* [ ] Does Revenue and Spending match the audited reports?
* [ ] Gut check: Do the groupings make sense? Are small amounts better grouped together? 
* [ ] Gut check: Is the level of granularity reasonable? Should we collapse the number of levels? 

## Further examples
### Toronto/Municipal
The actual spending and revenue data for Toronto was available from 2 resources:
* Resource 1: https://www.toronto.ca/city-government/budget-finances/city-finance/annual-financial-report/
* Resource 2: https://open.toronto.ca/dataset/revenues-and-expenses/

The key difference and benefit of using both the sources was the breakdown it provided. Resource 1 had good breakdowns on revenue side which were not available in Resource 2, whereas Resource 2 had good breakdowns on Expense side.

Though using two resources had its own problems as some of the numbers did not match. For example, Transporation expense as per R1 was 4460 mil vs 4518.46 in R2. Total operational revenue in both resources was 18202 mil but the expense total in the final graph had to be adjusted to 16567.19 as compared to 16186 as reported in R1.
