# Data Analysis

This folder has the notebook we used to clean and analyze the health insurance premium data.

## Notebook

### `Data Analysis - Premiums per state.ipynb`

The notebook works through the analysis in this order:

1. **Premiums by state (KFF data):** loads the 2027 benchmark premiums, cleans the dollar values, sorts the states from highest to lowest, and makes a bar chart of every state.
2. **Loading the rate file:** opens the 2026 CMS Rate Public Use File straight from the zip, checks its size (2,235,761 rows × 20 columns), and counts missing values.
3. **Cleaning:** keeps the 9 columns we need: year, state, insurer, plan, rating area, tobacco, age, individual rate and tobacco rate.
4. **Rates by state:** finds the average monthly rate in each of the 30 states in the file and charts them.
5. **Rates by age:** keeps adults aged 21 to 64 and charts how the average rate rises with age.
6. **West Virginia:** compares the average rate in each of the state's 11 rating areas, then compares West Virginia with the dataset average.
7. **Nebraska:** the same comparison for Nebraska's 4 rating areas.
8. **Iowa:** the same comparison for Iowa's 7 rating areas.

## Main Results

| State | Average monthly rate (2026 rate file) | Cheapest rating area | Most expensive rating area |
|---|---|---|---|
| West Virginia | $1,141 | about $1,008 (Areas 6 & 7) | $1,253 (Area 5) |
| Nebraska | $878 | $799 (Area 1) | $951 (Area 3) |
| Iowa | $550 | $479 (Area 2) | $614 (Area 4) |

The average across every plan in the dataset is about $560 a month.

## Tools

- Python
- pandas
- matplotlib
- seaborn
- zipfile

## How to Run

Run the cells from top to bottom. The notebook reads data from `../data/`, so keep the folder structure the same.
