## Table of Contents

1. [Overview](#overview)
2. [Dataset](#dataset)
3. [Tech Stack Used for This Project](#tech-stack-used-for-this-project)
4. [Data Cleaning and Preparation](#data-cleaning-and-preparation)
5. [Exploratory Data Analysis](#exploratory-data-analysis)
6. [Findings from This Analysis](#findings-from-this-analysis)


## Overview

Fisheries play an important role in global food systems, livelihoods, and the economy. Understanding how capture production is distributed across countries, species, and geographic regions can help identify major production contributors and changing patterns over time.

This project analyses historical data from 2000 to 2024 to answer the following questions:

1. Which countries contribute the majority of global fish production?
2. What is the difference between oceanic and inland production?
3. Which fish species groups contribute the largest production volumes?
4. Which geographic regions contribute the most to fish production?
5. How has fish production changed over time?
6. Which countries experienced the largest decline in production between 2000 and 2024?

## Dataset

Source: [FAO Fisheries and Aquaculture](https://www.fao.org/fishery/en/)(also available on Kaggle).

- Production values are expressed in tonnes of live weight. For visualisation, values are converted into million tonnes where appropriate.

### Tech Stack Used for This Project

- Python
- Pandas
- Matplotlib
- Seaborn
- Git

## Data Cleaning and Preparation

Some of the data-cleaning and preparation steps performed before the analysis include:

- Checking for duplicates and handling null values and empty columns.
- Renaming columns using snake_case and more readable names.
- Removing unnecessary columns to reduce processing overhead.
- Merging different CSV files into a single, consolidated dataset.
- Filtering the data for the analysis.
- Removing unwanted characters from species group names.
- Feature engineering: creating additional columns to support the analysis, such as the categorisation of water types.

## Exploratory Data Analysis

This analysis includes 10 visualisations to address the research questions:

- Top 10 Countries by Capture Production


![Top 10 Countries by Capture Production](Images/Top10Countries.png)
- Inland vs Oceanic Production Comparison


![Inland vs Oceanic Production Comparison](Images/InlandvsOceanic.png)
- Top 10 Species Groups by Capture Production


![Top 10 Species Groups by Capture Production](Images/Species.png)
- Annual Global Capture Production (2000–2024)


![Annual Global Capture ](Images/AnnualGlobalCapture.png)
- Year-on-Year Growth of Total Production (%)


![Annual Global Capture ](Images/YoY.png)
- Cumulative Capture Production by Geographic Region


![a](Images/Geographic.png)
- Production by Species Usage Category


![a](Images/usage.png)
- Inland vs Oceanic Capture Production Trends


![a](images/InlandVsOceanicTrend.png)
- Global Capture Production Concentration Over Time


![a](Images/Concentration.png)
- Top 10 Countries by Capture Production Decline (2000–2024)


![a](Images/Decline.png)

## Findings from This Analysis

- China recorded the highest total capture production, at approximately 241 million tonnes.
- Oceanic production significantly exceeded inland production, with an approximate 10:1 ratio (1,788 million tonnes compared with 178.76 million tonnes).
- Anchoveta (Peruvian anchovy) was the leading species group, contributing approximately 156 million tonnes to total capture production.
- Annual global capture production fluctuated considerably between 2000 and 2024, reaching approximately 88 million tonnes around 2007 before declining to 74 million tonnes in 2024.
- The highest annual production growth was approximately 14.2% in 2006, while the steepest decline was approximately 6.8% in 2020.
- Eastern Asia, with 397.2 million tonnes, and Southeast Asia, with 332.7 million tonnes, led regional production, followed by South America, with 303.6 million tonnes.
- Fish recorded under the live, fresh or chilled human-consumption category accounted for approximately 1,651.2 million tonnes, substantially exceeding the recorded totals for molluscs and crustaceans.
- Oceanic production consistently exceeded inland production throughout 2000–2024. Both categories fluctuated, with oceanic production showing a more noticeable decline towards the later years.
- The top ten producing countries accounted for approximately 54–61% of annual global capture production, while the top five accounted for approximately 33–45%.
- Peru recorded the largest absolute production decline between 2000 and 2024, at approximately 4.89 million tonnes, followed by India (3.37 million tonnes) and Japan (2.57 million tonnes).# firsheries-data-analysis
