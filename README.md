# Olist E-Commerce Analysis — Week 1 Assignment

WeIntern Pvt Ltd · Data Science Internship (Week 1)

Clean transactional Olist e-commerce data, compute core sales KPIs, review monthly and payment trends, and package findings for mentor review.

## Dataset Overview

| File | Rows | Columns | Used in Week 1 |
| :--- | ---: | ---: | :--- |
| `olist_orders_dataset.csv` | 99,441 | 8 | Yes — status, timestamps |
| `olist_order_items_dataset.csv` | 112,650 | 7 | Yes — item `price`, `freight_value`, `product_id` |
| `olist_products_dataset.csv` | 32,951 | 9 | Yes — category, listing & dimension fields |
| `olist_order_payments_dataset.csv` | 103,886 | 5 | Yes — `payment_type` on delivered orders |
| `olist_customers_dataset.csv` | 99,441 | 5 | Planned (Week 2) |
| `olist_order_reviews_dataset.csv` | 99,224 | 7 | Planned (Week 2) |
| `olist_sellers_dataset.csv` | 3,095 | 4 | Planned (Week 2) |
| `olist_geolocation_dataset.csv` | 1,000,163 | 5 | Planned (Week 2) |
| `product_category_name_translation.csv` | 71 | 2 | Planned (Week 2) |

## Tools & Libraries

- Python 3
- `pandas`
- `matplotlib`
- `plotly`

## What Was Done

1. **Cleaning (`notebooks/Task_1.ipynb`):** Inspected shapes, types, nulls, and duplicates; converted five order date columns to `datetime64[ns]`; kept missing approval/delivery timestamps intact so non-delivered orders stay intact; filled 610 missing categories with `"unknown"` (trimmed, lowercased); imputed missing product numeric fields with column medians; verified zero negative/zero prices and zero negative freight; exported `orders_cleaned.csv`, `order_items_cleaned.csv`, and `products_cleaned.csv`.
2. **Analysis (`notebooks/Task_2_&_Task_3.ipynb`):** Filtered to `order_status == "delivered"`, computed KPIs on item `price` (excluding freight), grouped revenue by category and month, and counted payment methods on delivered orders.
3. **Visuals & Report:** Built category, monthly-trend, and payment visuals plus a 2×2 Plotly subplot view, and compiled `reports/week1_olist_final_report.pdf`.

## Major Findings

- **Delivered item revenue:** R$ 13,221,498.11 across 96,478 delivered orders (97.02% of 99,441) and 110,197 items
- **Average order value:** R$ 137.04 (item price only)
- **Top category:** `beleza_saude` at R$ 1,233,131.72 (9.45% of categorized sales; top 10 hold 63.27%)
- **Top product:** `bb50f2e236e5eea0100680137654686c` at R$ 63,560.00
- **Peak month:** `2017-11` at R$ 987,765.37 (+52.37% month-over-month)
- **Checkout concentration:** `credit_card` (74.03%) and `boleto` (19.05%) account for 93.08% of the 100,756 payment records on delivered orders

## Folder Structure

```text
data-science-week1-assignment/
├── data/
│   ├── raw/
│   └── cleaned/
├── notebooks/
│   ├── Task_1.ipynb
│   └── Task_2_&_Task_3.ipynb
├── outputs/
│   ├── charts/
│   └── dashboard/
├── reports/
│   └── week1_olist_final_report.pdf
├── screenshots/
├── README.md
└── requirements.txt
```

## How to Run

```bash
pip install -r requirements.txt
```

1. Put the raw `olist_*.csv` files from the assignment bundle in `data/raw/`.
2. Run `notebooks/Task_1.ipynb` top-to-bottom to write the cleaned CSVs to `data/cleaned/`.
3. Point `notebooks/Task_2_&_Task_3.ipynb` at `data/cleaned/` (currently it reloads the raw CSVs), then run top-to-bottom.
4. Export static PNGs to `outputs/charts/` and run `fig.write_html("outputs/dashboard/dashboard.html")` for the interactive view.

## Known Caveats

- Raw Olist column names spell `length` as `lenght`.
- Edge months (`2016-09` to `2016-12`, plus `2018-08`) are partial/ramp-up periods.
- Replace any `₹` labels in `Task_2_&_Task_3.ipynb` with `R$` so currency matches Olist.

## Author

- **Name:** Bhabya Sinha
- **Program:** Data Science Internship — WeIntern Pvt Ltd
- **GitHub:** https://github.com/bhabyasinha002-pixel
