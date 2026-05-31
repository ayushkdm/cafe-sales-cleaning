# ☕ Cafe Sales Data Cleaning Project

A goal-oriented data cleaning applied to a real-world like cafe sales dataset containing **10,000 rows**. This project prepares raw, messy transactional data for **sales analysis** while also serving as a general-purpose cleaning reference for similar datasets.

[View Notebook](https://nbviewer.org/github/ayushkdm/cafe-sales-cleaning/blob/main/notebook/cafe-sales-cleaning.ipynb)

[View Dataset](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)

---

## 📌 Project Overview

Raw sales data is often riddled with missing values, wrong data types, corrupt entries, and unordered records. This project tackles all of these issues on a cafe sales dataset — transforming it into a clean, structured, analysis-ready format. The cleaned output is exported as an `.xlsx` file, ready to be plugged directly into any sales analysis or visualization workflow.

---

## 📁 Repository Structure

```
cafe-sales-cleaning/
│
├── data/
│   ├── raw/
│   │   └── dirty_cafe_sales.csv          # Original, unmodified dataset
│   └── cleaned/
│       └── cafe-sales-cleaned.xlsx     # Final cleaned output (Excel format)
│
├── notebook/
│   └── cafe-sales-cleaning.ipynb       # Step-by-step cleaning notebook
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🧹 Cleaning Steps Performed

| Step | Description |
|------|-------------|
| **Null Value Handling** | Detected missing values across all columns; filled using logic where possible, dropped where not recoverable |
| **Corrupt Value Treatment** | Identified and handled invalid entries such as `"ERROR"` and `"UNKNOWN"` — replaced using logic or dropped if unfixable |
| **Data Type Fixing** | Converted columns to correct types (e.g. `Transaction Date` to datetime, `Price Per Unit`, `Total Spent`, `Quantity` to numerics) |
| **Chronological Sorting** | Sorted all records by `Transaction Date` for time-series readiness |
| **Export to Excel** | Cleaned dataset exported as `.xlsx` for direct use in sales analysis tools |

---

## 📊 Dataset

- **Domain:** Cafe / Retail Sales
- **Raw Size:** 10,000 rows, 8 columns
- **Columns:** `Transaction ID`, `Item`, `Quantity`, `Price Per Unit`, `Total Spent`, `Payment Method`, `Location`, `Transaction Date`
- **Output Format:** Excel (`.xlsx`)

> ⚠️ The raw dataset is included for reference. Always use the cleaned version in `data/cleaned/` for analysis.

---

## 🎯 Cleaning Goals

This dataset was cleaned with two purposes in mind:

1. **Sales Analysis Ready** — sorted by date, correct types, no corrupt values, making it directly usable for revenue trends, item popularity, etc.
2. **General Purpose** — the cleaned dataset can be used for general purposes

---

## 🛠️ Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Core data manipulation and cleaning |
| `matplotlib` | Visualizing null distributions and data patterns |
| `xlsxwriter` | Exporting cleaned data to Excel format |
| `warnings` | Suppressing non-critical runtime warnings |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/ayushkdm/cafe-sales-cleaning.git
cd cafe-sales-cleaning
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook notebook/cafe-sales-cleaning.ipynb
```

---

## 💡 Key Takeaways

- Real-world transactional data contains not just nulls but corrupt placeholder values like `"ERROR"` and `"UNKNOWN"` that require logic-based treatment
- Chronological sorting is a critical but often overlooked step for time-series sales data
- Exporting to `.xlsx` makes the cleaned data immediately accessible to non-technical stakeholders

---

## 👤 Author

**Ayush Kadam**
[LinkedIn](https://www.linkedin.com/in/ayush-kadam-07009439b/) • [GitHub](https://github.com/ayushkdm)
