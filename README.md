# Market Basket Analysis for Upselling & Cross-Selling

## 📌 Project Overview
Market Basket Analysis uncovers hidden relationships between items that customers frequently buy together. This data science project uses association rule mining to identify strong product combinations, helping businesses boost revenue through targeted upselling, cross-selling, and product bundling.

## 🛠️ Tools & Technologies Used
* **Language:** Python
* **Environment:** Google Colab / Jupyter Notebook
* **Libraries:** Pandas, NumPy, MLxtend (Apriori & Association Rules), Matplotlib, Seaborn

## 📊 Dataset
* **Source:** Retail / Groceries Transaction Dataset (CSV)
* **Key Features:** Transaction ID / Member Number, Date, and Item Description.

## 🚀 Project Workflow
1. **Data Preprocessing:** Cleaned transaction records and grouped items purchased together into a basket format.
2. **One-Hot Encoding:** Converted transaction baskets into a binary matrix (`0` and `1`) required for rule mining.
3. **Apriori Algorithm:** Identified frequent itemsets meeting a minimum support threshold.
4. **Association Rules:** Generated rules and evaluated product pairings using **Support**, **Confidence**, and **Lift** metrics.

## 💡 Key Insights
* Identified high-lift product pairs (e.g., staple items bought alongside complementary add-ons) ideal for **"Frequently Bought Together"** recommendations.
* Highlighted top-selling anchor items that can drive cross-category promotions and store layout bundling.

## 📂 Repository Files
* `Market_Basket_Analysis.ipynb` – Complete Python code, association rules table, and visualizations.
* `Market_Basket_Report.pdf` – Detailed project summary report with screenshots and business recommendations.

