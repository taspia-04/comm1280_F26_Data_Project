# Same Coverage, Different Price

## Data-Driven Pricing in U.S. Insurance

**Frema Boateng, Mariama Njie and Taspia Iqbal | COMM 1280: Data Science for Communication | University of Pennsylvania | Fall 2026**

## Project Overview

Data-driven pricing is when companies use data to decide what to charge, instead of charging everyone the same price. You see it when an Uber costs twice as much in the rain, or when a flight gets more expensive every time you check it.

Our project looks at how this works in insurance. We focused mostly on **health insurance**, where the law limits what insurers can use to set your price. Under the Affordable Care Act (ACA), marketplace plans can only change price based on age, location, tobacco use, plan type and family size. We then compared it with **auto insurance**, where companies can use a lot more data about where and how you drive.

Even with those limits, we found that where you live and how old you are can change your health insurance premium by hundreds of dollars a month.

## Final Deliverables

- [**Creative output: Insurance website (PDF)**](data_story/COMM1280Project.pdf): our final four-page website covering insurance premiums, health insurance, auto insurance, and references and AI disclosure. You can also see each page as an image in [`data_story/creative_output/`](data_story/creative_output/).
- [**Data story**](data_story/data_story.md): a short write-up of what we found, with the charts from our analysis.
- [**Data analysis notebook**](data_analysis/): how we cleaned and analyzed the premium data.
- [**Data**](data/): the datasets we used and what is in each one.
- [**Presentations**](presentations/): our initial presentation, project update and final deck.

## Research Questions

1. How much do health insurance premiums differ from state to state?
2. How much do age and location change what people pay?
3. Why do West Virginia, Nebraska and Iowa pay such different prices? What role might income, health, competition between insurers, and state policy play?
4. How does auto insurance pricing compare, since companies can use more data about where and how people drive?

## Key Findings

1. **Where you live matters a lot.** In 2027, the average benchmark plan for a 40-year-old costs $486 a month in New Hampshire and $1,313 in Vermont. The U.S. average is $703.
2. **Age matters too.** In the 2026 rate data, the average monthly rate goes from about $375 at age 21 to over $1,000 by the early 60s. That's close to the ACA's limit, which lets insurers charge older adults up to three times more.
3. **West Virginia pays the most of our three states.** Its average rate in our dataset is about $1,141 a month, around twice the average of about $560 across all plans in the dataset. KFF's 2027 benchmark for West Virginia is $1,185.
4. **Prices change within a state, too.** West Virginia's 11 rating areas range from about $1,008 to $1,253. Nebraska's four range from $799 to $951, and Iowa's seven range from $479 to $614.
5. **Next-door neighbors can pay very different prices.** Nebraska's 2027 benchmark is $780 and Iowa's is $528, even though the two states have almost the same median income and similar health rankings. West Virginia has only two insurers on its marketplace, while Nebraska has five and Iowa has six. Fewer insurers often means higher prices, but our data can't prove that this is the cause.
6. **Auto insurance is priced by territory.** Companies set rates by state, city and county. Population density, miles driven and disposable income all affect what people pay. In our focus states, Florida pays the most, Maine the least, and Pennsylvania is in the middle.

These are comparisons and patterns, not proof of cause and effect. See the limitations section in the [data story](data_story/data_story.md).

## Data Sources

- [KFF: Marketplace Average Monthly Benchmark Premiums (2027)](https://www.kff.org/affordable-care-act/state-indicator/marketplace-average-benchmark-premiums/)
- [Centers for Medicare & Medicaid Services: Rate Public Use File, plan year 2026 (data.HealthCare.gov)](https://data.healthcare.gov/)
- [Federal Highway Administration: 2025 NextGen National Household Travel Survey](http://nhts.ornl.gov)
- National Association of Insurance Commissioners (NAIC): auto insurance premium data used in the auto insurance section of our website

Background sources (KFF, U.S. Census Bureau, America's Health Rankings and others) are listed in the [data story](data_story/data_story.md#references).

## Repository Structure

| Folder | What's in it |
|---|---|
| [`data/`](data/) | Raw datasets: KFF premiums by state, CMS 2026 rate file, travel survey data |
| [`data_analysis/`](data_analysis/) | Jupyter notebook with the data cleaning and analysis |
| [`data_story/`](data_story/) | Data story write-up, charts, and our final website (PDF and page images) |
| [`presentations/`](presentations/) | Initial presentation, project update and final deck |

## How to Run the Analysis

1. Open `data_analysis/Data Analysis - Premiums per state.ipynb` in JupyterHub.
2. The notebook needs `pandas`, `matplotlib` and `seaborn`.
3. It reads the data from the `data/` folder using relative paths (`../data/`). The rate file is read straight from the zip, so you don't need to unzip it. Unzipped, it's about 280 MB, so it takes a minute to load.

## AI Use

- Frema: "I used AI to assist with my code, specifically to help import the ZIP dataset and improve the readability of my Health Insurance Premiums Across the U.S. graph."
- Taspia: "I used AI to help research the topic, find and check sources and numbers, and organize my thoughts."
- We also used AI (Claude) to help draft these README files and the data story write-up, which we reviewed and edited.
