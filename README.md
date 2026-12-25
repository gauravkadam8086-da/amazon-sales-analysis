# Amazon Sales Data Analysis (Excel)

An Excel dashboard analysing 50,000 sales orders from 2022 and 2023.

![Dashboard](Amazonsales.png)

## Objective
Find how sales differ by product category, region, payment method and time.

## Dataset
- 50,000 orders
- Columns: order ID, order date, product ID, category, price, discount percent, quantity sold, region, payment method, rating, review count, discounted price, total revenue, weekday/weekend

## Tools
Microsoft Excel: formulas, Pivot Tables, Pivot Charts, Slicer

## Key findings
| Metric | Result |
|---|---|
| Total revenue | 32.87 million |
| Units sold | 149,970 |
| Total discount given | 5.05 million (13.3% of list value) |
| Top category by revenue | Beauty (5.55 million) |
| Top region by revenue | Middle East (8.30 million) |
| Top payment method by revenue | Wallet (6.68 million) |
| Best month by revenue (both years combined) | January (2.88 million) |

Revenue is spread very evenly: the highest and lowest categories differ by less than 3%.

## Data note
One order has a blank date, so it is not included in month-wise results.

## How to use
1. Download `amazon_sales_dataset.xlsx`.
2. Open it in desktop Excel.
3. Go to the Dashboard sheet and use the month slicer to filter.

## Author
Gaurav Kadam, [LinkedIn](https://www.linkedin.com/in/gaurav-kadam-a9710b377/)
