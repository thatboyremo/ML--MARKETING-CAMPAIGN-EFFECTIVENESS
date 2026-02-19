# ML--MARKETING-CAMPAIGN-EFFECTIVENESS
End-to-end marketing campaign performance analysis including ROI optimization, CTR/CPC evaluation, campaign segmentation, and ROI prediction model with interactive Streamlit dashboard.
## Project Overview

-This project analyzes marketing campaign performance using campaign-level data to evaluate ROI, conversion rates, channel effectiveness, and engagement metrics.

-The objective is to identify high-performing marketing strategies and build a predictive model to forecast Return on Investment (ROI).

# Business Objectives

-Identify which campaign types generate the highest ROI

-Evaluate channel effectiveness (Social Media, Email, TV, etc.)

-Analyze conversion rate and engagement impact

-Segment campaigns based on performance

-Build a machine learning model to predict ROI

# Dataset Features
-Category	Features
-Campaign Info	Campaign_ID, Campaign_Type, Company
-Performance	Conversion_Rate, ROI, Engagement_Score
-Cost Metrics	Acquisition_Cost
-Marketing Funnel	Clicks, Impressions
-Targeting	Target_Audience, Customer_Segment
Metadata	Location, Language, Date

# Feature Engineering

-Created additional marketing KPIs:

-CTR (Click-Through Rate) = Clicks / Impressions

-CPC (Cost Per Click) = Acquisition Cost / Clicks

-CPM (Cost Per 1000 Impressions)

-Monthly ROI trends

# Exploratory Data Analysis

ROI distribution analysis

-ROI by campaign type

-ROI by marketing channel

-Engagement vs ROI correlation

-Monthly performance trend analysis

# Campaign Segmentation

-Applied KMeans Clustering to segment campaigns into performance groups based on:

-ROI

-Conversion Rate

-CTR

-Engagement Score

## This helped identify high-performing and underperforming campaign clusters.

# Machine Learning Model

-Built a Random Forest Regressor to predict ROI using:

-Conversion Rate

-Clicks

-Impressions

-Engagement Score

-Acquisition Cost

## Model Performance:

R² Score: -0.047506210468698074

RMSE: 1.7761778143107605

## Feature importance analysis was conducted to identify key ROI drivers.

# Streamlit Dashboard

-Developed an interactive dashboard including:

-KPI Metrics (ROI, CTR, Conversion Rate)

-Channel performance comparison

-Campaign type ROI analysis

-Engagement vs ROI visualization

-Monthly ROI trends

-Interactive filtering

# Tech Stack

-Python

-Pandas

-NumPy

-Scikit-learn

-Matplotlib / Seaborn

-Plotly

-Streamlit

# How to Run
pip install -r requirements.txt
streamlit run streamlit_app.py

# Key Insights

-Certain campaign types consistently outperform others

-Engagement score strongly correlates with ROI

-Channel selection significantly impacts conversion rate

-High conversion rate does not always guarantee high ROI (cost matters)
