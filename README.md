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

## Project Files
- `Market_Basket_Analysis.ipynb`
- `frequent_itemsets.csv`
- `association_rules.csv`

## Note
This project uses 10 illustrative sample transactions for demonstration. Results are not based on actual customer purchase data.
