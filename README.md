# Mental-Distress-Across-US-Counties

**County-Level Mental Distress Analysis: Examining the Association Between Healthcare Access, Socioeconomic Conditions, and Mental Health Across the United States**

## Overview

This project examines how healthcare access and socioeconomic conditions are associated with the prevalence of frequent mental distress across U.S. counties. Using data from CDC PLACES, County Health Rankings, and the USDA Rural-Urban Continuum Codes, a custom analytic dataset was constructed containing 2,957 county observations.

The analysis investigates five predictors: mental health provider availability, primary care physician availability, uninsured population, child poverty, and educational attainment. Multiple linear regression, model diagnostics, sensitivity analyses, and geographic analysis were conducted to better understand these relationships and identify patterns in county-level mental distress.

## Objective

- Examine the relationship between healthcare access, socioeconomic conditions, and frequent mental distress across U.S. counties.
- Identify which socioeconomic and healthcare access variables have the strongest associations with mental distress.
- Investigate whether urban/rural classification contributes to explaining differences in mental distress.
- Examine geographic patterns and state-level differences in model residuals.
- Evaluate model assumptions, robustness, and potential limitations.

## Data Sources

- [**CDC PLACES 2025**](https://data.cdc.gov/500-Cities-Places/PLACES-Local-Data-for-Better-Health-County-Data-20/swc5-untb/data_preview) — Age-adjusted prevalence of frequent mental distress.
- [**County Health Rankings 2025**](https://www.countyhealthrankings.org/health-data/methodology-and-sources/data-documentation) — Healthcare access and socioeconomic predictors.
- [**USDA Rural-Urban Continuum Codes 2023**](https://www.ers.usda.gov/data-products/rural-urban-continuum-codes) — Urban and rural county classifications.

Datasets were merged using county FIPS codes to create a unified analytic dataset.

## Tools & Skills

- R and RStudio
- Data cleaning, merging, and preprocessing
- Exploratory data analysis (EDA)
- Multiple linear regression
- Pearson correlation analysis
- HC3 heteroscedasticity-robust standard errors
- Variance inflation factor (VIF) analysis
- Spatial autocorrelation and Moran's I
- State fixed-effects modeling
- Sensitivity and robustness analysis
- Geographic data visualization
- Statistical communication and presentation

## Methodology

- Combined three public health and socioeconomic datasets using county FIPS codes.
- Conducted exploratory data analysis to examine variable distributions and bivariate relationships.
- Developed a multiple linear regression model using five healthcare access and socioeconomic predictors.
- Evaluated regression assumptions, including linearity, normality, constant variance, and multicollinearity.
- Applied HC3 robust standard errors to account for mild heteroscedasticity.
- Conducted sensitivity analyses to evaluate urban/rural classification and missing data.
- Investigated spatial autocorrelation using Moran's I.
- Incorporated state fixed effects to account for differences between states.

## Key Insights

- Socioeconomic factors demonstrated the strongest associations with frequent mental distress.
- Child poverty was positively associated with mental distress, while educational attainment was negatively associated.
- The multiple regression model explained approximately 56.3% of the variation in county-level mental distress.
- Mental health provider availability was not statistically significant after adjusting for the other predictors.
- The uninsured population coefficient reversed direction after controlling for other socioeconomic and healthcare access variables.
- Urban/rural classification contributed virtually no additional explanatory power to the primary model.
- Adding state fixed effects increased the model's R² from approximately 56% to 82% and reduced spatial autocorrelation.
- Missing healthcare provider data disproportionately affected rural counties.

## Limitations

- Observational data cannot establish causation.
- County-level associations may not reflect individual experiences.
- Missing healthcare provider data disproportionately affected rural counties.
- Unmeasured socioeconomic and healthcare access factors may influence results.
- Spatial autocorrelation remained present even after accounting for state differences.

## Future Research

- Explore spatial regression models to better account for relationships between neighboring counties.
- Incorporate additional socioeconomic and healthcare access predictors.
- Conduct longitudinal analysis to examine changes in mental distress over time.
- Investigate missing healthcare provider information, particularly in rural counties.

## Files

- [**Mental Distress Project.qmd**](https://github.com/JesseKrinetz/Mental-Distress-Across-U.S.-Counties/blob/main/Mental%20Distress%20Project.qmd) — R code used for data cleaning, statistical analysis, modeling, and visualization.
- [**Mental Distress Across U.S. Counties.pdf**](https://github.com/JesseKrinetz/Mental-Distress-Across-U.S.-Counties/blob/main/Mental%20Distress%20Across%20U.S.%20Counties.pdf) — Final capstone presentation summarizing methodology, results, and implications.

## Conclusion

County-level mental distress is associated with a combination of socioeconomic conditions, healthcare access, and geographic context. The findings highlight the importance of examining socioeconomic factors alongside healthcare accessibility when investigating community mental health and identifying areas for further public health research.
