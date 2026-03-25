Chest X-ray Findings Analysis: An Exploratory Data Analysis of the NIH ChestX-ray14 Dataset

This project analyses the NIH ChestX-ray14 dataset to uncover clinical insights from patient metadata. It is the first in a series of health datasets I plan to work through as I build my data analysis skills and grow my career in data science and health.

What I wanted to find out - 
I started with two simple questions:
Does patient age correlate with chest X-ray findings?
Does the severity of a finding affect how many follow-up visits a patient requires?

What I found - 
Age alone is not a strong predictor of disease label. Most conditions present across a wide age range, with distributions clustering around 40 to 60 years for nearly all findings.
For follow-up visits, there is a clear pattern: more severe findings like consolidation and oedema are associated with higher average follow-up visits, while less severe findings like hernia show the lowest. This aligns with clinical expectations.

A note on the data - 
Some patients have multiple findings recorded in a single row, separated by a pipe character. I chose to split these into individual rows to answer my two research questions cleanly. Analysing co-occurrence patterns between findings is something I plan to explore in a future version of this project.

How to run this project - 
Download Data_Entry_2017.csv from the NIH ChestX-ray14 dataset on Kaggle, place it in the same folder as the notebook, and run the cells in order. Libraries required: pandas, numpy, matplotlib, seaborn.
