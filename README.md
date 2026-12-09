# Three Months of Murder: How South African News Media Represent Murder

MA research (University of the Witwatersrand, 2025) comparing how murder is reported in South African news with what official police statistics show.

## The question

News coverage shapes what the public believes about crime and which policies it supports. If some victims are reported far more often than others, the public picture of murder can be badly distorted. This study asks: **which murders make the news, and how does that compare with reality?**

## Approach

- Built a database of murder incidents reported in South African news media over three months, including a cleaned set of unique incidents (one row per murder, even when several outlets covered it).
- Compared the profile of reported murders, including victim demographics, with South African Police Service (SAPS) murder statistics.
- Analysed the data in R:
  - data cleaning, descriptive statistics and visualisation;
  - chi-square tests, to check whether differences between news coverage and official statistics are bigger than chance;
  - logistic and linear regression;
  - text mining and sentiment analysis of the news coverage.

## Main finding

News coverage does not mirror reality. Some groups of victims are clearly over-reported and others under-reported compared with SAPS statistics, which skews the public's picture of who is at risk.

## Code and data

- `analysis.Rmd` is the full R Markdown analysis (sections 1 to 23: descriptive statistics, chi-square tests, media-attention analysis, time lag, text mining, the SAPS comparison and regression models).
- The data sets are **not** included, because the news database contains details about real victims. The code expects three Excel files in the same folder:
  - `news_database.xlsx` - one row per news report
  - `news_database_unique_incidents.xlsx` - one row per murder incident
  - `SAPS_statistics.xlsx` - SAPS murder counts by province (Jan-Mar 2023)

The data are available to examiners and researchers on request.

**Tools:** R (dplyr, ggplot2, readxl, tidytext), statistical testing, regression, text mining.

Author: Inonge Lupinda
