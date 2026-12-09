# RETAIL_SALES_ANALYSIS

##  Project Overview

Analyzed one year (2025) of retail sales data from Nepal using Python, NumPy, Pandas, Matplotlib, and Seaborn. Explored revenue by category, city, and month, payment methods, discounts, and customer buying patterns through data cleaning, analysis, and visualization.

**Author:** Sudarshan

## Project Structure

```text
RETAIL_SALES_ANALYSIS_USING_PYTHON/
│
├── dataset/
│   └── sales_dataset.csv
│
├── notebooks/
│   └── sales_data_analysis.ipynb
│
├── images/
│
├── README.md
└── .gitignore
```

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Objectives

- Clean and prepare the sales data.
- Find the top categories, cities, and products by revenue.
- Analyze monthly sales trends.
- Study the effect of discounts on revenue.
- Compare payment methods and customer buying behavior.
- Identify patterns through data visualization.

## Dataset

- **Orders:** 200
- **Period:** 1 Jan 2025 to 29 Dec 2025
- **Cities:** Biratnagar, Birgunj, Kathmandu, Pokhara
- **Categories:** Accessories, Clothing, Electronics, Furniture, Home

| Column | Description |
|---|---|
| `OrderID` | Unique order number |
| `OrderDate` | Date of the order |
| `CustomerID` | Customer code |
| `City`, `Region` | Where the order was placed |
| `Category`, `Product` | What was sold |
| `Quantity` | Units ordered |
| `UnitPrice` | Price per unit |
| `Discount` | Discount fraction (0.15 = 15%) |
| `Sales` | Sales amount in the dataset |
| `PaymentMethod` | eSewa, Khalti, Card, etc. |

**Derived column:** `Revenue = Quantity x UnitPrice x (1 - Discount)`

## Analysis Performed

- **Data cleaning:** missing values, duplicates, date conversion, new columns (`Revenue`, `Month`, `OrderSize`, `DiscountLabel`)
- **Pandas:** filtering, sorting, `groupby`, pivot table, top customers, cumulative revenue, merging city-to-province data
- **Matplotlib:** line, bar, horizontal bar, histogram, pie, scatter, subplots, stacked bar, dual-axis chart
- **Seaborn:** bar plot, histogram with KDE, box plot, heatmaps, line plot with `hue`, `catplot`, pair plot, violin plot

## Key Findings

| Question | Result |
|---|---|
| Top category | **Electronics**, NPR 79,183.50 (76 orders) |
| Lowest category | Accessories, NPR 4,532.00 |
| Top city | **Biratnagar**, NPR 44,993.25 |
| Best month | **March**, NPR 18,538.00 |
| Payment methods | eSewa 32%, Khalti 25%, Card 23% of orders |
| Highest-value orders | Laptops (Electronics) |
| Average revenue per order | Discounted: 539.19, No discount: 845.29 |
| Outliers | Electronics has the most revenue outliers |

## How to Run

```bash
git clone https://github.com/Sudarshan-77/RETAIL_SALES_ANALYSIS_USING_PYTHON.git
cd RETAIL_SALES_ANALYSIS_USING_PYTHON
pip install numpy pandas matplotlib seaborn jupyter
jupyter notebook
```

Open `notebooks/sales_data_analysis.ipynb` and run the cells from top to bottom.

> The notebook reads `sales_dataset.csv`. Since the file is inside `dataset/`, use:
> `df = pd.read_csv('../dataset/sales_dataset.csv')`

## Visualizations

Save charts from the notebook into the `images/` folder:

```python
plt.savefig('../images/monthly_revenue.png', dpi=150, bbox_inches='tight')
```

Then show them here:

```markdown
![Monthly Revenue](images/monthly_revenue.png)
```

## Future Improvements

- Complete the NumPy exercises and written recommendations.
- Add a dashboard (Power BI or Streamlit).
- Forecast monthly revenue.
- Analyze customer segments in more detail.
