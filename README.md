*project overview* This project features 100 fully solved SQL questions using the AdventureWorks database, covering real-world business scenarios across sales, customers, employees, products, and operations.
Each solution is designed with clean code, optimized queries, and clear explanations to showcase strong analytical and problem-solving skills.
*What This Project Demonstrates*
Real business insights from AdventureWorks,
Clean, efficient, and production-ready query writing,
Ability to break down complex analytical problems into simple logic
*Skills Highlighted*
SQL Query Optimization,
Analytical Thinking,
Data Interpretation,
Problem-Solving,
Real-World Business Understanding


100 sql questions with solutions

-- 1.Count customers.
SELECT COUNT(*) FROM tbl_stg_customers

-- 2. Show first 10 products.
SELECT PRODUCTNAME FROM TBL_STG_PRD LIMIT 10

--  3. Count products per category (join).
SELECT TSP.CATEGORYNAME,COUNT(*) AS COUNT_OF_PRODUCTS
FROM TBL_STG_PRDCAT AS TSP
JOIN TBL_STG_PRDSUBCAT AS PS
ON 
TSP.PRODUCTCATEGORYKEY=PS.PRODUCTCATEGORYKEY
JOIN TBL_STG_PRD AS P
ON 
P.PRODUCTSUBCATEGORYKEY = PS.PRODUCTSUBCATEGORYKEY
GROUP BY 
        TSP.CATEGORYNAME


-- 4. Total orders in 2015.
SELECT COUNT(DISTINCT ORDERNUMBER) AS TOTAL_ORDERS FROM TBL_STG_SALES_2015

--  5.Total items sold in 2016.
SELECT SUM(ORDERQUANTITY) AS ITEMS_SOLD FROM TBL_STG_SALES_2016

-- 6.Max order quantity in 2017.
SELECT MAX(ORDERQUANTITY) AS MAX_ORDER_QUANTITY FROM TBL_STG_SALES_2017

-- 7. Show top 5 customers by id.
SELECT * FROM TBL_STG_CUSTOMERS ORDER BY CUSTOMERKEY LIMIT 5

-- 8. Min product price.
SELECT PRODUCTNAME,
MIN(PRODUCTPRICE) AS PRICE
FROM TBL_STG_PRD
GROUP BY PRODUCTNAME 
ORDER BY MIN(PRODUCTPRICE) 
LIMIT 1

-- 9. Products with null color.
SELECT * FROM TBL_STG_PRD WHERE PRODUCTCOLOR IS NULL

-- 10.Count territories.
SELECT COUNT(*) AS NO_OF_TERRITORY  FROM TBL_STG_TERRITORY

-- 11.Top 10 products by units sold in 2015.
SELECT P.PRODUCTKEY, 
       P. PRODUCTNAME,
       SUM(S.ORDERQUANTITY) COUNT_OF_ORDERQUANTITY
       FROM TBL_STG_SALES_2015 AS S
       JOIN TBL_STG_PRD AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY, 
                P. PRODUCTNAME
	   ORDER BY COUNT_OF_ORDERQUANTITY DESC
	   LIMIT 10
       
-- 12.Top 10 products by units sold in 2016.
SELECT P.PRODUCTKEY, 
       P. PRODUCTNAME,
       SUM(S.ORDERQUANTITY) COUNT_OF_ORDERQUANTITY
       FROM TBL_STG_SALES_2016 AS S
       JOIN TBL_STG_PRD AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY, 
                P. PRODUCTNAME
	   ORDER BY COUNT_OF_ORDERQUANTITY DESC
	   LIMIT 10
       
-- 13.Top 10 products by units sold in 2017.
SELECT P.PRODUCTKEY, 
       P. PRODUCTNAME,
       SUM(S.ORDERQUANTITY) COUNT_OF_ORDERQUANTITY
       FROM TBL_STG_SALES_2017 AS S
       JOIN TBL_STG_PRD AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY, 
                P. PRODUCTNAME
	   ORDER BY COUNT_OF_ORDERQUANTITY DESC
	   LIMIT 10
       
-- 14.Total units sold per year (2015).
SELECT SUM(ORDERQUANTITY) AS TOTALQUANTITY_SOLD_2015 FROM tbl_stg_sales_2015

-- 15.Total units sold per year (2016).
SELECT SUM(ORDERQUANTITY) AS TOTALQUANTITY_SOLD_2016 FROM tbl_stg_sales_2016

-- 16.Total units sold per year (2017).
SELECT SUM(ORDERQUANTITY) AS TOTALQUANTITY_SOLD_2017 FROM tbl_stg_sales_2017

-- 17.Top 5 customers by units in 2015.
SELECT CUSTOMERKEY,
      SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_PURCHASED
      FROM tbl_stg_SALES_2015 
      GROUP BY  CUSTOMERKEY
	  ORDER BY TOTAL_QUANTITY_PURCHASED DESC 
      LIMIT 5
      
-- 18.Top 5 customers by units in 2016.
SELECT CUSTOMERKEY,
      SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_PURCHASED
      FROM tbl_stg_SALES_2016 
      GROUP BY  CUSTOMERKEY
	  ORDER BY TOTAL_QUANTITY_PURCHASED DESC 
      LIMIT 5
      
-- 19.Top 5 customers by units in 2017.
SELECT CUSTOMERKEY,
      SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_PURCHASED
      FROM tbl_stg_SALES_2017
      GROUP BY  CUSTOMERKEY
	  ORDER BY TOTAL_QUANTITY_PURCHASED DESC 
      LIMIT 5
      
-- 20.Revenue per product in 2015 (use price * qty).
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2015 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
       
-- 21.Revenue per product in 2016.
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2016 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
                
-- 22.Revenue per product in 2017.
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2017 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
-- 23.Top 10 products by revenue in 2015.
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2015 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
	   ORDER BY REVENUE_PER_PRODUCT DESC
       LIMIT 10
       
-- 24.Top 10 products by revenue in 2016.
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2016 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
	   ORDER BY REVENUE_PER_PRODUCT DESC
       LIMIT 10
       
-- 25.Top 10 products by revenue in 2017.
SELECT P.PRODUCTKEY,
       P.PRODUCTNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS REVENUE_PER_PRODUCT
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2017 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY P.PRODUCTKEY,
                P.PRODUCTNAME
	   ORDER BY REVENUE_PER_PRODUCT DESC
       LIMIT 10
       
-- 26.Units sold per month in 2015.
SELECT MONTH(ORDERDATE)AS MONTHS,
       SUM(ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_sales_2015
       GROUP BY MONTHS
       
-- 27.Units sold per month in 2016.
SELECT MONTH(ORDERDATE)AS MONTHS,
       SUM(ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_sales_2016
       GROUP BY MONTHS
       
-- 28.Units sold per month in 2017.
SELECT MONTH(ORDERDATE)AS MONTHS,
       SUM(ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_sales_2017
       GROUP BY MONTHS
       
-- 29.Avg order quantity per order number in 2015.
SELECT ORDERNUMBER,
       AVG(ORDERQUANTITY)AS AVG_ORDERQUANTITY
       FROM tbl_stg_sales_2015
       GROUP BY ORDERNUMBER
       
-- 30.Avg order quantity per order number in 2016.
SELECT ORDERNUMBER,
       AVG(ORDERQUANTITY)AS AVG_ORDERQUANTITY
       FROM tbl_stg_sales_2016
       GROUP BY ORDERNUMBER
       
-- 31.Avg order quantity per order number in 2017.
SELECT ORDERNUMBER,
       AVG(ORDERQUANTITY)AS AVG_ORDERQUANTITY
       FROM tbl_stg_sales_2017
       GROUP BY ORDERNUMBER
       
-- 32.Number of orders per customer in 2015. 
SELECT CUSTOMERKEY,
COUNT(DISTINCT ORDERNUMBER)AS TOTAL_ORDERS
FROM tbl_stg_sales_2015
GROUP BY CUSTOMERKEY

-- 33. Number of orders per customer in 2016.   
SELECT CUSTOMERKEY,
COUNT(DISTINCT ORDERNUMBER)AS TOTAL_ORDERS
FROM tbl_stg_sales_2016
GROUP BY CUSTOMERKEY    

-- 34.Number of orders per customer in 2017.
SELECT CUSTOMERKEY,
COUNT(DISTINCT ORDERNUMBER)AS TOTAL_ORDERS
FROM tbl_stg_sales_2017
GROUP BY CUSTOMERKEY

-- 35.Top 3 categories by revenue in 2015. 
SELECT PC.PRODUCTCATEGORYKEY,
       PC.CATEGORYNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2)AS TOTAL_REVENUE
       FROM Tbl_stg_prdcat AS PC
       JOIN tbl_stg_prdsubcat AS PSC
       ON PC.PRODUCTCATEGORYKEY=PSC.PRODUCTCATEGORYKEY
       JOIN tbl_stg_prd AS P
       ON PSC.PRODUCTSUBCATEGORYKEY = P.PRODUCTSUBCATEGORYKEY
       JOIN Tbl_stg_sales_2015 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              PC.PRODUCTCATEGORYKEY,
              PC.CATEGORYNAME
		ORDER BY TOTAL_REVENUE DESC
        LIMIT 3
       
-- 36.Top 3 categories by revenue in 2016.    
SELECT PC.PRODUCTCATEGORYKEY,
       PC.CATEGORYNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2) AS TOTAL_REVENUE
       FROM Tbl_stg_prdcat AS PC
       JOIN tbl_stg_prdsubcat AS PSC
       ON PC.PRODUCTCATEGORYKEY=PSC.PRODUCTCATEGORYKEY
       JOIN tbl_stg_prd AS P
       ON PSC.PRODUCTSUBCATEGORYKEY = P.PRODUCTSUBCATEGORYKEY
       JOIN Tbl_stg_sales_2016 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              PC.PRODUCTCATEGORYKEY,
              PC.CATEGORYNAME
		ORDER BY TOTAL_REVENUE DESC
        LIMIT 3
        
-- 37.Top 3 categories by revenue in 2017.  
SELECT PC.PRODUCTCATEGORYKEY,
       PC.CATEGORYNAME,
       ROUND(SUM(P.PRODUCTPRICE*S.ORDERQUANTITY),2)AS TOTAL_REVENUE
       FROM Tbl_stg_prdcat AS PC
       JOIN tbl_stg_prdsubcat AS PSC
       ON PC.PRODUCTCATEGORYKEY=PSC.PRODUCTCATEGORYKEY
       JOIN tbl_stg_prd AS P
       ON PSC.PRODUCTSUBCATEGORYKEY = P.PRODUCTSUBCATEGORYKEY
       JOIN Tbl_stg_sales_2017 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              PC.PRODUCTCATEGORYKEY,
              PC.CATEGORYNAME
		ORDER BY TOTAL_REVENUE DESC
        LIMIT 3
        
-- 38.Top 5 subcategories by units in 2015.
SELECT PSC.PRODUCTSUBCATEGORYKEY,
       PSC.SUBCATEGORYNAME,
       SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_SOLD
       FROM tbl_stg_prdsubcat AS PSC
       JOIN tbl_stg_prd AS P
       ON  PSC.PRODUCTSUBCATEGORYKEY= P.PRODUCTSUBCATEGORYKEY
       JOIN tbl_stg_sales_2015 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PSC.PRODUCTSUBCATEGORYKEY,
                PSC.SUBCATEGORYNAME
	   ORDER BY TOTAL_QUANTITY_SOLD DESC
       LIMIT 5
       
-- 39.Top 5 subcategories by units in 2016. 
SELECT PSC.PRODUCTSUBCATEGORYKEY,
       PSC.SUBCATEGORYNAME,
       SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_SOLD
       FROM tbl_stg_prdsubcat AS PSC
       JOIN tbl_stg_prd AS P
       ON  PSC.PRODUCTSUBCATEGORYKEY= P.PRODUCTSUBCATEGORYKEY
       JOIN tbl_stg_sales_2016 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PSC.PRODUCTSUBCATEGORYKEY,
                PSC.SUBCATEGORYNAME
	   ORDER BY TOTAL_QUANTITY_SOLD DESC
       LIMIT 5
       
-- 40.Top 5 subcategories by units in 2017.  
SELECT PSC.PRODUCTSUBCATEGORYKEY,
       PSC.SUBCATEGORYNAME,
       SUM(ORDERQUANTITY) AS TOTAL_QUANTITY_SOLD
       FROM tbl_stg_prdsubcat AS PSC
       JOIN tbl_stg_prd AS P
       ON  PSC.PRODUCTSUBCATEGORYKEY= P.PRODUCTSUBCATEGORYKEY
       JOIN tbl_stg_sales_2017 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PSC.PRODUCTSUBCATEGORYKEY,
                PSC.SUBCATEGORYNAME
	   ORDER BY TOTAL_QUANTITY_SOLD DESC
       LIMIT 5
       
-- 41.Units per territory in 2015.
SELECT T.SALESTERRITORYKEY,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_territory AS T
       JOIN tbl_stg_sales_2015 AS S
       ON S.TERRITORYKEY=T.SALESTERRITORYKEY
       GROUP BY 
	   T.SALESTERRITORYKEY
       ORDER BY 
	   T.SALESTERRITORYKEY
       
-- 42.Units per territory in 2016
SELECT T.SALESTERRITORYKEY,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_territory AS T
       JOIN tbl_stg_sales_2016 AS S
       ON S.TERRITORYKEY=T.SALESTERRITORYKEY
       GROUP BY 
	   T.SALESTERRITORYKEY
       ORDER BY 
	   T.SALESTERRITORYKEY
       
-- 43.Units per territory in 2017.
SELECT T.SALESTERRITORYKEY,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD
       FROM tbl_stg_territory AS T
       JOIN tbl_stg_sales_2017 AS S
       ON S.TERRITORYKEY=T.SALESTERRITORYKEY
       GROUP BY 
	   T.SALESTERRITORYKEY
       ORDER BY 
	   T.SALESTERRITORYKEY 
       
-- 44.Top 5 customers by revenue in 2015.  
SELECT * FROM (
SELECT T.CUSTOMERKEY,
       T.FIRSTNAME,
       T.LASTNAME,
	   T.TOTAL_REVENUE,
       RANK() OVER(PARTITION BY T.CUSTOMERKEY ORDER BY  T.TOTAL_REVENUE DESC ) AS RANK_BY_REVENUE
FROM(
SELECT C.CUSTOMERKEY,
       C.FIRSTNAME,
       C.LASTNAME,
       SUM(P.PRODUCTPRICE*S.ORDERQUANTITY) AS TOTAL_REVENUE
	   FROM tbl_stg_customers AS C
       JOIN tbl_stg_sales_2015 AS S
       ON C.CUSTOMERKEY=S.CUSTOMERKEY
       JOIN tbl_stg_prd AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              C.CUSTOMERKEY,
			  C.FIRSTNAME,
              C.LASTNAME) AS T) AS R
WHERE R.RANK_BY_REVENUE <=5

-- 45.Top 5 customers by revenue in 2016.  
SELECT * FROM (
SELECT T.CUSTOMERKEY,
       T.FIRSTNAME,
       T.LASTNAME,
	   T.TOTAL_REVENUE,
       RANK() OVER(PARTITION BY T.CUSTOMERKEY ORDER BY  T.TOTAL_REVENUE DESC ) AS RANK_BY_REVENUE
FROM(
SELECT C.CUSTOMERKEY,
       C.FIRSTNAME,
       C.LASTNAME,
       SUM(P.PRODUCTPRICE*S.ORDERQUANTITY) AS TOTAL_REVENUE
	   FROM tbl_stg_customers AS C
       JOIN tbl_stg_sales_2016 AS S
       ON C.CUSTOMERKEY=S.CUSTOMERKEY
       JOIN tbl_stg_prd AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              C.CUSTOMERKEY,
			  C.FIRSTNAME,
              C.LASTNAME) AS T) AS R
WHERE R.RANK_BY_REVENUE <=5

-- 46.Top 5 customers by revenue in 2017. 
SELECT * FROM (
SELECT T.CUSTOMERKEY,
       T.FIRSTNAME,
       T.LASTNAME,
	   T.TOTAL_REVENUE,
       RANK() OVER(PARTITION BY T.CUSTOMERKEY ORDER BY  T.TOTAL_REVENUE DESC ) AS RANK_BY_REVENUE
FROM(
SELECT C.CUSTOMERKEY,
       C.FIRSTNAME,
       C.LASTNAME,
       SUM(P.PRODUCTPRICE*S.ORDERQUANTITY) AS TOTAL_REVENUE
	   FROM tbl_stg_customers AS C
       JOIN tbl_stg_sales_2017 AS S
       ON C.CUSTOMERKEY=S.CUSTOMERKEY
       JOIN tbl_stg_prd AS P
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY 
              C.CUSTOMERKEY,
			  C.FIRSTNAME,
              C.LASTNAME) AS T) AS R
WHERE R.RANK_BY_REVENUE <=5

-- 47.Avg order quantity per product in 2015.
SELECT PRODUCTKEY,
       AVG(ORDERQUANTITY) AS AVG_ORDER_QUANTITY
       FROM tbl_stg_sales_2015
       GROUP BY 
       PRODUCTKEY

-- 48.Avg order quantity per product in 2016.
SELECT PRODUCTKEY,
       AVG(ORDERQUANTITY) AS AVG_ORDER_QUANTITY
       FROM tbl_stg_sales_2016
       GROUP BY 
       PRODUCTKEY
       
-- 49.Avg order quantity per product in 2017. 
SELECT PRODUCTKEY,
       AVG(ORDERQUANTITY) AS AVG_ORDER_QUANTITY
       FROM tbl_stg_sales_2017
       GROUP BY 
       PRODUCTKEY
   
-- 50.Number of unique SKUs sold in 2015.
SELECT PRODUCTSKU,
       COUNT(ORDERNUMBER) AS TOTAL_UNITS_SOLD
       FROM Tbl_stg_prd AS P
       JOIN tbl_stg_sales_2015 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PRODUCTSKU
       
-- 51.Number of unique SKUs sold in 2016.
SELECT PRODUCTSKU,
       COUNT(ORDERNUMBER) AS TOTAL_UNITS_SOLD
       FROM Tbl_stg_prd AS P
       JOIN tbl_stg_sales_2016 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PRODUCTSKU
       
-- 52.Number of unique SKUs sold in 2017.
SELECT PRODUCTSKU,
       COUNT(ORDERNUMBER) AS TOTAL_UNITS_SOLD
       FROM Tbl_stg_prd AS P
       JOIN tbl_stg_sales_2017 AS S
       ON P.PRODUCTKEY=S.PRODUCTKEY
       GROUP BY PRODUCTSKU
       
-- 53.Customers with email missing.
SELECT * FROM tbl_stg_customers 
WHERE EMAILADDRESS IS NULL 
OR 
EMAILADDRESS = " "

-- 54.Avg customer income.
SELECT AVG(ANNUALINCOME) AS AVG_INCOME
FROM tbl_stg_customers

-- 55.Count customers by education.
SELECT EDUCATIONLEVEL,
       COUNT(*) AS NO_OF_CUSTOMERS
       FROM tbl_stg_customers
       GROUP BY 
       EDUCATIONLEVEL
       
-- 56.Products with price > cost.
SELECT * FROM tbl_stg_PRD
WHERE
PRODUCTCOST<PRODUCTPRICE

-- 57.Products with negative margin (price < cost).
SELECT * FROM tbl_stg_PRD
WHERE
PRODUCTCOST>PRODUCTPRICE

-- 58.Count products per color.
SELECT PRODUCTCOLOR,
	   COUNT(*) AS NO_OF_PRODUCTS
       FROM TBL_STG_PRD
       GROUP BY PRODUCTCOLOR
       
-- 59.Top 10 orders by line items in 2015 (most lines per order).
SELECT * FROM (
SELECT ORDERNUMBER,
       ORDERLINEITEM,
       COUNT(*) AS ORDER_COUNT,
       RANK()OVER(PARTITION BY ORDERNUMBER ORDER BY COUNT(*) DESC) AS RNK_BY_ORDER
       FROM TBL_STG_SALES_2015
       GROUP BY 
       ORDERNUMBER,
       ORDERLINEITEM) AS A
       WHERE A.RNK_BY_ORDER <=10    
       
-- 60.Top 10 orders by line items in 2016.
SELECT * FROM (
SELECT ORDERNUMBER,
       ORDERLINEITEM,
       COUNT(*) AS ORDER_COUNT,
       RANK()OVER(PARTITION BY ORDERNUMBER ORDER BY COUNT(*) DESC) AS RNK_BY_ORDER
       FROM TBL_STG_SALES_2016
       GROUP BY 
       ORDERNUMBER,
       ORDERLINEITEM) AS A
       WHERE A.RNK_BY_ORDER <=10 
       
-- 61.Top 10 orders by line items in 2017.
SELECT * FROM (
SELECT ORDERNUMBER,
       ORDERLINEITEM,
       COUNT(*) AS ORDER_COUNT,
       RANK()OVER(PARTITION BY ORDERNUMBER ORDER BY COUNT(*) DESC) AS RNK_BY_ORDER
       FROM TBL_STG_SALES_2017
       GROUP BY 
       ORDERNUMBER,
       ORDERLINEITEM) AS A
       WHERE A.RNK_BY_ORDER <=10 
       
-- 62.First and last order date in 2015.
SELECT MIN(ORDERDATE) AS FIRST_ORDER,
	   MAX(ORDERDATE) AS LAST_ORDER
       FROM TBL_STG_SALES_2015
       
-- 63.First and last order date in 2016.
SELECT MIN(ORDERDATE) AS FIRST_ORDER,
	   MAX(ORDERDATE) AS LAST_ORDER
       FROM TBL_STG_SALES_2016
       
-- 64.First and last order date in 2017.
SELECT MIN(ORDERDATE) AS FIRST_ORDER,
	   MAX(ORDERDATE) AS LAST_ORDER
       FROM TBL_STG_SALES_2017
       
-- 65.Orders with same stock and order date in 2015.
SELECT ORDERNUMBER,
       STOCKDATE,
	   ORDERDATE
       FROM tbl_stg_sales_2015
       WHERE 
       STOCKDATE=ORDERDATE
       
-- 66.Orders with same stock and order date in 2016.
SELECT ORDERNUMBER,
       STOCKDATE,
	   ORDERDATE
       FROM tbl_stg_sales_2016
       WHERE 
       STOCKDATE=ORDERDATE
       
-- 67.Orders with same stock and order date in 2017.
SELECT ORDERNUMBER,
       STOCKDATE,
	   ORDERDATE
       FROM tbl_stg_sales_2017
       WHERE 
       STOCKDATE=ORDERDATE
       
-- 68.Customers with high income >100k.
SELECT * FROM TBL_STG_CUSTOMERS
WHERE ANNUALINCOME > 100000

-- 69.Customers who own home.
SELECT * FROM TBL_STG_CUSTOMERS
WHERE HOMEOWNER = "Y"

-- 70.Avg product cost by category.
SELECT 
PC.CATEGORYNAME,
AVG(P.PRODUCTCOST) AS AVG_PRODUCT_COST
FROM tbl_stg_prdcat AS PC
JOIN tbl_stg_prdsubcat AS PSC
ON PC.ProductCategoryKey=PSC.ProductCategoryKey
JOIN tbl_stg_prd AS P
ON P.PRODUCTSUBCATEGORYKEY = PSC.PRODUCTSUBCATEGORYKEY
GROUP BY PC.CATEGORYNAME 

-- 71.average orders per month in 2015.
SELECT A.MONTHS,
       AVG(A.COUNT_OF_ORDERS) AVG_ORDERS
       FROM(
SELECT MONTH(ORDERDATE)AS MONTHS,
       count(*) AS COUNT_OF_ORDERS
       FROM tbl_stg_sales_2015
       GROUP BY MONTHS) A
       GROUP BY A.MONTHS
       
-- 72.Count orders per month in 2016.
SELECT A.MONTHS,
       AVG(A.COUNT_OF_ORDERS) AVG_ORDERS
       FROM(
SELECT MONTH(ORDERDATE)AS MONTHS,
       count(*) AS COUNT_OF_ORDERS
       FROM tbl_stg_sales_2016
       GROUP BY MONTHS) A
       GROUP BY A.MONTHS
       
-- 73.Count orders per month in 2017.
SELECT A.MONTHS,
       AVG(A.COUNT_OF_ORDERS) AVG_ORDERS
       FROM(
SELECT MONTH(ORDERDATE)AS MONTHS,
       count(*) AS COUNT_OF_ORDERS
       FROM tbl_stg_sales_2017
       GROUP BY MONTHS) A
       GROUP BY A.MONTHS
       
-- 74.Customers who bought a given SKU (example SKU 'BK-R93R-62').
SELECT DISTINCT S.CUSTOMERKEY,
	   P.PRODUCTSKU
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2015 AS S
       ON p.ProductKey = s.ProductKey
       WHERE p.ProductSKU ="BK-R93R-62"

-- 75.Customers who bought SKU in 2016 (same).
SELECT DISTINCT S.CUSTOMERKEY,
	   P.PRODUCTSKU
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2016 AS S
       ON p.ProductKey = s.ProductKey
       WHERE p.ProductSKU ="BK-R93R-62"
       
-- 76.Customers who bought SKU in 2017 (same).
SELECT DISTINCT S.CUSTOMERKEY,
	   P.PRODUCTSKU
       FROM tbl_stg_prd AS P
       JOIN tbl_stg_sales_2017 AS S 
       ON p.ProductKey = s.ProductKey
       WHERE p.ProductSKU ="BK-R93R-62"
       
-- 77.Most sold size in 2015.
SELECT P.PRODUCTSIZE,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD 
       FROM TBL_STG_PRD AS P
       JOIN tbl_stg_sales_2015 AS S
       ON S.PRODUCTKEY=P.PRODUCTKEY
       GROUP BY P.PRODUCTSIZE
       ORDER BY UNITS_SOLD DESC
       
-- 78.Most sold size in 2016.
SELECT P.PRODUCTSIZE,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD 
       FROM TBL_STG_PRD AS P
       JOIN tbl_stg_sales_2016 AS S
       ON S.PRODUCTKEY=P.PRODUCTKEY
       GROUP BY P.PRODUCTSIZE
       ORDER BY UNITS_SOLD DESC
       
-- 79.Most sold size in 2017.
SELECT P.PRODUCTSIZE,
       SUM(S.ORDERQUANTITY) AS UNITS_SOLD 
       FROM TBL_STG_PRD AS P
       JOIN tbl_stg_sales_2017 AS S
       ON S.PRODUCTKEY=P.PRODUCTKEY
       GROUP BY P.PRODUCTSIZE
       ORDER BY UNITS_SOLD DESC
       
-- 80.Repeat buyers in 2015 (customers with >1 order).
SELECT CUSTOMERKEY,       
       COUNT(DISTINCT ORDERNUMBER) AS NO_OF_PURCHASES
       FROM tbl_stg_sales_2015
       GROUP BY CUSTOMERKEY
	   HAVING COUNT(DISTINCT ORDERNUMBER)>1

-- 81.Repeat buyers in 2016 (customers with >1 order).
SELECT CUSTOMERKEY,       
       COUNT(DISTINCT ORDERNUMBER) AS NO_OF_PURCHASES
       FROM tbl_stg_sales_2016
       GROUP BY CUSTOMERKEY
	   HAVING COUNT(DISTINCT ORDERNUMBER)>1
       
-- 82.Repeat buyers in 2017 (customers with >1 order).
SELECT CUSTOMERKEY,       
       COUNT(DISTINCT ORDERNUMBER) AS NO_OF_PURCHASES
       FROM tbl_stg_sales_2017
       GROUP BY CUSTOMERKEY
	   HAVING COUNT(DISTINCT ORDERNUMBER)>1
       
-- 83.Products never sold in 2015.
SELECT PRODUCTKEY,
       PRODUCTNAME
       FROM TBL_STG_PRD 
       WHERE PRODUCTKEY 
       NOT IN
	   (SELECT DISTINCT PRODUCTKEY FROM tbl_stg_sales_2015)
       
-- 84. Products never sold in 2016.
SELECT PRODUCTKEY,
       PRODUCTNAME
       FROM TBL_STG_PRD 
       WHERE PRODUCTKEY 
       NOT IN
	   (SELECT DISTINCT PRODUCTKEY FROM tbl_stg_sales_2016)
       
-- 85.Products never sold in 2017.   
SELECT PRODUCTKEY,
       PRODUCTNAME
       FROM TBL_STG_PRD 
       WHERE PRODUCTKEY 
       NOT IN
	   (SELECT DISTINCT PRODUCTKEY FROM tbl_stg_sales_2017)  
       
-- 86. customers whose first name starts with ‘A’ 
SELECT * FROM tbl_stg_customers
WHERE FIRSTNAME LIKE "A%"

-- 87.emails containing 'gmail'
SELECT * FROM tbl_stg_customers
WHERE EMAILADDRESS 
LIKE "%GMAIL%"

-- 88. Show each product category along with a comma-separated list of all its subcategories.
SELECT PC.CATEGORYNAME,
       GROUP_CONCAT(PSC.SUBCATEGORYNAME) AS SUBCATEGORYNAMES
       FROM tbl_stg_prdsubcat AS PSC
       JOIN tbl_stg_prdcat AS PC
       ON PC.ProductCategoryKey=PSC.ProductCategoryKey
       GROUP BY PC.CATEGORYNAME
       
-- 89.Customers by marital status.   
SELECT * FROM  tbl_stg_customers
WHERE MARITALSTATUS = "M"

-- 90.Count students (education = 'High School'). 
SELECT EDUCATIONLEVEL,
	   COUNT(*) AS STUDENT_COUNT
       FROM tbl_stg_customers
       WHERE EDUCATIONLEVEL = "HIGH SCHOOL"
       GROUP BY EDUCATIONLEVEL
	 
-- 91.Products count by model name.
SELECT MODELNAME,
       COUNT(*) AS COUNT_OF_PRODUCT
       FROM TBL_STG_PRD
       GROUP BY MODELNAME
       
-- 92.Average product price per subcategory in 2015 sales (only sold items).     
SELECT sub.SubcategoryName, AVG(p.ProductPrice) AS avg_price
FROM tbl_stg_sales_2015 AS s
JOIN tbl_stg_prd AS p
ON s.ProductKey = p.ProductKey
JOIN tbl_stg_prdsubcat AS sub
ON p.ProductSubcategoryKey = sub.ProductSubcategoryKey
GROUP BY sub.SubcategoryName

-- 93.Top 5 countries by units in 2015.  
   SELECT COUNTRY,
          SUM(ORDERQUANTITY) AS TOTAL_QUANTITY
          FROM tbl_stg_sales_2015 AS S
          JOIN tbl_stg_territory AS T
          ON S.TERRITORYKEY = T.SALESTERRITORYKEY
          GROUP BY COUNTRY
          ORDER BY TOTAL_QUANTITY DESC 
          LIMIT 5
          
-- 94.Top 5 countries by units in 2016.   
  SELECT COUNTRY,
          SUM(ORDERQUANTITY) AS TOTAL_QUANTITY
          FROM tbl_stg_sales_2016 AS S
          JOIN tbl_stg_territory AS T
          ON S.TERRITORYKEY = T.SALESTERRITORYKEY
          GROUP BY COUNTRY
          ORDER BY TOTAL_QUANTITY DESC 
          LIMIT 5   
          
-- 95.Top 5 countries by units in 2017.    
  SELECT COUNTRY,
          SUM(ORDERQUANTITY) AS TOTAL_QUANTITY
          FROM tbl_stg_sales_2017 AS S
          JOIN tbl_stg_territory AS T
          ON S.TERRITORYKEY = T.SALESTERRITORYKEY
          GROUP BY COUNTRY
          ORDER BY TOTAL_QUANTITY DESC 
          LIMIT 5  
          
-- 96.Customers with income null.    
SELECT * FROM   tbl_stg_customers
WHERE ANNUALINCOME IS NULL 
OR ANNUALINCOME = 0

-- 97.Products with same name duplicates. 
SELECT PRODUCTNAME,
       COUNT(*)
       FROM TBL_STG_PRD
       GROUP BY PRODUCTNAME
       HAVING COUNT(*) >1
       
-- 98.Orders that shipped same day in 2015 (StockDate = OrderDate).   
SELECT ORDERNUMBER,
       STOCKDATE,
       ORDERDATE   
       FROM tbl_stg_sales_2015
       WHERE STOCKDATE=ORDERDATE
       
-- 99.Orders that shipped same day in 2016. 
SELECT ORDERNUMBER,
       STOCKDATE,
       ORDERDATE   
       FROM tbl_stg_sales_2016
       WHERE STOCKDATE=ORDERDATE
       
-- 100.Orders that shipped same day in 2017.
 SELECT ORDERNUMBER,
       STOCKDATE,
       ORDERDATE   
       FROM tbl_stg_sales_2017
       WHERE STOCKDATE=ORDERDATE
 
 
 
 
 
