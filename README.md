Milestone-2: Exploratory Data Analysis and Feature Engineering

Author: Manvish PDataset: Google Play Store Apps CSV

Files

Milestone2_GooglePlayStore_EDA_FE.ipynb — Main Jupyter notebook.

googleplaystore.csv — Original dataset (10,841 × 13).

googleplaystore_cleaned_engineered.csv — Cleaned and engineered dataset (9,659 × 31).

README.md — Brief project overview.

What Was Done

File Handling & Pandas: Read raw lines using with open(...), loaded the dataset with Pandas, and saved summary.txt and the cleaned CSV.

Data Cleaning & Missing Values: Dropped corrupted row 10472, converted Reviews, Installs, Price, Size_MB, and Last Updated to proper types, removed 483 exact duplicates and 698 duplicate app scrapes, and filled missing values using category medians and mode.

Outliers & NumPy: Checked outliers with IQR and Matplotlib box plots, and used NumPy array slicing, attributes, logical operations, np.log1p, and Z-score normalization (Rating_Normalized).

EDA (Matplotlib): Plotted histograms, pie chart, horizontal bar charts, scatter plot, and correlation heatmap.

Feature Engineering, OneHotEncoder & SMOTE: Created 11 new features (Rating_Normalized, Update_Year, Update_Month, Days_Since_Update, Log_Reviews, Log_Installs, Review_to_Install_Ratio, Estimated_Revenue, Popularity_Tier, Is_Paid, Category_App_Count), encoded Content Rating using OneHotEncoder, and balanced Free vs Paid classes with SMOTE.
