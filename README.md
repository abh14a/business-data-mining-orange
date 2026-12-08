# Business Data Mining — End-to-End Workflows in Orange 3

A practical data mining portfolio project completed for **BUAN 311 (Business Data Mining)** at the **American University of Ras Al Khaimah (AURAK)**.  
This repository demonstrates end-to-end supervised and unsupervised machine learning workflows built in **Orange Data Mining 3** across five real-world and benchmark datasets, focusing on data preparation, model evaluation, hyperparameter tuning, and business interpretation.

---

## Project Summary & Key Results

| Task | Technique | Dataset | Key Result |
| :--- | :--- | :--- | :--- |
| **Task 1** | Data Preparation & Exploration | Iris (150 rows) | Verified 0% missing values via `Column Statistics` & `Distributions`; retained all 4 numeric features. |
| **Task 2** | Classification (5-Fold Stratified CV) | Iris (150 rows) | Near-tie across models: **Logistic Regression (97.3% CA)**, kNN (96.7%), Random Forest (96.0%, AUC = 0.995). |
| **Task 3** | Regression (5-Fold CV) | California Housing Prices (20,640 rows) | **Random Forest** led with **R² = 0.809** (RMSE = 50,452), cutting RMSE by 26.8% vs. Linear Regression. |
| **Task 4** | Clustering (`k-Means`) | Mall Customers (200 rows) | Identified **5 actionable customer segments** on Income vs. Spending Score (**Silhouette = 0.555**). |
| **Task 5** | Association Rules (Market Basket) | Online Retail II (428 clean baskets) | Mined real invoice pairs: **35 rules** at 3%/60% (Lift up to **13.53**) → **6 core rules** at 4%/70% (Confidence up to **94.7%**). |
| **Task 6** | Neural Networks & Tuning | Auto MPG (398 rows) | Feature normalization + tuning (50 neurons, `L-BFGS-B`, α = 0.1, 1000 iter.) boosted NN **R² from 0.585 to 0.743**; Random Forest led at **0.857**. |

---

## Key Analytical Challenges & Solutions

* **Moving from Attribute Rules to Real Market Baskets (Task 5):** Feeding raw transactional rows into Orange produced trivial attribute rules (e.g., Country = UK). I cleaned 12,310 rows (removing cancellations, non-positive quantities/prices, and non-product entries), grouped valid transactions by invoice, and reshaped the top 344 frequent items into a binary (`Yes`/blank) invoice-level CSV (`428` active baskets), uncovering actionable cross-selling bundles.
* **Diagnosing Default SVR Failure (Task 3):** Default SVM Regression produced a negative R² (`-0.193`) on Housing Prices due to target scale mismatch (house prices in hundreds of thousands vs. default `C = 1.0`, `ε = 0.1`), demonstrating why tree-based ensembles (`Random Forest`) handle unscaled targets and non-linear geographic features more effectively out of the box.
* **Stabilizing Neural Networks on Small Tabular Data (Task 6):** Default Neural Network settings (`Adam`, 200 iterations, 100 neurons) underfit the 398-row Auto MPG dataset (`R² = 0.585`). Adding `Preprocess` (Normalize Features) and switching to `L-BFGS-B` with 50 hidden neurons, `α = 0.1`, and `1000` max iterations reduced MSE by **38.2%** (`R² = 0.743`).
* **Business-Aligned Feature Selection in Clustering (Task 4):** Dropped `CustomerID`, `Gender`, and `Age` to segment shoppers strictly on `Annual Income` and `Spending Score`, yielding 5 clear retail marketing tiers (VIPs, High-Income/Careful Spenders, Everyday Shoppers, and Budget Segments).

---

## Repository Structure

```text
├── project buan 311.ows                  # Tasks 1–4: Data Prep, Classification, Regression, Clustering
├── projeject buan task 5 and 6.ows       # Tasks 5–6: Market Basket Analysis & Neural Networks
├── online_retail_market_basket.csv       # Preprocessed invoice-level basket dataset (Task 5)
├── BUAN 311 aasigment2 git.pdf           # Full analytical report with figures & tables
└── README.md
