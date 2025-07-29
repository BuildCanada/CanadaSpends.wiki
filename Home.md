# How to build your own spending visualization

Here's how to create a [visualization](https://canadaspends.com/spending) for your province or city. At a high-level:

1. Find the data source
2. Turn the data into a usable format if needed
3. Create the visualization
4. Verify the data

## Context
Visualizations are built based on revenue (what the government makes) and expenses (what the government spends). We want to provide an interesting visualization to people, so we look to get as granular as we can, particularly on the spending side. That is, you'll notice that we go 2-4 levels "deep" on spending.

Visualizations are built on actual data, not budgeted. That is, what did the government actually spend in the previous fiscal year, not what did they plan to spend. Fiscal years seem to run from April 1 to March 31, with some months after to prepare and release this information. As of writing this in July 2025, the most recent actual data available is for the 2023-2024 fiscal year, that ended in Mar 2024. 


## Find the data source
These are typically found in the government's public accounts. These are publicly available and you can search for them. Here's where we found [federal](https://www.canada.ca/en/public-services-procurement/services/payments-accounting/public-accounts/2024.html) and [Ontario](https://www.ontario.ca/page/public-accounts-ontario-2023-24).

On these sites, we are typically looking for two things: (1) granular spending data and (2) audited reports:

1. Granular spending data – As mentioned, we are looking for as granular spending data as we can. [Here](https://www.ontario.ca/page/public-accounts-ontario-2023-24#section-3) is where we found they broke down line-by-line expense by each Ministry for Ontario.
2. Audited reports – These are the final reports that are audited and put together by an independent third party. We treat these as the source of truth for what the final numbers should be. [Here](https://www.ontario.ca/page/public-accounts-2023-24-annual-report) is the example for Ontario, specifically we looked at the `Consolidated Financial Statements` [here](https://www.ontario.ca/page/public-accounts-2023-24-consolidated-financial-statements).

For Ontario, you'll notice that the Annual Report reports figures by sector (i.e. health-related expenses) whereas the line-by-line expenses are by ministry (i.e. Ministry of Health). You can't directly compare and contrast these two.

We had to dig in to find audited reports that reported expenses by Ministry (`Schedule 4: Expense by Ministry` in the Consolidated Financial Statements). This let us compare. Treating audited numbers as the source of truth, we added an `Unreported` line item to every ministry to make the numbers add up. See spreadsheet [here](https://docs.google.com/spreadsheets/d/13IXbEx_Lu9FxYSOZkM9BHzHDICauj3TyRXfiGQHHnTU/edit?gid=1120240224#gid=1120240224) where we infilled the numbers. We're not sure why the numbers are different, presumably it's because one is audited whereas the expenses reported by each Ministry is not.

## Turn the data into a usable format
If you're lucky, the data will already come in a CSV or JSON format. If it's published in a PDF, then you'll need to extract the data.


## Create the visualization
You can create a script (or ask an LLM to do it) to create the Sankey visualization. Use the examples from [federal](https://github.com/BuildCanada/CanadaSpends/blob/main/src/components/Sankey/index.tsx) or [Ontario](https://github.com/BuildCanada/CanadaSpends/blob/main/data/ontario/sankey.json) for reference.

## Verify the data
* [ ] Does `Revenue = Spending + Deficit/Surplus`?
* [ ] Does Revenue and Spending match the numbers reported in the audited reports?
* [ ] Gut check – do the groupings make sense? Are there too many small figures that should be grouped together? 
* [ ] Gut check – does the level of granularity make sense? Do we need to collapse the number of levels? 

## FAQ
**What if the line-by-line expenses don't match the numbers in the audited reports?**
