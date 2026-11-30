# Codomax-Sales-Data-Analysis

# Sales Data Analysis Using Python
A year-long sales analysis built with Pandas, NumPy and Matplotlib in Google Colab. The project finds trends, top products and top cities from 12 months of sales data.

## Dataset
The data is **synthetic**, generated in the notebook with NumPy (seed 42 for reproducibility).
- 12 monthly CSV files (`Sales_January.csv` to `Sales_December.csv`)
- 500 orders per month, 6,000 in total
- Columns: `Product`, `Quantity`, `City`, `Day`, `Price`, `Month`
- 6 products (USB-C Cable, AA Batteries, Wired Headphones, 27in Monitor, Iphone, Macbook Pro) and 5 cities (Boston, Dallas, Seattle, Austin, New York)
- 5 prices per month were removed on purpose to practice handling missing values

## What I Did
1. Generated the monthly CSV files
2. Loaded one file and inspected it with `head()`, `shape`, `info()` and `isna()`
3. Combined all 12 files into one DataFrame using `glob` and `pd.concat`
4. Filled the missing prices by mapping each product to its fixed price
5. Added a `Revenue` column (`Quantity x Price`)
6. Analyzed monthly sales, top products and sales by city
7. Visualized the results with Matplotlib

## Key Findings
| Metric | Result |
|---|---|
| Best month | September ($524,841.56) |
| Worst month | July ($413,103.88) |
| Top product by revenue | Macbook Pro |
| Most units sold | AA Batteries |
| Top city | Austin ($1,146,094.05) |
| Total revenue | $5,399,553.58 |

**Insight:** AA Batteries sold the most units, but Macbook Pro earned the most revenue. High volume does not mean high revenue, because the Macbook's price is about 440 times higher.

## Charts

### Monthly Sales
<img width="1383" height="702" alt="Capture" src="https://github.com/user-attachments/assets/be7cefd0-5ae7-447e-8b3b-d0ac9c427455" />

### Top Products
<img width="1706" height="726" alt="Capture2" src="https://github.com/user-attachments/assets/f18eb4c3-292b-46b9-9d37-30ebe9aa9c63" />

### Sales by City
<img width="1359" height="715" alt="Capture3" src="https://github.com/user-attachments/assets/2cd70154-8433-4408-b311-40fb3ae62eef" />

## Tools Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## How to Run
1. Open the notebook in Google Colab or Jupyter
2. Run all cells from top to bottom. The first cell generates the CSV files
3. The charts are saved as `.png` files in the working folder

## Note
The data is randomly generated, so the results show the analysis method, not real business performance.

## Author
Anjali Patel
