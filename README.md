# netflix-data-cleaning
data cleaning process of Netflix movies, tv shows using pandas and python
## project overview
In this project , I worked on the Netflix Movies and Tv shows dataset obtained from Kaggle. I used Python , Pandas, jupyter Notebook to perform data cleaning. The main purpose of this project was to handle with missing values, check for duplicates , correct inconsistent data and transform raw data into a clean organized dataset suitable for further analysis.
## Technologies used 
- Python
- Pandas
- Jupyter Notebook
- Google Colab
 ## Dataset Information

- Dataset: Netflix Movies and TV Shows
- Source: [Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows)
- Total rows: 8,807
- Original columns: 12
- License: CC0 Public Domain
- ## Data Cleaning Process

1. Loaded the Netflix dataset from Kaggle using Pandas.
2. Inspected the dataset to understand its structure and data types.
3. Identified missing values using `isnull().sum()` and examined the affected columns separately.
4. Replaced missing director, cast, country and rating values with "Unknown".
5. Corrected duration values that were incorrectly stored in the rating column.
6. Separated duration into numerical values and measurement units.
7. Removed extra spaces from dates and converted them into datetime format.
8. Preserved missing dates to avoid adding incorrect information.
9. Checked for duplicate rows and duplicate show IDs.
10. Exported the cleaned dataset into a new CSV file.
11. ## Final Results
After cleaning the Netflix dataset, the total number of missing values was reduced from 4,307 to 10. The number of columns increased from 12 to 14 after separating the duration values and units. No duplicate records were found, and all 8,807 rows were preserved. The remaining 10 missing dates were kept unchanged to avoid adding incorrect information. The cleaned dataset was saved as a new CSV file for further analysis.
## Project Structure

- `netflix_cleaning_data.ipynb` – Contains the Python code and data cleaning operations.
- `data/netflix_titles.csv` – Original Netflix dataset downloaded from Kaggle.
- `data/netflix_titles_cleaned.csv` – Cleaned dataset generated after preprocessing.
- `README.md` – Contains information about the project.
- ## How to Run

1. Download or clone the GitHub repository.
2. Install Python, Pandas and Jupyter Notebook.
3. Open the `netflix_cleaning_data.ipynb` notebook from the project folder.
4. Make sure the original dataset is inside the data folder.
5. Run all the code cells in sequence.
6. The cleaned dataset will be saved inside the data folder.

For Google Colab, create a folder named `data` and upload the original CSV file into it before running the notebook.

## Key Learnings

Through this project, I learned how to inspect a dataset, identify and handle missing values, correct inconsistent data, convert data types, manipulate strings and check for duplicate records using Pandas. I also learned how to identify and resolve errors while working with real-world data and publish a project on GitHub.

## Conclusion

This project helped me understand the importance of data cleaning before performing data analysis. The Netflix dataset was converted into a more organized and consistent format while preserving all original records. The cleaned dataset can be used for further data analysis and visualization.
