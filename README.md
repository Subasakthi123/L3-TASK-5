# Market Basket Analysis

## Project Overview
This project identifies products frequently purchased together using the Apriori algorithm and association rule mining.

## Objectives
- Identify frequently purchased product combinations.
- Calculate support and confidence.
- Measure product associations using lift.
- Recommend product bundles.

## Key Findings

| Association Rule | Support | Confidence |
|---|---:|---:|
| Bread → Butter | 50% | 71.43% |
| Butter → Bread | 50% | 71.43% |
| Milk → Butter | 50% | 71.43% |
| Milk + Bread → Butter | 30% | 75% |

## Recommended Bundle
**Bread + Milk + Butter**

The rule Milk + Bread → Butter has 30% support and 75% confidence.

## Metrics
- **Support:** Frequency of products appearing together.
- **Confidence:** Probability of purchasing the consequent when the antecedent is purchased.
- **Lift:** Strength of association between products.

## Tools & Technologies
- Python
- Pandas
- MLxtend
- Apriori Algorithm
- Google Colab

## How to Run the Project

### Option 1: Google Colab
1. Download `Market_Basket_Analysis.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Click **File → Upload notebook**.
4. Upload the downloaded notebook.
5. Run this command in a code cell:

```python
!pip install mlxtend
```

6. Run the remaining notebook cells in order.
7. View the frequent itemsets and association rules in the output.

### Option 2: View on GitHub
1. Open `Market_Basket_Analysis.ipynb` in this repository.
2. GitHub will display the notebook and its saved outputs.
3. Open the CSV files to view the exported analysis results.

## What I Learned
- Understanding Market Basket Analysis.
- Applying the Apriori algorithm.
- Finding frequent itemsets.
- Calculating support, confidence, and lift.
- Identifying product associations.
- Recommending product bundles using data insights.
- Working with Python, Pandas, and MLxtend.

## Project Files
- `Market_Basket_Analysis.ipynb` – Python analysis notebook.
- `frequent_itemsets.csv` – Frequent product combinations.
- `association_rules.csv` – Product association rules.

## Note
This project uses 10 illustrative sample transactions for demonstration. Results are not based on actual customer purchase data.
