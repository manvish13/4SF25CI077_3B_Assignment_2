Milestone-2: Exploratory Data Analysis (EDA) and Feature Engineering
Dataset: Google Play Store Apps CSV

Overview

This project performs data cleaning, Exploratory Data Analysis (EDA), and Feature Engineering on the Google Play Store Apps dataset using Python, NumPy, Pandas, Matplotlib, Seaborn, and Scikit-learn.

Files Included

Milestone2_GooglePlayStore_EDA_FE.ipynb — Main Jupyter notebook with all code, plots, and insights.

googleplaystore.csv — Original dataset (10,841 × 13).

googleplaystore_cleaned_engineered.csv — Cleaned and engineered dataset (9,659 × 26).

README.md — Project summary and run instructions.

What Was Done

Data Cleaning: Removed 1 corrupted row (index 10472), fixed data types (Reviews, Installs, Price, Size_MB, Last Updated), dropped 483 exact duplicates and 698 duplicate app scrapes, filled missing values with category medians/mode, and checked outliers using IQR and box plots.

EDA: Analyzed ratings, sizes, Free vs Paid apps, top categories, installs, and correlations through visualizations and 10 documented insights.

Feature Engineering: Created 11 new features (Update_Year, Update_Month, Days_Since_Update, Log_Reviews, Log_Installs, Review_to_Install_Ratio, Estimated_Revenue, Rating_ZScore, Popularity_Tier, Is_Paid, Category_App_Count), applied ordinal encoding on Content Rating, and balanced Free vs Paid classes with SMOTE.

Key Findings

Average app rating is 4.19 (median 4.30), with most apps rated between 4.0 and 4.7.

92.2% of apps are Free and 7.8% are Paid.

FAMILY, GAME, and TOOLS have the most apps, while GAME and COMMUNICATION lead total installs.

Reviews and Installs have the strongest positive correlation (r ≈ 0.63).
