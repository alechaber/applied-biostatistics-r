# Sudden Infant Death Syndrome in the U.S., 2024

This analysis describes when sudden infant death syndrome (SIDS) deaths occur and which birth and family characteristics are associated with them. It uses 1,350 SIDS deaths among 3,628,934 live births.

## Findings

- **Rate:** 37.2 SIDS deaths per 100,000 live births, or 6.73% of all infant deaths.
- **Birthweight:** Infants who died of SIDS weighed 254 g less on average than other infants (95% CI 223 to 285 g), within the 900 to 4,199 g classes that CDC reports.
- **Twins:** In 41 twin pairs where one twin died of SIDS, neither the paired t-tests nor the sign tests showed that the SIDS twin tended to be lighter.
- **Strongest crude associations:** Maternal education of 9th to 12th grade with no diploma, compared with a bachelor's degree or higher (OR 10.78, 95% CI 8.61 to 13.51), and a father aged 15 to 19, compared with 30 to 34 (OR 6.02, 95% CI 4.59 to 7.89).

![Cumulative birthweight distribution](figures/birthweight_ecdf.png)

The odds ratios are unadjusted and show association, not cause.

## Handling suppressed counts

CDC hides counts from 1 to 9, which removes 894 of the 1,350 SIDS deaths from the day-of-age table. The report puts worst-case bounds on the mean age at death instead of treating hidden days as zero. The full mean lies between 67.3 and 229.8 days, while the visible days alone give 63.2.

## Run it

The analysis expects CDC WONDER exports and a twin birthweight table in `data/`, which are not included. The file names are in the R Markdown source.

```r
install.packages(c("rmarkdown", "dplyr", "tidyr", "ggplot2", "patchwork", "knitr", "scales"))
rmarkdown::render("sids_epidemiology.Rmd")
```

## Data source

CDC WONDER, Linked Birth / Infant Death Records, 2017-2024 Expanded, National Center for Health Statistics.
