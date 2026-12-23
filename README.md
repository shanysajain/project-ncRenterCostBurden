# Project: Spatial Analysis of Renter Cost Burden in North Carolina

## What Explains Renter Cost Burden Across North Carolina?

A spatial analysis of 1,834 NC census tracts using ACS 5-year data (2019–2023), built in R.

- **Data:** Pulled Census data via API for 2,672 tracts; screened out unreliable estimates using margins of error
- **Regression:** Household income is the strongest predictor of rent burden; college enrollment and unemployment also raise it
- **Hot spots:** Getis-Ord Gi* found 72 high-burden and 79 low-burden clusters, mostly in student and urban-core areas
![Hot spots of renter cost burden](hotspot-map.png)

[View full report](https://shanysajain.github.io/nc-renter-cost-burden/) · [View R code](analysis.Rmd) 

*Course project, Introduction to Spatial Data Science, UNC-Chapel Hill (Nov 2026)*
