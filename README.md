# Zomato Data Analysis

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

Exploratory data analysis of 148 Zomato restaurant records, looking at restaurant types, votes, ratings, cost and online ordering.

## Tools
Python · Pandas · Matplotlib · Seaborn · Google Colab

## Skills Demonstrated
- **Data cleaning:** converted text ratings such as `4.1/5` to numbers
- **Exploratory data analysis:** grouped, counted and compared categories
- **Data visualisation:** count plots, bar chart, histogram, box plot and heatmap
- **Insight communication:** summarised each chart in plain language

## Questions Explored
1. Which restaurant type is most common?
2. How many votes did each type receive?
3. What ratings do most restaurants get?
4. What is the most common cost for two?
5. Do restaurants with online ordering have higher ratings?
6. Which types mostly lack online ordering?

## Key Findings
- Dining is the largest category (110 of 148 records) and has the most total votes (20,363).
- Many ratings fall between about 3.5 and 4.
- ₹300 is the most common cost for two.
- Restaurants with online ordering averaged a higher rating (3.86 vs 3.49). This is an association, not proof of cause.
- Most Dining restaurants don't offer online ordering, while most Cafes do.

## How to Run
1. Open [Google Colab](https://colab.research.google.com) and upload `zomato_EDA_project.ipynb`.
2. Upload `zomato_data.csv` when asked, or through the Files panel.
3. Select **Runtime → Run all**.

## Files
- `zomato_EDA_project.ipynb`: analysis notebook
- `zomato_data.csv`: dataset
