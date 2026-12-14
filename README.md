# Registered agent prices and LLC state fees (US), with a dated change log

Open data on what an LLC pays for a registered agent in the United States: national provider prices (year 1, renewal, 3-year total), every state's LLC filing fee and recurring state fee, and a dated log of price and fee changes.

Maintained by [RegisteredAgentCost.com](https://registeredagentcost.com/). The live version, with methodology and per-state pages, is the [Registered Agent Price Tracker](https://registeredagentcost.com/registered-agent-price-tracker/) and the [registered agent cost by state hub](https://registeredagentcost.com/states/).

**Provider prices last verified: December 5, 2026** (Registered Agents Inc: November 20, 2026). **State fees: per-row date in `state_fees.csv`** (November 15 to December 3, 2026).

## Files

| File | Rows | What it contains |
|---|---|---|
| `providers.csv` | 6 | Northwest Registered Agent, Harbor Compliance, Bizee, ZenBusiness, LegalZoom, Registered Agents Inc: year 1 price and its condition, renewal, 3-year total, multi-state note, last verified date |
| `state_fees.csv` | 52 | All 50 states, Washington DC and Puerto Rico: LLC filing fee, recurring state fee, its frequency (annual, every 2 years, none), notes, year 1 total with a $125 registered agent, last verified date, source page |
| `price_changes.csv` | 12 | Dated changes, newest first: provider price changes plus state fee, state tax and federal rule changes that affect what an LLC pays |

## Current provider prices

| Provider | Year 1 | Renewal | 3-year total |
|---|---|---|---|
| Northwest Registered Agent | $125 | $125/yr | $375 |
| Harbor Compliance | $99 (new customers) | $159/yr | $417 paid annually, $297 prepaid |
| Bizee | $0 with Bizee formation ($149 standalone) | $149/yr | $298 with formation, $447 standalone |
| ZenBusiness | $199 ($99 with switch or formation offer) | $199/yr | $597, or $497 with the offer |
| Registered Agents Inc | $200 | $200/yr | $600 |
| LegalZoom | $249 | $249/yr | $747 |

## 2026 so far

- Bizee's renewal rose from $119 to $149 a year (May 13, 2026), up 25%.
- Harbor Compliance's renewal rose from $149 to $159 a year (first recorded November 15, 2026), up 7%.
- Northwest has stayed at $125 a year since the log began in April 2026.
- State fees moved too: Kansas cut its online LLC filing fee from $160 to $85, Louisiana raised its filing fee from $100 to $125 and its annual report from $30 to $35, Delaware raised its LLC annual tax from $300 to $400 (first due June 1, 2027), and California cuts a new LLC's first-year tax from $800 to $400 starting in 2027.

## Column notes

- All amounts are US dollars.
- `recurring_state_fee_usd` is the amount per filing. Check `recurring_fee_frequency`: `every_2_years` means the fee is paid once every two years, not each year.
- `year_1_total_with_northwest_usd` is the state LLC filing fee plus a $125 registered agent. It excludes the recurring fee, publication costs and optional services.
- Notes such as franchise tax minimums, late fees and publication requirements are in `recurring_fee_note`.

## Method

Provider prices come from each provider's public pricing page. Each row records year 1, the renewal and the 3-year total for the purchase path described. A formation discount or first-year promo stays tied to the eligibility stated on the provider's page. State fees come from each state's Secretary of State or revenue agency fee schedules, as cited on the linked source page. Registered agent fees and state fees are never added together except in the one labeled year 1 column. "First recorded" dates are the dates we observed a change, not dates the companies published. When a number changes, the old value stays in the change log.

## Disclosure

RegisteredAgentCost.com earns affiliate commissions from some providers. Prices are listed the same way whether or not a commission is earned.

## License and citation

Data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). You may reuse it with attribution.

Cite as: RegisteredAgentCost.com, "Registered Agent Price Tracker", prices checked December 5, 2026. https://registeredagentcost.com/registered-agent-price-tracker/

Corrections: open an issue in this repository.

## Also available

- Web view: https://emmettm1.github.io/registered-agent-prices/
- Hugging Face: https://huggingface.co/datasets/RegisteredAgentCost/registered-agent-prices
- Kaggle: https://www.kaggle.com/datasets/registeredagentcost/us-registered-agent-prices-and-llc-state-fees-2026
- Zenodo (archived, citable): https://doi.org/10.5281/zenodo.25199350

