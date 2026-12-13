Data Cleaning- Titanic Dataset

Oasis Infobyte | Data Analytics Internship – Level 1, Task 3

About the Project

In this project, I worked with the Titanic dataset to identify and handle common data quality issues. My goal was to prepare the dataset for further analysis while keeping as much useful information as possible.

I used Python and Pandas in Google Colab to check missing values, duplicate records, data types, and outliers.

What I Did

Checked the dataset for missing values and duplicate rows.

Filled missing ages using the median age.

Replaced missing deck information with "Unknown".

Filled missing embarkation values and standardized port names.

Used the IQR method to identify outliers in age and fare.

Checked data types and invalid numeric values.

Compared data quality before and after cleaning.

Exported the cleaned dataset as a CSV file.

Results

The original dataset contained 891 rows and 869 missing values.

After cleaning, all 891 rows were retained, and the number of missing values was reduced to zero.

The IQR analysis identified 66 outliers in age and 116 in fare. I kept these values because they could represent valid passengers rather than incorrect data.

I also decided not to remove duplicate rows. The dataset does not include a unique passenger ID, so identical records might belong to different people.


Tools Used

Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

Files

Data_Cleaning.ipynb – Data cleaning steps, checks, and visualizations.

titanic_cleaned.csv – Cleaned dataset.

Dataset

I used the Titanic dataset available through the Seaborn dataset repository.

What I Learned

This task helped me understand that data cleaning is not just about removing missing values or duplicates. It is also about deciding which changes make sense for the dataset and explaining those decisions.
