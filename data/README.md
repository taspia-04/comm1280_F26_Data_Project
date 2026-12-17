## Data files for COMM1280 Final Data Project

# Data

This folder has the datasets we used for our project.

## Files

| File | Source | What it is |
|---|---|---|
| `Premiums per state` | KFF | Average monthly benchmark premium in each state for 2027. This is a CSV file even though it has no `.csv` ending. |
| `Insurance Rates_PUF.csv.zip` | Centers for Medicare & Medicaid Services (CMS) | 2026 Rate Public Use File: every plan's monthly rate by state, rating area, age and tobacco use |
| `csv.zip` | Federal Highway Administration | 2025 NextGen National Household Travel Survey (NHTS) data, used as background for the auto insurance section |

## 1. KFF: Marketplace Average Monthly Benchmark Premiums

https://www.kff.org/affordable-care-act/state-indicator/marketplace-average-benchmark-premiums/

- **Year:** 2027
- **What it measures:** the average monthly premium of the benchmark plan, which is the second-lowest-cost silver plan, for a 40-year-old before any financial help
- **Rows:** 52 (the U.S., the 50 states and Washington, D.C.)
- **Columns:** `Location`, `Average Benchmark Premium`
- **Note:** the first two lines of the file are a title and timeframe, and the last few lines are notes, so the notebook uses `skiprows=2` and drops rows with no premium.

## 2. CMS: Rate Public Use File (plan year 2026)

https://data.healthcare.gov/

- **Size:** 2,235,761 rows and 20 columns. That's about 280 MB unzipped, which is why it's stored as a zip.
- **Coverage:** the 30 states that use HealthCare.gov. States that run their own marketplace, like Pennsylvania, New York, Vermont and California, are **not** in this file.
- **Columns we kept:** `BusinessYear`, `StateCode`, `IssuerId`, `PlanId`, `RatingAreaId`, `Tobacco`, `Age`, `IndividualRate`, `IndividualTobaccoRate`
- **Columns we dropped:** the couple and family rate columns, which were almost entirely empty (2,235,432 missing values each), plus import and date fields we didn't need.

## 3. FHWA: 2025 NextGen National Household Travel Survey

http://nhts.ornl.gov

The zip has the survey's household (`hhpub.csv`), person (`perpub.csv`), trip (`trippub.csv`), vehicle (`vehpub.csv`) and long-distance trip (`ldtpub.csv`) files, plus survey weights and a citation sheet (`Citation.pdf`). We used it as background on how much people drive, which ties into the auto insurance section of our website.

> Federal Highway Administration. (2025). *2025 NextGen National Household Travel Survey Core Data*. U.S. Department of Transportation, Washington, DC. Available online: http://nhts.ornl.gov

## Cleaning Steps

- **KFF file:** renamed `Location` to `State` and `Average Benchmark Premium` to `Premium`, removed the `$` signs, changed the premiums to numbers, and dropped the notes rows.
- **Rate file:** kept the 9 columns listed above. For the age analysis, we kept only numeric ages from 21 to 64. This removes the `0-14` child rows and the `Family Option` rows.

## Limitations

- **The two premium datasets measure different things.** KFF reports one benchmark plan for a 40-year-old. Our rate-file averages include every plan, every age and every tobacco option. That's why the rate-file numbers, like about $560 overall, don't match KFF's numbers, like $703 for the U.S.
- **Some state averages look too low.** Michigan comes out to about $181 and Hawaii to about $298. This is likely because the rate file includes plans like dental-only coverage that cost much less than regular health plans. Comparing states at one age, like 40, would be a fairer test.
