# Messy Employee Dataset: Cleaning & Exploratory Data Analysis

A beginner-friendly data analysis project that cleans a messy employee dataset and explores it with **pandas** and **matplotlib**. The script handles missing values, mixed date formats, duplicate rows, and a combined column that needs splitting, then summarises employee demographics and salaries.

## Features

- **Data cleaning**
  - Splits the combined `Department_Region` column into separate `Department` and `Region` columns
  - Fills missing `Age` values with the (floored) mean age
  - Parses inconsistent `Join_Date` formats into proper datetimes
  - Removes duplicate records
- **Demographic analysis**
  - Average age and full age distribution
  - Age group with the most employees
  - Headcount per department
- **Salary analysis**
  - Overall average salary
  - Average salary per department
  - Mean, median, min, max and count of salary by department and region
- **Visualisations**
  - Histogram of employee ages with the mean marked
  - Histogram of average salaries by department with the overall mean marked

## Tech Stack

- Python 3
- [pandas](https://pandas.pydata.org/)
- [matplotlib](https://matplotlib.org/)

## Project Structure

```
.
├── pandas and matplotlib combined/
│   └── Messy_Employee_dataset.csv
├── Messy-employee-dataset.py
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>
```

### 2. Install dependencies

```bash
pip install pandas matplotlib
```

### 3. Run the script

```bash
python Messy-employee-dataset.py
```

> **Note:** The script reads the CSV from `pandas and matplotlib combined/Messy_Employee_dataset.csv`. Run it from the project root, or update the path in the `pd.read_csv(...)` call if your folder layout differs.

## Dataset

The dataset contains employee records with the following columns:

| Column              | Description                                           |
| ------------------- | ----------------------------------------------------- |
| `Employee_ID`       | Unique identifier for each employee                   |
| `Age`               | Employee age (contains missing values)                |
| `Join_Date`         | Date the employee joined (inconsistent date formats)  |
| `Salary`            | Employee salary                                       |
| `Department_Region` | Combined field, e.g. `Sales-North` (split during cleaning) |

## How It Works

1. **Load** the CSV into a DataFrame.
2. **Clean** the data: split `Department_Region`, fill missing ages, standardise dates, drop duplicates.
3. **Analyse** age distribution, department headcount and salary statistics with `groupby`.
4. **Visualise** the results with matplotlib histograms.

## Sample Output

The script prints to the console:

- Average age of employees
- Age distribution and the most common age group
- Employee count per department
- Average salary overall and per department
- Salary statistics (mean, median, min, max, count) by department and region

It also displays two charts: **Age Distribution** and **Average Salary by Department**.

## Known Limitations & Future Improvements

- The most common age (`32`) is currently hard-coded in the print statement. It could be computed from the data (e.g. with `data["Age"].mode()`).
- The salary chart is a histogram of department averages. A bar chart (department vs. average salary) would be clearer.
- Mean lines are labelled but `plt.legend()` is not called, so the labels don't appear on the charts.
- Possible extensions: salary trends by join year, outlier detection, and saving cleaned data to a new CSV.

## Contributing

Suggestions and improvements are welcome. Feel free to open an issue or submit a pull request.

## License

This project is open source and available under the [MIT License](LICENSE).
