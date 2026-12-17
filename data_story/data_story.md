# Same Coverage, Different Price

### What decides how much you pay for insurance?

Two people can buy the same kind of health insurance plan, at the same age, and pay completely different prices. The only difference is the state they live in.

This is part of something called **data-driven pricing**: companies using data to decide what to charge instead of giving everyone the same price. You've probably seen it before. An Uber costs more when it's raining, and a flight gets more expensive the more people search for it. We wanted to know how much this happens with insurance, something people actually need.

## Health insurance has rules, but prices still vary a lot

Health insurance is different from most things you buy. Under the Affordable Care Act, insurers selling marketplace plans can only change your price based on five things: **age, location, tobacco use, plan type and family size**. They can't charge you more for being sick. Even with those rules, location and age still make a big difference.

![Benchmark premiums by state](figures/01_benchmark_premiums_by_state.png)

In 2027, the average benchmark plan for a 40-year-old costs **$486 a month in New Hampshire** and **$1,313 in Vermont**. That's almost three times as much for the same kind of coverage. The U.S. average is $703.

Part of that gap comes from state rules. Vermont and New York are the only states that don't let insurers charge by age, so everyone pays the same rate. That rate is higher than what a 40-year-old would pay somewhere else.

## Getting older costs more

![Rate by age](figures/03_rate_by_age.png)

Using the 2026 rate data from HealthCare.gov, we looked at how the price changes with age. The average monthly rate stays around **$375 for people in their early 20s** and rises to more than **$1,000 by the early 60s**. That's close to the ACA's limit, which lets insurers charge older adults up to three times more than younger adults.

## A closer look at three states

We picked three states to compare: **West Virginia**, which has one of the highest prices in the country, and **Nebraska and Iowa**, two neighboring states with very different prices.

### West Virginia: about twice the average

![West Virginia rating areas](figures/04_west_virginia_rating_areas.png)

West Virginia's average rate in our dataset is about **$1,141 a month**, roughly twice the dataset average of about $560. Prices also change depending on where you live in the state. Rating Area 5 averages $1,253, while Rating Areas 6 and 7 average about $1,008.

### Nebraska: higher everywhere

![Nebraska rating areas](figures/06_nebraska_rating_areas.png)

Nebraska's average is about **$878 a month**. All four of its rating areas are above the dataset average, from $799 in Rating Area 1 to $951 in Rating Area 3.

### Iowa: close to average

![Iowa rating areas](figures/08_iowa_rating_areas.png)

Iowa's average is about **$550 a month**, just under the dataset average. Its most expensive rating area ($614) costs about 28% more than its cheapest ($479).

## Why are the prices so different?

Our data shows *that* prices differ, but not *why*. To understand more, we looked at other information about each state.

| | West Virginia | Nebraska | Iowa |
|---|---|---|---|
| 2027 benchmark premium (age 40) | $1,185 | $780 | $528 |
| Median household income | $60,798 | $76,376 | $75,501 |
| Health ranking (out of 50) | 46th | 20th | 17th |
| Insurers on the marketplace | 2 | 5 | 6 |

**Who lives there.** West Virginia has a lower median income than the other two, ranks near the bottom for health, and is one of the oldest states (median age 43, compared with 39.1 for the U.S.). More than half of West Virginians live in rural areas. Older, lower-income and less healthy populations tend to need more care, and insurers price that in.

**Competition.** West Virginia has only two insurers on its marketplace, compared with five in Nebraska and six in Iowa. When fewer companies compete, prices usually go up.

**Politics and policy.** All three states had Republican governors when 2027 prices were set, so party alone doesn't explain the gap. All three have also expanded Medicaid. West Virginia and Iowa did it in 2014, and Nebraska voters approved it themselves in 2018 after lawmakers turned it down for years.

The most interesting case is **Nebraska and Iowa**. They're neighbors with almost the same income and similar health rankings, but Nebraskans pay about $250 more a month for a benchmark plan. Our data can't fully explain that, which would be a good question for future research.

## How auto insurance compares

Auto insurance works differently. Companies can use far more data about you and where you live. Many now use **territorial ratemaking**, which sets prices by state, city and county instead of relying only on past claims. Some even use **telematics**, which tracks how you brake, speed and drive.

We compared Florida, Pennsylvania and Maine using data from the National Association of Insurance Commissioners. **Florida**, which has dense cities and a lot of driving, had the highest premiums. **Maine**, which is rural and less crowded, had the lowest. **Pennsylvania**, with a mix of big cities and rural areas, was in the middle. Population density, miles driven and disposable income all moved with price.

## What this means

Even in health insurance, where the law limits what companies can use, **where you live and how old you are** still have a big effect on what you pay. In auto insurance, where there are fewer limits, companies can use even more personal data.

For anyone buying insurance, the takeaway is to compare plans every year, ask how your price is set, and know that the same coverage might cost very different amounts somewhere else.

## Limitations

- **The datasets measure different things.** KFF reports one benchmark plan for a 40-year-old. Our 2026 rate-file averages mix every plan, age and tobacco option, so the numbers don't match exactly.
- **The rate file has gaps.** It only covers the 30 states that use HealthCare.gov, so states like Pennsylvania, New York and California aren't in it. Some averages, like Michigan's, look too low, probably because the file also includes cheaper plan types like dental-only plans.
- **These are patterns, not causes.** Income, health, competition and policy line up with price differences, but our analysis can't prove that any one of them causes the difference.

## References

America's Health Rankings. (n.d.). *Poverty in West Virginia* [Data set]. United Health Foundation. https://www.americashealthrankings.org/explore/measures/household_poverty/WV

America's Health Rankings. (n.d.). *Rural population in West Virginia* [Data set]. United Health Foundation. https://www.americashealthrankings.org/explore/measures/pct_rural_b/WV

Ballotpedia. (n.d.). *Nebraska Initiative 427, Medicaid Expansion Initiative (2018)*. https://ballotpedia.org/Nebraska_Medicaid_Expansion_Initiative_(2018)

Ballotpedia. (2026, November 6). *Rob Sand (D) defeated Zach Lahn (R) in the general election for governor of Iowa*. https://news.ballotpedia.org/2026/11/06/rob-sand-d-defeated-zach-lahn-r-in-the-general-election-for-governor-of-iowa/

Federal Highway Administration. (2025). *2025 NextGen National Household Travel Survey core data*. U.S. Department of Transportation. http://nhts.ornl.gov

HealthCare.gov. (n.d.). *How insurance companies set health premiums*. https://www.healthcare.gov/how-plans-set-your-premiums/

HealthInsurance.org. (n.d.). *Why 13 states have the highest health insurance rates*. https://www.healthinsurance.org/?p=21822

Kersey, L. (2026, October 28). On WV's Affordable Care Act marketplace, Peak Health enters, Caresource exits. *West Virginia Watch*. https://www.newsfromthestates.com/node/435033

KFF. (2025). *Median annual household income* [Data set]. https://www.kff.org/other/state-indicator/median-annual-income

KFF. (2026). *Marketplace average monthly benchmark premiums* [Data set]. https://www.kff.org/affordable-care-act/state-indicator/marketplace-average-benchmark-premiums/

KFF. (2026). *Number of insurers participating in the individual health insurance marketplaces* [Data set]. https://www.kff.org/affordable-care-act/state-indicator/number-of-issuers-participating-in-the-individual-health-insurance-marketplace/

National Governors Association. (n.d.). *Gov. Patrick Morrisey*. https://www.nga.org/governor/patrick-morrisey/

U.S. Census Bureau. (2025, June). *Even states like Florida with high median ages have counties younger than the national median*. https://www.census.gov/library/stories/2025/06/young-old-counties.html

U.S. Centers for Medicare & Medicaid Services. (2025). *Rate public use file, plan year 2026* [Data set]. data.HealthCare.gov. https://data.healthcare.gov/

United Health Foundation. (2026). *America's Health Rankings 2025 annual report*. https://www.americashealthrankings.org/learn/reports/2025-annual-report

Wendling, Z. (2026, November 4). Nebraska Gov. Jim Pillen wins reelection. *Nebraska Examiner*. https://www.newsfromthestates.com/node/436731
