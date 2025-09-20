# Data Analysis with Pandas & Visualization with Matplotlib  

This assignment demonstrates how to load, analyze, and visualize a dataset in Python using **pandas** and **matplotlib**.

---

## 📜 Description  

The script `analyze_iris_data.py`:

- Loads the **Iris dataset** from `sklearn.datasets`.
- Explores and cleans the data with pandas.
- Performs basic data analysis (statistics, grouping).
- Creates four visualizations to show trends and relationships.
- Handles missing files gracefully.

---

## 📝 Tasks Implemented  

### Task 1: Load and Explore the Dataset  
- Loaded the Iris dataset into a pandas DataFrame.
- Displayed the first few rows with `.head()`.
- Checked data types and missing values.
- (If missing values existed, would fill or drop them.)

### Task 2: Basic Data Analysis  
- Used `.describe()` to compute statistics.
- Grouped by `species` to compute averages.
- Observed patterns (e.g., Setosa’s petal length is smallest).

### Task 3: Data Visualization  
Four different types of plots produced using Matplotlib:
1. **Line Chart** – average petal length per species.
2. **Bar Chart** – average sepal width per species.
3. **Histogram** – distribution of petal length.
4. **Scatter Plot** – relationship between sepal length and petal length.

---

## 🛠 Requirements  

Install the required packages inside a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install pandas matplotlib scikit-learn
