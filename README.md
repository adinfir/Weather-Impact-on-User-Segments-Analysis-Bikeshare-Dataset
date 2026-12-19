# Bike Sharing Dataset — Weather Impact on User Segments Analysis

## Project Overview

This project analyzes how weather conditions relate to bike rental patterns across two user segments: Casual and Registered users. The analysis examines differences in average daily rentals, changes in rental activity compared to clear weather, and the proportion of each user segment under different weather conditions.

The analysis is divided into three business cases to understand how the two user segments respond differently across weather conditions.

## Business Objectives

### Business Case 1: Average Rentals by User Segment and Weather Condition

**Objective:** Compare average daily bike rentals between Casual and Registered users across different weather conditions.

### Business Case 2: Rental Changes Compared to Clear Weather

**Objective:** Measure changes in average daily rentals for Casual and Registered users under different weather conditions compared to clear weather.

### Business Case 3: User Segment Proportion by Weather Condition

**Objective:** Examine how the proportion of Casual and Registered rentals varies across different weather conditions.

## Dataset

This project uses the **Bike Sharing Dataset**, specifically the `day.csv` file, which contains daily bike rental records along with weather and environmental information.

**Main Tables Used:**
- `day.csv` — Daily bike rental data, including Casual Rentals, Registered Rentals, total rentals, and weather conditions.

**Data Scope:**
- Total Records: 731 daily observations
- Period: 2011–2012
- Data Granularity: Daily

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Tableau

## Analysis Workflow

1. **Import Libraries** — Import the required Python libraries for data analysis and visualization.
2. **Data Gathering** — Load the Bike Sharing Dataset.
3. **Data Understanding** — Examine the dataset structure, columns, and data types.
4. **Data Quality Assessment** — Check for missing values, duplicate records, and data consistency.
5. **Data Cleaning** — Convert date columns and prepare the dataset for analysis.
6. **Data Preparation** — Rename columns and map categorical values into readable labels.
7. **Exploratory Data Analysis (EDA)** — Compare average daily rentals, rental changes relative to clear weather, and user segment proportions across weather conditions.
8. **Key Insights** — Summarize the main findings from each business case.
9. **Business Implications** — Translate the analytical findings into potential business strategies.

## Key Findings

### Business Case 1: Average Rentals by User Segment and Weather Condition

- Clear weather records the highest average daily rentals for both user segments.
- Casual users average approximately **964 rentals per day** under clear conditions, while Registered users average approximately **3,913 rentals per day**.
- Light Rain / Snow records the lowest average daily rentals for both segments, with approximately **185 Casual rentals** and **1,618 Registered rentals** per day.
- Registered users generate more average daily rentals than Casual users across all observed weather conditions.

### Business Case 2: Rental Changes Compared to Clear Weather

- Under Mist / Cloudy conditions, average daily rentals decrease by **28.70%** for Casual users and **14.42%** for Registered users compared to clear weather.
- Under Light Rain / Snow conditions, Casual rentals decrease by **80.76%**, while Registered rentals decrease by **58.65%**.
- Casual users show a larger relative decline in average daily rentals than Registered users under both less favorable weather conditions.

### Business Case 3: User Segment Proportion by Weather Condition

- Registered users account for the majority of rentals across all observed weather conditions.
- Casual users represent **19.77%** of rentals under Clear conditions, decreasing to **17.03%** under Mist / Cloudy and **10.29%** under Light Rain / Snow.
- Conversely, the Registered user proportion increases from **80.23%** under Clear conditions to **89.71%** under Light Rain / Snow.

## Dashboard Preview

### Interactive Dashboard

**[View the Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/adin4572/viz/WeatherImpactonUserSegmentsAnalysisBikeshareDataset/WeatherImpactonUserSegmentsAnalysisBikeshareDataset)**

### Dashboard Screenshot

![Weather Impact on User Segments Analysis Dashboard](Dashboard/Weather_Impact_on_User_Segments_Analysis_Bikeshare_Dataset.png)

## Business Implications

1. **Optimize Marketing Strategies for Casual Users:** Develop targeted promotions to encourage Casual users to maintain rental activity, particularly under less favorable weather conditions.
2. **Encourage Casual User Conversion:** Consider membership incentives to encourage Casual users to become Registered users and build more consistent engagement.
3. **Maintain Registered User Loyalty:** Strengthen retention strategies for Registered users, whose rental activity shows a smaller relative decline under less favorable weather conditions.
4. **Integrate Weather Information into Business Planning:** Consider weather conditions when planning marketing campaigns, bike availability, and operational capacity.

## Repository Structure

```text id="p10tree"
Weather-Impact-on-User-Segments-Analysis/
├── README.md
├── Weather Impact on User Segments Analysis.ipynb
└── Dashboard/
    └── Weather_Impact_on_User_Segments_Analysis_Bikeshare_Dataset.png
```

## Conclusion

This analysis shows that weather conditions are associated with different rental patterns across Casual and Registered users. Although both segments record their highest average daily rentals under clear conditions, Casual users experience a larger relative decline under less favorable weather conditions.

Registered users also account for a larger proportion of rentals as weather conditions become less favorable. These findings can support user segmentation, marketing strategies, retention initiatives, and operational planning.

## Project Category

Data Analysis | Exploratory Data Analysis (EDA) | Business Intelligence

**Dataset:** [Bike Sharing Dataset — UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset)
