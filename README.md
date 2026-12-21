Amazon India Sales Dashboard

Student: Sameer Kumar Behera  |  Tool used: Excel

## 1. Project overview
This dashboard helps Amazon India's management track sales, profit and order outcomes in one place. It shows which categories, products, states, payment methods and fulfillment methods drive the business, and where orders are lost to returns and cancellations.

## 2. Dataset
10,000 orders and 13 columns, dated 1 January 2024 to 30 August 2026. The columns are Order_ID, Order_Date, Category, Product, Quantity, Unit_Price_INR, Discount_Pct, Total_Sales_INR, Profit_INR, Payment_Method, Fulfillment, Order_Status and Ship_State.

The dashboard answers four questions:
1. How is the business performing overall?
2. Which categories and products drive the business?
3. How many orders succeed and how many are lost?
4. Which payment methods, fulfillment methods and states bring business?

## 3. Data preparation
- Checks done: no missing values, no duplicate rows and no duplicate Order_IDs. Order_Date is stored as text in YYYY-MM-DD format, so months are matched on its first 7 characters.
- Fields I created: monthly (Year-Month) sales and profit summaries, January–August totals for like-for-like comparison, margin %, return rate and cancellation rate. These are in the `Calculations` sheet.
- How I treated cancelled and returned orders: they are included in Total Sales and order counts, so the headline shows all orders placed. They carry zero profit. Their sales value (about ₹1.56 Cr, 10.0% of sales) is shown separately as sales lost.

## 4. KPI definitions
- Total Sales = `SUM(Data!H2:H10001)` (₹15.58 Cr)
- Total Profit = `SUM(Data!I2:I10001)` (₹3.32 Cr)
- Total Orders = `COUNTA(Data!L2:L10001)` (10,000)
- Units Sold = `SUM(Data!E2:E10001)` (24,926)
- Avg Order Value = Total Sales / Total Orders (₹15,579)
- Profit Margin % = Total Profit / Total Sales (21.3%)
- Return Rate % = Returned orders / Total orders (4.85%)
- Cancellation Rate % = Cancelled orders / Total orders (5.00%)
- Sales change = Jan–Aug 2026 sales / Jan–Aug 2025 sales − 1 (+7.5%; profit +9.6%)

## 5. Dashboard preview
![Dashboard](screenshots/dashboard.png)

## 6. Key findings
1. Electronics & Mobiles gives about 79% of sales and profit, and the top 5 products all belong to it. The business depends heavily on one category.
2. About 1 in 10 orders is returned or cancelled, worth about ₹1.56 Cr in sales that earns no profit.
3. Sales were flat from 2024 to 2025 (₹5.70 Cr and ₹5.74 Cr), but January–August 2026 is 7.5% ahead of the same period in 2025.
4. Maharashtra, Karnataka and Delhi together give about 49% of sales. UPI brings about 50% and Amazon (FBA) about 69%.
5. Seller Flex has a higher cancellation rate (6.3%) than Amazon FBA (4.6%).

## 7. Recommendations
1. Keep the top electronics products in stock, and grow Home & Kitchen to reduce dependence on one category (finding 1).
2. Record a reason for every return and cancellation, and check electronics quality and product descriptions first (finding 2).
3. Find out what drove June–July 2026 sales and whether it can be repeated (finding 3).
4. Investigate why Seller Flex orders are cancelled more often (finding 5).

## 8. How to use the dashboard
Open the `Dashboard` sheet and read it from top to bottom. Each of the four sections has KPIs or charts followed by an insight and a recommendation. The `Calculations` sheet shows the formulas behind them, and the `Data` sheet holds the orders. The dashboard is a static view with no slicers or filters.

## 9. Limitations
- There are no interactive slicers or filters.
- Data ends on 30 August 2026, so 2026 is not a full year.
- There are no return or cancellation reasons, so their causes cannot be identified.
- There is no customer-level data, so repeat purchases and customer segments are not covered.
- Headline sales include returned and cancelled orders, so they are higher than realised sales.
