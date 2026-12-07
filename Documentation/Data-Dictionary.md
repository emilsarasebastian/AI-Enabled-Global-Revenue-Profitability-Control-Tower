
# Data Dictionary
## Global Sales Performance & Profitability Dashboard

| Field Name | Data Type | Description |
|---|---|---|
| Order_ID | String | Unique transaction identifier |
| Order_Date | Date | Date of the sales transaction |
| Region | String | Geographical sales region |
| Country | String | Country where the order originated |
| Product_Category | String | Main product classification |
| Product_Name | String | Individual product name |
| Sales | Decimal | Revenue generated in USD |
| Profit | Decimal | Profit generated in USD |
| Quantity | Integer | Number of units sold |
| Discount | Decimal | Discount percentage applied |
| Customer_Segment | String | Customer classification |

## Dataset Information

- Total Records: 500
- Total Fields: 11
- Format: CSV
- Currency: USD
- Data Type: Synthetic

## Data Quality Considerations

The dataset will be checked for:

- Missing values
- Duplicate order IDs
- Incorrect data types
- Invalid dates
- Negative or inconsistent sales values
- Profit and discount consistency

## Analytical Measures

### Total Sales
Sum of all sales transactions.

### Total Profit
Sum of all recorded profit values.

### Profit Margin
Total Profit divided by Total Sales, multiplied by 100.

### Average Order Value
Total Sales divided by the distinct number of orders.

### Sales Growth
Percentage change in sales compared with the previous year.
