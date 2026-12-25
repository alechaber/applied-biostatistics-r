# Recovery after Traumatic Brain Injury

How do injury severity, age and sex relate to function, employment, disability and survival after inpatient rehabilitation? This analysis follows 11,899 participants injured between 2005 and 2018 through years 1, 2 and 5.

## Findings

- **Function:** Functional Independence Measure (FIM) scores rose by a mean of 38.3 points from admission to discharge (95% CI 38.0 to 38.7, n = 11,627).
- **Employment:** Among working-age adults employed before injury with a recorded status, 43.1% were competitively employed at year 1. Each extra 10 points of discharge FIM was associated with 1.53 times the odds of employment (95% CI 1.48 to 1.58).
- **Disability:** A severe Glasgow Coma Scale (GCS) category was associated with Disability Rating Scale scores 1.28 points higher than a mild one (95% CI 1.11 to 1.46).
- **Survival:** Unadjusted survival was lowest in the mild GCS group. That group was also much older (median age 59 against 32 in the severe group), and I found no evidence of a difference after adjusting for age and sex.

![Employment at year 1 by group](figures/employment_by_group.png)

![Kaplan-Meier survival by GCS category](figures/kaplan_meier_gcs.png)

These are associations, not causal effects. The cohort has no comparison group and includes only people who reached inpatient rehabilitation.

## Methods

Cohort audit and record linkage, paired t-test, linear and log-linear regression with interaction tests, Wilson intervals, logistic regression, linear mixed models with a random intercept, Kaplan-Meier curves, log-rank test, and Cox proportional hazards with a proportionality check.

## Run it

The analysis expects `data/tbims_baseline.csv` and `data/tbims_followup.csv`, which were prepared for the course and are not included.

```r
install.packages(c("rmarkdown", "dplyr", "tidyr", "ggplot2", "knitr", "nlme", "survival"))
rmarkdown::render("tbi_recovery.Rmd")
```

## Data source

Traumatic Brain Injury Model Systems Program. Traumatic Brain Injury Model Systems National Database. Distributed by the TBIMS National Data and Statistical Center. DOI [10.17605/OSF.IO/A4XZB](https://doi.org/10.17605/OSF.IO/A4XZB).
