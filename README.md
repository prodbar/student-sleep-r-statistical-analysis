# Student Sleep and Wellbeing Statistical Analysis in R

## Overview

This R Markdown project studies the relationship between sleep habits, emotional wellbeing and academic performance in university students. The analysis includes data cleaning, imputation, exploratory analysis, hypothesis testing, transformations, regression modeling and diagnostic checks.

## Dataset/Source

The dataset contains university student information related to sleep habits, chronotype, GPA, missed classes, cognition score, sleep quality, depression, anxiety, stress, happiness, alcohol use, weekday and weekend sleep patterns and all-nighter status.

The dataset was provided for academic coursework and is not included in this standalone repository.

## Methodology

- Variable type definition.
- Constant and near-constant variable detection.
- Anomalous and inconsistent value checks.
- Missing value analysis and multiple imputation with `mice`.
- Shapiro-Wilk normality testing.
- Box-Cox transformations.
- Pearson correlation.
- Multiple linear regression and residual diagnostics.
- Kruskal-Wallis, ANOVA, Levene and Wilcoxon / Mann-Whitney tests.

## Main Outputs

- R Markdown analysis in `analysis/`.
- Final coursework report in `report/`.
- Statistical conclusions and visual reporting.

## Tools

R, R Markdown, ggplot2, mice, MASS, car, knitr, flextable, reshape2, gridExtra and scales.

## Repository Structure

```text
.
|-- analysis/
|   `-- student_sleep_analysis.Rmd
|-- data/
|   `-- README.md
|-- figures/
|-- report/
|   `-- student_sleep_statistical_analysis.pdf
|-- .gitignore
|-- README.md
`-- requirements.R
```

## Data Availability Note

The raw coursework dataset is intentionally excluded. Keep it local unless publication permission is confirmed.

## How to Run

```r
source("requirements.R")
rmarkdown::render("analysis/student_sleep_analysis.Rmd")
```

Place the local dataset in `data/` before rendering. If the R Markdown references a local logo file, add it locally or remove the include before rendering.

