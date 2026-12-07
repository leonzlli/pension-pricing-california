# Longevity and Pension Pricing Across California Counties

How much is the same pension worth in a rich county versus a poorer one?
This project builds life tables for three California counties and prices
an identical lifetime pension in each, to see how differences in longevity
change its value.

## Question
Does the same pension ($1 a year from age 65 for life) cost more in
California counties with higher incomes, because people there live longer?

| County | Income level | Median household income (2020–2024) |
|---|---|---|
| San Francisco | High | $140,970 |
| Sacramento | Middle | $92,175 |
| Fresno | Lower | $74,201 |

Counties stand in for their main cities, because deaths by age are
published by county.

## Data
- **Deaths:** California Department of Public Health, *Death Profiles by County*
  (2014–2024 Final Deaths by Year by County), county of residence, all causes,
  2022 and 2023, ages 65–74, 75–84 and 85+
- **Population:** California Department of Public Health, *Population Estimates
  by Age/Race-Ethnicity/Sex*, Vintage 2026.2, same counties, ages and years
- **Income:** U.S. Census Bureau, QuickFacts, American Community Survey
  5-year estimates (2020–2024)

Deaths and population are summed over 2022 and 2023 for more stable rates.

## Method
All calculations are in Excel (`Pension_Price_by_County.xlsx`).

1. **Death rate:** M = deaths ÷ population, for each age group
2. **Probability of dying:** q = 10M ÷ (1 + 5M) for 10-year groups; q = 1 for 85+
3. **Survivors:** start with ℓ = 100,000 at age 65; next ℓ = ℓ × (1 − q)
4. **Person-years lived:** L = 5 × (ℓ now + ℓ next); for 85+, L = ℓ ÷ M
5. **Pension price (annuity value):** Σ (L ÷ ℓ₆₅) × 1 ÷ 1.03^t,
   where t is the years from age 65 to the middle of each age group

Check: with no discounting, the same sum equals life expectancy at 65.

## Results
![Pension price by county](Price of $1_year for life at 65 (3% interest).png)

| County | Life expectancy at 65 | Pension price (3%) | vs. Fresno |
|---|---|---|---|
| San Francisco | 22.2 years | 15.50 | +18.0% |
| Sacramento | 18.9 years | 13.72 | +4.5% |
| Fresno | 17.8 years | 13.13 | — |

- The same pension is worth **18% more in San Francisco** than in Fresno,
  because 65-year-olds there live about 4 years longer.
- **Sacramento** has much higher income than Fresno but is only 4.5% more
  expensive, so income alone does not explain the pattern.

### Sensitivity to the interest rate
| County | 1% | 3% | 5% |
|---|---|---|---|
| San Francisco | 19.56 | 15.50 | 12.58 |
| Sacramento | 16.88 | 13.72 | 11.37 |
| Fresno | 16.03 | 13.13 | 10.95 |
| **SF vs. Fresno** | **+22.0%** | **+18.0%** | **+14.9%** |

San Francisco is the most expensive at every rate. The gap is larger at
low rates, because distant payments, where San Francisco's extra survivors
are, are discounted less.

## Why it matters
Programs like Social Security pay everyone by the same rules. Retirees in
shorter-lived places get less value from the same contributions, and in
effect help fund longer-lived retirees elsewhere.

## Limitations
- Shows that income and longevity go together, not that income causes longer life
- Counties also differ in age mix, population and access to health care
- 2022 includes COVID-era deaths
- Only 10-year age groups; both sexes combined; one fixed interest rate

## Next steps
- Add more years and all 58 California counties
- Separate men and women; use 5-year age groups
- Model mortality improvement over time

## Files
| File | Description |
|---|---|
| `Pension_Price_by_County.xlsx` | Excel model: life tables and pension prices |
| `Project_Record` | Thought Process of the Project |
| `Demog110_Writeup.pdf` | Project write-up |
| `Demog110_Slides.pdf` | Presentation slides |

## About
Final project for Demography 110 (Introduction to Population Analysis),
UC Berkeley, Fall 2026. Author: Zhuolang Li.
