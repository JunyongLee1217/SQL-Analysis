# Problem Statement
Danny wants to use the data to answer a few simple questions about his customers, especially about their visiting patterns, how much money they’ve spent and also which menu items are their favourite. Having this deeper connection with his customers will help him deliver a better and more personalised experience for his loyal customers.

He plans on using these insights to help him decide whether he should expand the existing customer loyalty program - additionally he needs help to generate some basic datasets so his team can easily inspect the data without needing to use SQL.

Danny has provided you with a sample of his overall customer data due to privacy issues - but he hopes that these examples are enough for you to write fully functioning SQL queries to help him answer his questions!

# ER Diagram
![#1Diagram](ER_Diagram.png)


## 1. What is the total amount each customer spent at the restaurant?

```sql
SELECT S.customer_id, SUM(M.price) AS total_spent
FROM sales S
    INNER JOIN menu M ON S.product_id = M.product_id
GROUP BY S.customer_id
```
### [Approach]
**This answer allows us to identify high-value segments (VIPs) to prioritize infrastructure and support resources.**

Use an `INNER JOIN` to ensure the optimizer can prune non-matching rows immediately.
 
 **At a million scale, I would check if the `menu` table is small enough to be a Broadcast Join (chaced on a ll nodes) to avoid reshuffling the massive `sales` table.**

Only selected `customer_id` and `price` to minimize I/O.


## 2. How many days has each customer visited the restaurant?

```sql
SELECT S.customer_id, COUNT(DISTINCT S.order_date) AS distinct_visit_count
FROM sales S
GROUP BY S.customer_id

```
### [Approach]
**This allows us to quantify customer retention and stickiness of the platform.**  
Cardinality Check: `COUNT(DISTINCT)` can be expensive on millions rows as it requires a global sort.  
If the dataset was billion of rows, I would consider `Approx_Count_Distinct`(HyperLogLog) if a 1% error margin is acceptable for speed. Here, I stick to `DISTINCT` but ensure `order_date` is a partitioned or indexed column.


## 3. What was the first item from the menu purchased by each customer?
```sql
WITH salesWithRank AS (
    SELECT S.customer_id, product_id, order_date,
    RANK() OVER (PARTITION BY customer_id ORDER BY order_date ASC) AS RankVal
    FROM sales S
)
SELECT SR.customer_id, M.product_name
FROM salesWithRank SR
    INNER JOIN menu M ON SR.product_id= M.product_id
WHERE RankVal = 1
GROUP BY SR.customer_id, M.product_name

```
### [Approach]
**This is to analyze the 'Hook' product that successfully converts a lead into a customer.**  
`RANK()` is preferred over `ROW_NUMBER()` if we want to capture multiple items bought in the same first transaction.
By definining the CTE, the engine can often filter `RankVal = 1` before performing the heavy join with the `menu` table.

## 4. What is the most purchased item on the menu and how many times was it purchased by all customers?
```sql
SELECT TOP 1 M.proudct_name, 
    COUNT(S.product_id) AS purchaseQty
FROM sales S 
    INNER JOIN menu M ON S.product_id = M.product_id
GROUP BY M.product_name
ORDER BY 2 DESC
```
### [Approach]
**This answer is to drive supply chain forecasting and inventory buffer levels.**  
`GROUP BY` on a string `product_name` is slower than an ID. In a scalable scenario, I would gorup by `product_id` first, then join the name at the very last step to reduce the amount of string data processed in memory.


## 5. Which item was the most popular for each customer?
```sql
WITH MenuRank AS (
    SELECT S.customer_id, M.product_id, COUNT(*) AS qty
        RANK() OVER(PARTITION BY S.customer_id ORDER BY COUNT(*)) AS rankVal
    FROM sales S 
    GROUP BY S.customer_id, M.product_id
)
SELECT MR.customer_id, M.product_name, MR.qty
FROM MenuRank MR 
    INNER JOIN  menu M ON MR.product_id = M.product_id
WHERE MR.rankVal = 1

```
### [Approach]
**This enables personalized UI/UX by surfacing the user's favorite category on their home screen.**  
I perform the aggregation `COUNT()` and ranking in a single pass over the large table.  
I avoid joining the `menu` table inside the CTE to prevent the engine from duplicating string data for millions of rows before they are filtered.

## 6. Which item was purchased first by the customer after they became a member?

```sql
WITH OrderByDate AS (
    SELECT S.customer_id, M.product_name,
        ROW_NUMBER() OVER(PARTITION BY S.customer_id ORDER BY S.order_date ASC) AS rowNum
    FROM sales S
        INNER JOIN members MEM ON S.customer_id = M.customer_id
        INNER JOIN menu M ON S.product_id = M.product_id 
    WHERE S.order_date >= M.join_date
)
SELECT OBD.customer_id, OBD.product_name
FROM OrderByDate OBD
WHERE rowNum = 1
```

### [Approach]
**This measures "Member Onboarding" success and immediate interest after sign-up.**  
The `WHERE S.order_date >= M.join_date` is critical. It allows the engine to ignore years of historical data, significantly reducing the shuffled row count. 
The `ROW_NUMBER()` is used here because 'first purchase` implies a single record in an event-driven system.  


## 7. Which item was purchased just before the customer became a member?
```sql
WITH OrderbyDate AS (
    SELECT S.customer_id, M.product_name,
        RANK() OVER(PARTITION BY S.customer_id ORDER BY S.order_date DESC) AS rankVal
    FROM sales S
        INNER JOIN members MEM ON S.customer_id = MEM.customer_id
        INNER JOIN menu M ON S.product_id = M.product_id
    WHERE S.order_date < MEM.join_date
)
SELECT customer_id, product_name
FROM OrderbyDate 
WHERE rankVal = 1
```

### [Approach]
**This identifies the "Conversion Catalyst" - the last thing the customer bought before deciding the membership was worth it.**
In a million-row DB, the `order_date` should be indexed. Sorting `DESC` allows the engine to traverse the index backward to find the most recent "pre-member" event quickly.

## 8. What is the total items and amount spent for each member before they became a member?
```sql
SELECT S.customer_id, COUNT(S.product_id) AS items, SUM(M.price) AS amtSpent
FROM Sales S
    INNER JOIN members MEM ON S.customer_id = MEM.customer_id
    INNER JOIN menu M ON S.product_id = M.product_id
WHERE S.order_date < MEM.join_date
GROUP BY S.customer_id
```
### [Approach]
**This calculates the "Lead-to-Member" cost and historical engagement levels.**
By filtering `order_date < join_date`, we reduce the working set before the final join with `menu`, saving CPU cycles.


## 9.  If each $1 spent equates to 10 points and sushi has a 2x points multiplier - how many points would each customer have?
```sql
SELECT
    SUM(CASE 
            WHEN M.product_name = 'sushi' THEN M.price * 20
            ELSE M.price * 10 
        END) AS points 
    
FROM Sales S
    INNER JOIN menu M ON S.product_id = M.product_id
GROUP BY S.customer_id
```
### [Approach]
**This manages financial liability and marketing program ROI.**
I use a `CASE` statement inside the `SUM()`. This is a vectorized approach where the engine calculates the points row-by-row during the aggregation pass, which is much faster than joining a Points subquery or reference table.

## 10. In the first week after a customer joins the program (including their join date) they earn 2x points on all items, not just sushi - how many points do customer A and B have at the end of January?

```sql
SELECT
    S.customer_id,
    SUM(
        CASE 
            WHEN S.order_date BETWEEN MEM.join_date AND DATEADD(day, 6) THEN M.price * 20
            WHEN M.product_name = 'sushi' THEN M.price * 20
            ELSE M.price * 10
        END) as points    
FROM Sales S 
    INNER JOIN members MEM ON S.customer_id = MEM.customer_id
    INNER JOIN menu M ON S.product_id = M.product_id
WHERE S.order_date <= DATEFROMPARTS(YEAR(GETDATE()), 1, 31 )
GROUP BY S.customer_id
```

### [Approach]
**This audits the effectiveness of "Sign-up Bonus" periods on short-term revenue spikes.**
Using `BETWEEN` with a calculated date `DATEADD()` ensures the query remains searchable, allowing the database to use indexes on `order_date`.