Project Overview:

This project focuses on the analysis of biodiversity and conservation data from the National Park Service. The goal is to identify patterns in species conservation statuses and analyze observation counts across four major national parks to determine which categories of species are most at risk and where conservation efforts are most visible.

Key Research Questions:

What is the distribution of conservation status for species?
Are certain categories of species (e.g., Mammals vs. Birds) more likely to be endangered?
Which parks have the highest biodiversity sightings for protected species?
Is the difference between animal category and protection status statistically significant?

The Data:

The project utilizes two datasets provided by Codecademy:
species_info.csv: Contains data on the category, scientific name, and conservation status of various species.
observations.csv: Contains records of sightings for specific species at different national parks over a 7-day period.

Technologies Used:

Python (Pandas, Matplotlib, Seaborn, SciPy)
SQL (SQLite): Used for initial data merging and feature engineering.
Jupyter Notebook: For end-to-end exploratory data analysis.

Analysis & Insights:

1. Conservation Status Breakdown
Initial analysis showed that the vast majority of species ( 96%) are not currently under formal protection. Among those that are, "Species of Concern" is the most frequent status.

2. Statistical Significance (Chi-Square Testing)
I performed a Chi-Square test to determine if the rate of protection for Mammals was significantly different from that of Birds.

Null Hypothesis: There is no significant relationship between species category and protection status.

Result: The calculated p-value was 0.6876.

Conclusion: Since p>0.05, we fail to reject the null hypothesis. There is no statistically significant difference in the protection rates of Mammals and Birds in this dataset.

3. Park Sightings & Sampling Bias:
4. 
Analysis of observations revealed that Yellowstone National Park has nearly triple the observations of Great Smoky Mountains National Park.
Insight: This likely points to a "sampling bias"—Yellowstone’s size and higher visitor traffic lead to more recorded sightings, rather than necessarily meaning it has higher biodiversity density.

Data Pipeline Steps:

Data Cleaning: Handled missing values in conservation_status by mapping them to No Intervention.
De-duplication: Removed duplicate scientific names to ensure categorical analysis was accurate.
Feature Engineering: Created an is_protected boolean flag to facilitate binary classification and statistical testing.
Visualization: Developed heatmaps to visualize the density of species categories across different geographic locations.

How to Run This Project:

Clone the repository: git clone https://github.com/[Your-Username]/biodiversity-project.git
Install dependencies: pip install -r requirements.txt
Open the Jupyter Notebook: jupyter notebook 01_national_park_analysis.ipynb

Conclusion
This project demonstrates the ability to take raw, messy data and transform it into a narrative. It highlights skills in data cleaning, hypothesis testing, and visual storytelling, which are essential for driving data-informed decisions in any organization.
