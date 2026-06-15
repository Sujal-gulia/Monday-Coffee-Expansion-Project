# Monday Coffee Expansion SQL Project

## Objective
The goal of this project is to analyze the sales data of Monday Coffee, a company that has been selling its products online since January 2023, and to recommend the top three major cities in India for opening new coffee shop locations based on consumer demand and sales performance.

## Approach
The analysis uses 4 relational tables (city, customers, products, sales) joined via SQL to answer 10 business questions, ranging from basic aggregation to ranking and time-series growth analysis using window functions.

**Sample queries:**

Ranking top-selling products per city using DENSE_RANK():

SELECT *
FROM (
    SELECT
        ci.city_name,
        p.product_name,
        COUNT(s.sale_id) AS total_orders,
        DENSE_RANK() OVER (
            PARTITION BY ci.city_name 
           ORDER BY COUNT(s.sale_id) DESC
        ) AS rank
    FROM sales s
    JOIN products p ON s.product_id = p.product_id
    JOIN customers c ON c.customer_id = s.customer_id
    JOIN city ci ON ci.city_id = c.city_id
    GROUP BY 1, 2
) t1
WHERE rank <= 3;
Calculating month-over-month sales growth using LAG():
WITH monthly_sales AS (
    SELECT
        ci.city_name,
        EXTRACT(MONTH FROM sale_date) AS month,
        EXTRACT(YEAR FROM sale_date) AS year,
        SUM(s.total) AS total_sale
    FROM sales s
    JOIN customers c ON c.customer_id = s.customer_id
    JOIN city ci ON ci.city_id = c.city_id
    GROUP BY 1, 2, 3
),
growth AS (
    SELECT
        city_name, month, year, total_sale,
        LAG(total_sale) OVER (
            PARTITION BY city_name ORDER BY year, month
        ) AS last_month_sale
    FROM monthly_sales
)
SELECT
    city_name, month, year, total_sale, last_month_sale,
    ROUND((total_sale - last_month_sale)::numeric 
          / last_month_sale::numeric * 100, 2) AS growth_pct
FROM growth
WHERE last_month_sale IS NOT NULL;

The full set of 10 queries — covering revenue by city, customer segmentation, rent-adjusted profitability, and market potential ranking — is in Solutions.sql.

## Key Questions
1. **Coffee Consumers Count**  
   How many people in each city are estimated to consume coffee, given that 25% of the population does?

2. **Total Revenue from Coffee Sales**  
   What is the total revenue generated from coffee sales across all cities in the last quarter of 2023?

3. **Sales Count for Each Product**  
   How many units of each coffee product have been sold?

4. **Average Sales Amount per City**  
   What is the average sales amount per customer in each city?

5. **City Population and Coffee Consumers**  
   Provide a list of cities along with their populations and estimated coffee consumers.

6. **Top Selling Products by City**  
   What are the top 3 selling products in each city based on sales volume?

7. **Customer Segmentation by City**  
   How many unique customers are there in each city who have purchased coffee products?

8. **Average Sale vs Rent**  
   Find each city and their average sale per customer and avg rent per customer

9. **Monthly Sales Growth**  
   Sales growth rate: Calculate the percentage growth (or decline) in sales over different time periods (monthly).

10. **Market Potential Analysis**  
    Identify top 3 city based on highest sales, return city name, total sale, total rent, total customers, estimated  coffee consumer
    

## Recommendations
After analyzing the data, the recommended top three cities for new store openings are:

**City 1: Pune**  
1. Average rent per customer is very low.  
2. Highest total revenue.  
3. Average sales per customer is also high.

**City 2: Delhi**  
1. Highest estimated coffee consumers at 7.7 million.  
2. Highest total number of customers, which is 68.  
3. Average rent per customer is 330 (still under 500).

**City 3: Jaipur**  
1. Highest number of customers, which is 69.  
2. Average rent per customer is very low at 156.  
3. Average sales per customer is better at 11.6k.

---
