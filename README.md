# High-Efficiency Retail Pattern Mining Using ECLAT

## Overview
This project applies the ECLAT (Equivalence Class Transformation) algorithm to perform market basket analysis on retail transaction data.  
ECLAT uses a vertical data representation, allowing efficient discovery of frequent itemsets with reduced computational overhead.

The project demonstrates how association mining can be scaled for large transactional datasets.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- pyECLAT

---

## Dataset
- File name: `Market_Basket_Optimisation.csv`
- Each row represents a customer transaction
- Each column represents an item purchased
- Zero or missing values indicate no purchase

---

## Project Workflow

1. Load retail transaction dataset
2. Perform basic data inspection and validation
3. Initialize the ECLAT algorithm
4. Analyze unique items in the dataset
5. Apply ECLAT with support and combination constraints
6. Extract frequent itemsets and their support values

---

## ECLAT Algorithm
ECLAT is a frequent itemset mining algorithm that:
- Uses vertical data format (item → transaction IDs)
- Avoids candidate generation
- Performs faster intersection-based computations

### Parameters Used
- Minimum Support: `0.02`
- Minimum Item Combination Length: `1`
- Maximum Item Combination Length: `3`
- Separator: `&`

---

## Output
The output includes:
- Frequent item combinations
- Corresponding support values
- Itemsets represented using combination separators

These results help identify strong co-occurrence patterns among products.

---

## Use Cases
- Retail sales optimization
- Product bundling strategies
- Customer purchase behavior analysis
- Recommendation system foundations

---

## How to Run the Project

1. Install required libraries:
   ```bash
   pip install pyECLAT pandas numpy matplotlib
