# Groundwater Quality Analysis – Kisumu, Kenya

## Project Overview

This project analyses groundwater quality measurements collected from 73 water sources across nine areas in Kisumu, Kenya, in 2014. The analysis uses R and R Markdown to assess selected chemical and microbiological indicators, explore geographical patterns, and examine relationships between water-quality variables.

The project is an independent analysis of the publicly available dataset cited below. The findings describe the sampled sources and sampling period; they should not be interpreted as a current assessment of all groundwater in Kisumu.

## Research Objectives

- Assess the distribution of selected groundwater quality indicators.
- Identify samples exceeding the screening thresholds used in the analysis.
- Compare selected water-quality measurements across sampled areas.
- Examine correlations between microbiological and chemical indicators.
- Explore differences between water-source categories, while considering the very unequal group sizes.

## Dataset

The dataset contains 73 observations and 12 variables, covering nine areas in Kisumu. Sampling took place from 23 February to 4 March 2014.

Variables include area and well identifiers, sampling date, free chlorine, turbidity, nitrate, chloride, sulphate, fluoride, phosphate, thermotolerant coliforms (TTC), and source type.

**Source:**  
Pedley, S., Okotto-Okotto, J., Okotto, L., Price, H., & Wright, J. (2014). *Groundwater microbiology and chemistry of shallow wells, boreholes and springs in Kisumu, Kenya in 2014*. NERC Environmental Information Data Centre. https://doi.org/10.5285/4062e6d9-2e90-4775-87f1-179dea283ef1

## Methods and Tools

The analysis was conducted in **R**, using **RStudio** and **R Markdown**. Methods included:

- Data inspection and cleaning, including conversion of the dataset's `-999` not-measured codes to missing values.
- Descriptive statistics and summaries by area and source type.
- Screening of measured concentrations against the thresholds stated in the report.
- Outlier exploration using the interquartile range (IQR) approach.
- Spearman rank correlation analysis.
- Kruskal–Wallis tests for comparisons across source categories.
- Visualisation and reproducible report generation with R Markdown.

Missing values were retained as missing rather than treated as zero. Correlation analysis focused on the hand-dug well observations, and source-type comparisons were interpreted cautiously because some categories contained very few observations.

## Selected Findings

The following results are from the analysed 2014 sample:

| Indicator | Result |
|---|---:|
| Fluoride above 1.5 mg/L | 14 of 73 samples (19.18%) |
| Nitrate above 10 mg/L | 6 of 73 samples (8.22%) |
| Chloride above 250 mg/L | 3 of 73 samples (4.11%) |
| Samples with TTC detected | 73 of 73 (100%) |

- Fluoride exceedances were recorded in Bandani, Kisumu Central, Migosi, Nyamasaria, and Rabuor. Some area percentages are based on very small sample counts.
- All three chloride exceedances were recorded in Bandani.
- No tested correlation with TTC remained statistically significant after multiple-comparison adjustment.
- Kruskal–Wallis tests did not identify statistically significant differences in the four tested chemical parameters across source categories. Interpretation is limited by the strongly unbalanced group sizes.

These are sample-specific analytical findings, not evidence of causation or a present-day water-safety determination.

## Repository Contents

The repository is intended to contain the reproducible analysis source, dataset (where redistribution is permitted), generated report, and supporting figures. Files will be added as they are committed.

## Limitations

- The data were collected in 2014 and do not describe current conditions.
- The sample contains 73 observations across nine areas, with unequal sample sizes.
- Some variables contain missing observations.
- The reported thresholds are used as screening benchmarks in this analysis; the results are not a formal regulatory compliance assessment.
- TTC detection indicates faecal contamination risk but does not identify specific pathogens or establish a clinical health outcome.
- Statistical associations do not establish causation.

## Reproducibility

The analysis was prepared in R Markdown. To reproduce it, open the `.Rmd` file in RStudio, ensure the required R packages are installed, and render the document. The data file should be placed in the relative location expected by the R Markdown source.

## Author

**Elkanah Odhiambo Ogola**

## Data and Licensing

The underlying dataset is published by the NERC Environmental Information Data Centre. Please consult the dataset record and its stated licence before redistributing the original data. This repository documents an independent analysis of that dataset.
