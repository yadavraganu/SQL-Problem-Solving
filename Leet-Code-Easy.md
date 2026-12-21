# [1050. Actors and Directors Who Cooperated At Least Three Times](https://leetcode.com/problems/actors-and-directors-who-cooperated-at-least-three-times/description/)
```
Table: ActorDirector
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| actor_id    | int     |
| director_id | int     |
| timestamp   | int     |
+-------------+---------+
timestamp is the primary key (column with unique values) for this table.
 
Write a solution to find all the pairs (actor_id, director_id) where the actor has cooperated with the director at least three times.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
ActorDirector table:
+-------------+-------------+-------------+
| actor_id    | director_id | timestamp   |
+-------------+-------------+-------------+
| 1           | 1           | 0           |
| 1           | 1           | 1           |
| 1           | 1           | 2           |
| 1           | 2           | 3           |
| 1           | 2           | 4           |
| 2           | 1           | 5           |
| 2           | 1           | 6           |
+-------------+-------------+-------------+
Output: 
+-------------+-------------+
| actor_id    | director_id |
+-------------+-------------+
| 1           | 1           |
+-------------+-------------+
Explanation: The only pair is (1, 1) where they cooperated exactly 3 times.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ACTORDIRECTOR;
GO
CREATE TABLE ACTORDIRECTOR (
    ACTOR_ID INT NOT NULL,
    DIRECTOR_ID INT NOT NULL,
    TIMESTAMP INT NOT NULL,
    PRIMARY KEY (ACTOR_ID, DIRECTOR_ID, TIMESTAMP)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTORDIRECTOR (ACTOR_ID, DIRECTOR_ID, TIMESTAMP) VALUES
(1, 1, 0),
(1, 1, 1),
(1, 1, 2),
(1, 2, 3),
(1, 2, 4),
(2, 1, 5),
(2, 1, 6);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTORDIRECTOR;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT ACTOR_ID, DIRECTOR_ID FROM ACTORDIRECTOR GROUP BY ACTOR_ID, DIRECTOR_ID HAVING COUNT(*) >=3
```

# [1068. Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/)
```
Table: Sales

+-------------+-------+
| Column Name | Type  |
+-------------+-------+
| sale_id     | int   |
| product_id  | int   |
| year        | int   |
| quantity    | int   |
| price       | int   |
+-------------+-------+
(sale_id, year) is the primary key (combination of columns with unique values) of this table.
product_id is a foreign key (reference column) to Product table.
Each row of this table shows a sale on the product product_id in a certain year.
Note that the price is per unit.
 
Table: Product

+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
+--------------+---------+
product_id is the primary key (column with unique values) of this table.
Each row of this table indicates the product name of each product.

Write a solution to report the product_name, year, and price for each sale_id in the Sales table.
Return the resulting table in any order.
The result format is in the following example.

Example 1:

Input: 
Sales table:
+---------+------------+------+----------+-------+
| sale_id | product_id | year | quantity | price |
+---------+------------+------+----------+-------+ 
| 1       | 100        | 2008 | 10       | 5000  |
| 2       | 100        | 2009 | 12       | 5000  |
| 7       | 200        | 2011 | 15       | 9000  |
+---------+------------+------+----------+-------+
Product table:
+------------+--------------+
| product_id | product_name |
+------------+--------------+
| 100        | Nokia        |
| 200        | Apple        |
| 300        | Samsung      |
+------------+--------------+
Output: 
+--------------+-------+-------+
| product_name | year  | price |
+--------------+-------+-------+
| Nokia        | 2008  | 5000  |
| Nokia        | 2009  | 5000  |
| Apple        | 2011  | 9000  |
+--------------+-------+-------+
Explanation: 
From sale_id = 1, we can conclude that Nokia was sold for 5000 in the year 2008.
From sale_id = 2, we can conclude that Nokia was sold for 5000 in the year 2009.
From sale_id = 7, we can conclude that Apple was sold for 9000 in the year 2011.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS SALES;
DROP TABLE IF EXISTS PRODUCT;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT PRIMARY KEY,
    PRODUCT_NAME VARCHAR(100) NOT NULL
);
CREATE TABLE SALES (
    SALE_ID INT PRIMARY KEY,
    PRODUCT_ID INT NOT NULL,
    YEAR INT NOT NULL,
    QUANTITY INT NOT NULL,
    PRICE DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (PRODUCT_ID) REFERENCES PRODUCT(PRODUCT_ID)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCT (PRODUCT_ID, PRODUCT_NAME) VALUES
(100, 'Nokia'),
(200, 'Apple'),
(300, 'Samsung');
INSERT INTO SALES (SALE_ID, PRODUCT_ID, YEAR, QUANTITY, PRICE) VALUES
(1, 100, 2008, 10, 5000),
(2, 100, 2009, 12, 5000),
(7, 200, 2011, 15, 9000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCT;
SELECT * FROM SALES;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    P.PRODUCT_NAME,
    S.YEAR,
    S.PRICE
FROM
    SALES AS S
INNER JOIN
    PRODUCT AS P
ON
    S.PRODUCT_ID = P.PRODUCT_ID;
```

# [1069. Product Sales Analysis II](https://leetcode.com/problems/product-sales-analysis-ii/)
```
Table: Sales
+-------------+-------+
| Column Name | Type  |
+-------------+-------+
| sale_id     | int   |
| product_id  | int   |
| year        | int   |
| quantity    | int   |
| price       | int   |
+-------------+-------+
sale_id is the primary key of this table.
product_id is a foreign key to Product table.
Note that the price is per unit.

Table: Product
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
+--------------+---------+
product_id is the primary key of this table.

Write an SQL query that reports the total quantity sold for every product id.
The query result format is in the following example:

Sales table:
+---------+------------+------+----------+-------+
| sale_id | product_id | year | quantity | price |
+---------+------------+------+----------+-------+
| 1       | 100        | 2008 | 10       | 5000  |
| 2       | 100        | 2009 | 12       | 5000  |
| 7       | 200        | 2011 | 15       | 9000  |
+---------+------------+------+----------+-------+
Product table:
+------------+--------------+
| product_id | product_name |
+------------+--------------+
| 100        | Nokia        |
| 200        | Apple        |
| 300        | Samsung      |
+------------+--------------+
Result table:
+--------------+----------------+
| product_id   | total_quantity |
+--------------+----------------+
| 100          | 22             |
| 200          | 15             |
+--------------+----------------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS SALES;
DROP TABLE IF EXISTS PRODUCT;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT PRIMARY KEY,
    PRODUCT_NAME VARCHAR(100) NOT NULL
);
CREATE TABLE SALES (
    SALE_ID INT PRIMARY KEY,
    PRODUCT_ID INT NOT NULL,
    YEAR INT NOT NULL,
    QUANTITY INT NOT NULL,
    PRICE DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (PRODUCT_ID) REFERENCES PRODUCT(PRODUCT_ID)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCT (PRODUCT_ID, PRODUCT_NAME) VALUES
(100, 'Nokia'),
(200, 'Apple'),
(300, 'Samsung');
INSERT INTO SALES (SALE_ID, PRODUCT_ID, YEAR, QUANTITY, PRICE) VALUES
(1, 100, 2008, 10, 5000),
(2, 100, 2009, 12, 5000),
(7, 200, 2011, 15, 9000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCT;
SELECT * FROM SALES;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    PRODUCT_ID,
    SUM(QUANTITY) AS TOTAL_QUANTITY
FROM
    SALES
GROUP BY
    PRODUCT_ID;
```

# [1075. Project Employees I](https://leetcode.com/problems/project-employees-i/)
```
Table: Project
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| project_id  | int     |
| employee_id | int     |
+-------------+---------+
(project_id, employee_id) is the primary key of this table.
employee_id is a foreign key to Employee table.
Each row of this table indicates that the employee with employee_id is working on the project with project_id.
 
Table: Employee
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| employee_id      | int     |
| name             | varchar |
| experience_years | int     |
+------------------+---------+
employee_id is the primary key of this table. It's guaranteed that experience_years is not NULL.
Each row of this table contains information about one employee.
 
Write an SQL query that reports the average experience years of all the employees for each project, rounded to 2 digits.
Return the result table in any order.
The query result format is in the following example.

Example 1:

Input: 
Project table:
+-------------+-------------+
| project_id  | employee_id |
+-------------+-------------+
| 1           | 1           |
| 1           | 2           |
| 1           | 3           |
| 2           | 1           |
| 2           | 4           |
+-------------+-------------+
Employee table:
+-------------+--------+------------------+
| employee_id | name   | experience_years |
+-------------+--------+------------------+
| 1           | Khaled | 3                |
| 2           | Ali    | 2                |
| 3           | John   | 1                |
| 4           | Doe    | 2                |
+-------------+--------+------------------+
Output: 
+-------------+---------------+
| project_id  | average_years |
+-------------+---------------+
| 1           | 2.00          |
| 2           | 2.50          |
+-------------+---------------+
Explanation: The average experience years for the first project is (3 + 2 + 1) / 3 = 2.00 and for the second project is (3 + 2) / 2 = 2.50
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEE;
DROP TABLE IF EXISTS PROJECT;
GO
CREATE TABLE EMPLOYEE (
    EMPLOYEE_ID INT PRIMARY KEY,
    NAME VARCHAR(100) NOT NULL,
    EXPERIENCE_YEARS INT NOT NULL
);
CREATE TABLE PROJECT (
    PROJECT_ID INT NOT NULL,
    EMPLOYEE_ID INT NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE (EMPLOYEE_ID, NAME, EXPERIENCE_YEARS) VALUES
(1, 'Khaled', 3),
(2, 'Ali', 2),
(3, 'John', 1),
(4, 'Doe', 2);
INSERT INTO PROJECT (PROJECT_ID, EMPLOYEE_ID) VALUES
(1, 1),
(1, 2),
(1, 3),
(2, 1),
(2, 4);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE;
SELECT * FROM PROJECT;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    P.PROJECT_ID,
    ROUND(AVG(E.EXPERIENCE_YEARS*1.0),2) AS AVERAGE_YEARS
FROM
    PROJECT AS P
INNER JOIN
    EMPLOYEE AS E
ON
    P.EMPLOYEE_ID = E.EMPLOYEE_ID
GROUP BY
    P.PROJECT_ID;
```

# [1076. Project Employees II](https://leetcode.com/problems/project-employees-ii/)
```
Table: Project
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| project_id  | int     |
| employee_id | int     |
+-------------+---------+
(project_id, employee_id) is the primary key of this table.
employee_id is a foreign key to Employee table.

Table: Employee
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| employee_id      | int     |
| name             | varchar |
| experience_years | int     |
+------------------+---------+
employee_id is the primary key of this table.
 
Write an SQL query that reports all the projects that have the most employees.

The query result format is in the following example:
Project table:
+-------------+-------------+
| project_id  | employee_id |
+-------------+-------------+
| 1           | 1           |
| 1           | 2           |
| 1           | 3           |
| 2           | 1           |
| 2           | 4           |
+-------------+-------------+
Employee table:
+-------------+--------+------------------+
| employee_id | name   | experience_years |
+-------------+--------+------------------+
| 1           | Khaled | 3                |
| 2           | Ali    | 2                |
| 3           | John   | 1                |
| 4           | Doe    | 2                |
+-------------+--------+------------------+
Result table:
+-------------+
| project_id  |
+-------------+
| 1           |
+-------------+
The first project has 3 employees while the second one has 2.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEE;
DROP TABLE IF EXISTS PROJECT;
GO
CREATE TABLE EMPLOYEE (
    EMPLOYEE_ID INT PRIMARY KEY,
    NAME VARCHAR(100) NOT NULL,
    EXPERIENCE_YEARS INT NOT NULL
);
CREATE TABLE PROJECT (
    PROJECT_ID INT NOT NULL,
    EMPLOYEE_ID INT NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE (EMPLOYEE_ID, NAME, EXPERIENCE_YEARS) VALUES
(1, 'Khaled', 3),
(2, 'Ali', 2),
(3, 'John', 1),
(4, 'Doe', 2);
INSERT INTO PROJECT (PROJECT_ID, EMPLOYEE_ID) VALUES
(1, 1),
(1, 2),
(1, 3),
(2, 1),
(2, 4);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE;
SELECT * FROM PROJECT;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    PROJECT_ID
FROM
    PROJECT
GROUP BY
    PROJECT_ID
HAVING
    COUNT(EMPLOYEE_ID) = (SELECT MAX(EMPLOYEE_COUNT) FROM (SELECT PROJECT_ID,COUNT(EMPLOYEE_ID) AS EMPLOYEE_COUNT FROM PROJECT GROUP BY PROJECT_ID) AS COUNTS);
```

# [1082. Sales Analysis I](https://leetcode.com/problems/sales-analysis-i/)
```
Table: Product
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
| unit_price   | int     |
+--------------+---------+
product_id is the primary key (column with unique values) of this table.
Each row of this table indicates the name and the price of each product.

Table: Sales
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| seller_id   | int     |
| product_id  | int     |
| buyer_id    | int     |
| sale_date   | date    |
| quantity    | int     |
| price       | int     |
+-------------+---------+
This table can have repeated rows.
product_id is a foreign key (reference column) to the Product table.
Each row of this table contains some information about one sale.

Write a solution that reports the best seller by total sales price, If there is a tie, report them all.
Return the result table in any order.

The result format is in the following example.
Example 1:

Input: 
Product table:
+------------+--------------+------------+
| product_id | product_name | unit_price |
+------------+--------------+------------+
| 1          | S8           | 1000       |
| 2          | G4           | 800        |
| 3          | iPhone       | 1400       |
+------------+--------------+------------+
Sales table:
+-----------+------------+----------+------------+----------+-------+
| seller_id | product_id | buyer_id | sale_date  | quantity | price |
+-----------+------------+----------+------------+----------+-------+
| 1         | 1          | 1        | 2019-01-21 | 2        | 2000  |
| 1         | 2          | 2        | 2019-02-17 | 1        | 800   |
| 2         | 2          | 3        | 2019-06-02 | 1        | 800   |
| 3         | 3          | 4        | 2019-05-13 | 2        | 2800  |
+-----------+------------+----------+------------+----------+-------+
Output: 
+-------------+
| seller_id   |
+-------------+
| 1           |
| 3           |
+-------------+
Explanation: Both sellers with id 1 and 3 sold products with the most total price of 2800.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCT;
DROP TABLE IF EXISTS SALES;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT PRIMARY KEY,
    PRODUCT_NAME VARCHAR(100) NOT NULL,
    UNIT_PRICE DECIMAL(10,2) NOT NULL
);
CREATE TABLE SALES (
    SALE_ID INT PRIMARY KEY,
    SELLER_ID INT NOT NULL,
    PRODUCT_ID INT NOT NULL,
    BUYER_ID INT NOT NULL,
    SALE_DATE DATE NOT NULL,
    QUANTITY INT NOT NULL,
    PRICE DECIMAL(10,2) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALES (SALE_ID, SELLER_ID, PRODUCT_ID, BUYER_ID, SALE_DATE, QUANTITY, PRICE) VALUES
(1, 1, 1, 1, '2019-01-21', 2, 2000),
(2, 1, 2, 2, '2019-02-17', 1, 800),
(3, 2, 2, 3, '2019-06-02', 1, 800),
(4, 3, 3, 4, '2019-05-13', 2, 2800);
INSERT INTO PRODUCT (PRODUCT_ID, PRODUCT_NAME, UNIT_PRICE) VALUES
(1, 'S8', 1000),
(2, 'G4', 800),
(3, 'iPhone', 1400);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALES;
SELECT * FROM PRODUCT;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT SELLER_ID
FROM SALES
GROUP BY SELLER_ID
HAVING
    SUM(PRICE) >= ALL (
        SELECT SUM(PRICE)
        FROM SALES
        GROUP BY SELLER_ID
    );
------------------------
WITH
  SELLERTOPRICE AS (
    SELECT SELLER_ID, SUM(PRICE) AS PRICE
    FROM SALES
    GROUP BY SELLER_ID
  )
SELECT SELLER_ID
FROM SELLERTOPRICE
WHERE PRICE = (
    SELECT MAX(PRICE)
    FROM SELLERTOPRICE
  );
```

# [1083. Sales Analysis II](https://leetcode.com/problems/sales-analysis-ii/)
```
Table: Product
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
| unit_price   | int     |
+--------------+---------+
product_id is the primary key of this table.
Table: Sales
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| seller_id   | int     |
| product_id  | int     |
| buyer_id    | int     |
| sale_date   | date    |
| quantity    | int     |
| price       | int     |
+------ ------+---------+
This table has no primary key, it can have repeated rows.
product_id is a foreign key to Product table.

Write an SQL query that reports the buyers who have bought S8 but not iPhone. Note that S8 and iPhone are products present in the Product table.

The query result format is in the following example:
Product table:
+------------+--------------+------------+
| product_id | product_name | unit_price |
+------------+--------------+------------+
| 1          | S8           | 1000       |
| 2          | G4           | 800        |
| 3          | iPhone       | 1400       |
+------------+--------------+------------+
Sales table:
+-----------+------------+----------+------------+----------+-------+
| seller_id | product_id | buyer_id | sale_date  | quantity | price |
+-----------+------------+----------+------------+----------+-------+
| 1         | 1          | 1        | 2019-01-21 | 2        | 2000  |
| 1         | 2          | 2        | 2019-02-17 | 1        | 800   |
| 2         | 1          | 3        | 2019-06-02 | 1        | 800   |
| 3         | 3          | 3        | 2019-05-13 | 2        | 2800  |
+-----------+------------+----------+------------+----------+-------+
Result table:
+-------------+
| buyer_id    |
+-------------+
| 1           |
+-------------+
The buyer with id 1 bought an S8 but didn't buy an iPhone. The buyer with id 3 bought both.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCT;
DROP TABLE IF EXISTS SALES;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT PRIMARY KEY,
    PRODUCT_NAME VARCHAR(100) NOT NULL,
    UNIT_PRICE DECIMAL(10,2) NOT NULL
);
CREATE TABLE SALES (
    SALE_ID INT PRIMARY KEY,
    SELLER_ID INT NOT NULL,
    PRODUCT_ID INT NOT NULL,
    BUYER_ID INT NOT NULL,
    SALE_DATE DATE NOT NULL,
    QUANTITY INT NOT NULL,
    PRICE DECIMAL(10,2) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALES (SALE_ID, SELLER_ID, PRODUCT_ID, BUYER_ID, SALE_DATE, QUANTITY, PRICE) VALUES
(1, 1, 1, 1, '2019-01-21', 2, 2000),
(2, 1, 2, 2, '2019-02-17', 1, 800),
(3, 2, 2, 3, '2019-06-02', 1, 800),
(4, 3, 3, 4, '2019-05-13', 2, 2800);
INSERT INTO PRODUCT (PRODUCT_ID, PRODUCT_NAME, UNIT_PRICE) VALUES
(1, 'S8', 1000),
(2, 'G4', 800),
(3, 'iPhone', 1400);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALES;
SELECT * FROM PRODUCT;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT S.BUYER_ID
FROM SALES AS S
INNER JOIN PRODUCT AS P
    ON S.PRODUCT_ID = P.PRODUCT_ID
GROUP BY S.BUYER_ID
HAVING 
    SUM(CASE WHEN P.PRODUCT_NAME = 'S8' THEN 1 ELSE 0 END) > 0
    AND SUM(CASE WHEN P.PRODUCT_NAME = 'iPhone' THEN 1 ELSE 0 END) = 0;
```

# [1084. Sales Analysis III](https://leetcode.com/problems/sales-analysis-iii/)
```
Table: Product
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
| unit_price   | int     |
+--------------+---------+
product_id is the primary key of this table.

Table: Sales
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| seller_id   | int     |
| product_id  | int     |
| buyer_id    | int     |
| sale_date   | date    |
| quantity    | int     |
| price       | int     |
+------ ------+---------+
This table has no primary key, it can have repeated rows.
product_id is a foreign key to Product table.
Write an SQL query that reports the products that were only sold in spring 2019. That is, between 2019-01-01 and 2019-03-31 inclusive.
The query result format is in the following example:

Product table:
+------------+--------------+------------+
| product_id | product_name | unit_price |
+------------+--------------+------------+
| 1          | S8           | 1000       |
| 2          | G4           | 800        |
| 3          | iPhone       | 1400       |
+------------+--------------+------------+
Sales table:
+-----------+------------+----------+------------+----------+-------+
| seller_id | product_id | buyer_id | sale_date  | quantity | price |
+-----------+------------+----------+------------+----------+-------+
| 1         | 1          | 1        | 2019-01-21 | 2        | 2000  |
| 1         | 2          | 2        | 2019-02-17 | 1        | 800   |
| 2         | 2          | 3        | 2019-06-02 | 1        | 800   |
| 3         | 3          | 4        | 2019-05-13 | 2        | 2800  |
+-----------+------------+----------+------------+----------+-------+
Result table:
+-------------+--------------+
| product_id  | product_name |
+-------------+--------------+
| 1           | S8           |
+-------------+--------------+
The product with id 1 was only sold in spring 2019 while the other two were sold after.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCT;
DROP TABLE IF EXISTS SALES;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT PRIMARY KEY,
    PRODUCT_NAME VARCHAR(100) NOT NULL,
    UNIT_PRICE DECIMAL(10,2) NOT NULL
);
CREATE TABLE SALES (
    SALE_ID INT PRIMARY KEY,
    SELLER_ID INT NOT NULL,
    PRODUCT_ID INT NOT NULL,
    BUYER_ID INT NOT NULL,
    SALE_DATE DATE NOT NULL,
    QUANTITY INT NOT NULL,
    PRICE DECIMAL(10,2) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALES (SALE_ID, SELLER_ID, PRODUCT_ID, BUYER_ID, SALE_DATE, QUANTITY, PRICE) VALUES
(1, 1, 1, 1, '2019-01-21', 2, 2000),
(2, 1, 2, 2, '2019-02-17', 1, 800),
(3, 2, 2, 3, '2019-06-02', 1, 800),
(4, 3, 3, 4, '2019-05-13', 2, 2800);
INSERT INTO PRODUCT (PRODUCT_ID, PRODUCT_NAME, UNIT_PRICE) VALUES
(1, 'S8', 1000),
(2, 'G4', 800),
(3, 'iPhone', 1400);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALES;
SELECT * FROM PRODUCT;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    P.PRODUCT_ID,
    P.PRODUCT_NAME
FROM
    PRODUCT P
JOIN
    SALES S ON P.PRODUCT_ID = S.PRODUCT_ID
GROUP BY
    P.PRODUCT_ID, P.PRODUCT_NAME
HAVING
    MIN(S.SALE_DATE) >= '2019-01-01' AND MAX(S.SALE_DATE) <= '2019-03-31';
```

# [1113. Reported Posts](https://leetcode.com/problems/reported-posts/)
```
Table: Actions
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| post_id       | int     |
| action_date   | date    |
| action        | enum    |
| extra         | varchar |
+---------------+---------+
There is no primary key for this table, it may have duplicate rows.
The action column is an ENUM type of ('view', 'like', 'reaction', 'comment', 'report', 'share').
The extra column has optional information about the action such as a reason for report or a type of reaction. 

Write an SQL query that reports the number of posts reported yesterday for each report reason. Assume today is 2019-07-05.
The query result format is in the following example:

Actions table:
+---------+---------+-------------+--------+--------+
| user_id | post_id | action_date | action | extra  |
+---------+---------+-------------+--------+--------+
| 1       | 1       | 2019-07-01  | view   | null   |
| 1       | 1       | 2019-07-01  | like   | null   |
| 1       | 1       | 2019-07-01  | share  | null   |
| 2       | 4       | 2019-07-04  | view   | null   |
| 2       | 4       | 2019-07-04  | report | spam   |
| 3       | 4       | 2019-07-04  | view   | null   |
| 3       | 4       | 2019-07-04  | report | spam   |
| 4       | 3       | 2019-07-02  | view   | null   |
| 4       | 3       | 2019-07-02  | report | spam   |
| 5       | 2       | 2019-07-04  | view   | null   |
| 5       | 2       | 2019-07-04  | report | racism |
| 5       | 5       | 2019-07-04  | view   | null   |
| 5       | 5       | 2019-07-04  | report | racism |
+---------+---------+-------------+--------+--------+
Result table:
+---------------+--------------+
| report_reason | report_count |
+---------------+--------------+
| spam          | 1            |
| racism        | 2            |
+---------------+--------------+
Note that we only care about report reasons with non zero number of reports.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ACTIONS;
GO
CREATE TABLE ACTIONS (
    USER_ID INT NOT NULL,
    POST_ID INT NOT NULL,
    ACTION_DATE DATE NOT NULL,
    ACTION VARCHAR(20) NOT NULL,
    EXTRA VARCHAR(50) NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIONS (USER_ID, POST_ID, ACTION_DATE, ACTION, EXTRA) VALUES
(1, 1, '2019-07-01', 'view', NULL),
(1, 1, '2019-07-01', 'like', NULL),
(1, 1, '2019-07-01', 'share', NULL),
(2, 4, '2019-07-04', 'view', NULL),
(2, 4, '2019-07-04', 'report', 'spam'),
(3, 4, '2019-07-04', 'view', NULL),
(3, 4, '2019-07-04', 'report', 'spam'),
(4, 3, '2019-07-02', 'view', NULL),
(4, 3, '2019-07-02', 'report', 'spam'),
(5, 2, '2019-07-04', 'view', NULL),
(5, 2, '2019-07-04', 'report', 'racism'),
(5, 5, '2019-07-04', 'view', NULL),
(5, 5, '2019-07-04', 'report', 'racism');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIONS;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
  EXTRA AS REPORT_REASON,
  COUNT(DISTINCT POST_ID) AS REPORT_COUNT
FROM ACTIONS
WHERE
  ACTION = 'report'
  AND DATEDIFF(DAY,ACTION_DATE,'2019-07-05') = 1
GROUP BY EXTRA ORDER BY 2;
```

# [1141. User Activity for the Past 30 Days I](https://leetcode.com/problems/user-activity-for-the-past-30-days-i/)
```
Table: Activity
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| session_id    | int     |
| activity_date | date    |
| activity_type | enum    |
+---------------+---------+
This table may have duplicate rows.
The activity_type column is an ENUM (category) of type ('open_session', 'end_session', 'scroll_down', 'send_message').
The table shows the user activities for a social media website. 
Note that each session belongs to exactly one user.

Write a solution to find the daily active user count for a period of 30 days ending 2019-07-27 inclusively. A user was active on someday if they made at least one activity on that day.
Return the result table in any order.
The result format is in the following example.
Note: Any activity from ('open_session', 'end_session', 'scroll_down', 'send_message') will be considered valid activity for a user to be considered active on a day.
Example 1:

Input: 
Activity table:
+---------+------------+---------------+---------------+
| user_id | session_id | activity_date | activity_type |
+---------+------------+---------------+---------------+
| 1       | 1          | 2019-07-20    | open_session  |
| 1       | 1          | 2019-07-20    | scroll_down   |
| 1       | 1          | 2019-07-20    | end_session   |
| 2       | 4          | 2019-07-20    | open_session  |
| 2       | 4          | 2019-07-21    | send_message  |
| 2       | 4          | 2019-07-21    | end_session   |
| 3       | 2          | 2019-07-21    | open_session  |
| 3       | 2          | 2019-07-21    | send_message  |
| 3       | 2          | 2019-07-21    | end_session   |
| 4       | 3          | 2019-06-25    | open_session  |
| 4       | 3          | 2019-06-25    | end_session   |
+---------+------------+---------------+---------------+
Output: 
+------------+--------------+ 
| day        | active_users |
+------------+--------------+ 
| 2019-07-20 | 2            |
| 2019-07-21 | 2            |
+------------+--------------+ 
Explanation: Note that we do not care about days with zero active users.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITY;
GO
CREATE TABLE ACTIVITY (
    USER_ID INT NOT NULL,
    SESSION_ID INT NOT NULL,
    ACTIVITY_DATE DATE NOT NULL,
    ACTIVITY_TYPE VARCHAR(50) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITY (USER_ID, SESSION_ID, ACTIVITY_DATE, ACTIVITY_TYPE) VALUES
(1, 1, '2019-07-20', 'open_session'),
(1, 1, '2019-07-20', 'scroll_down'),
(1, 1, '2019-07-20', 'end_session'),
(2, 4, '2019-07-20', 'open_session'),
(2, 4, '2019-07-21', 'send_message'),
(2, 4, '2019-07-21', 'end_session'),
(3, 2, '2019-07-21', 'open_session'),
(3, 2, '2019-07-21', 'send_message'),
(3, 2, '2019-07-21', 'end_session'),
(4, 3, '2019-06-25', 'open_session'),
(4, 3, '2019-06-25', 'end_session');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITY;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    ACTIVITY_DATE AS DAY,
    COUNT(DISTINCT USER_ID) AS ACTIVE_USERS
FROM
    ACTIVITY
WHERE
    ACTIVITY_DATE BETWEEN DATEADD(DAY, -29, '2019-07-27') AND '2019-07-27'
GROUP BY
    ACTIVITY_DATE
ORDER BY
    ACTIVITY_DATE;
```

# [1142. User Activity for the Past 30 Days II](https://leetcode.com/problems/user-activity-for-the-past-30-days-ii/)
```
Table: Activity
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| session_id    | int     |
| activity_date | date    |
| activity_type | enum    |
+---------------+---------+
There is no primary key for this table, it may have duplicate rows.
The activity_type column is an ENUM of type ('open_session', 'end_session', 'scroll_down', 'send_message').
The table shows the user activities for a social media website.
Note that each session belongs to exactly one user.
 
Write an SQL query to find the average number of sessions per user for a period of 30 days ending 2019-07-27 inclusively, rounded to 2 decimal places.
The sessions we want to count for a user are those with at least one activity in that time period.
The query result format is in the following example:

Activity table:
+---------+------------+---------------+---------------+
| user_id | session_id | activity_date | activity_type |
+---------+------------+---------------+---------------+
| 1       | 1          | 2019-07-20    | open_session  |
| 1       | 1          | 2019-07-20    | scroll_down   |
| 1       | 1          | 2019-07-20    | end_session   |
| 2       | 4          | 2019-07-20    | open_session  |
| 2       | 4          | 2019-07-21    | send_message  |
| 2       | 4          | 2019-07-21    | end_session   |
| 3       | 2          | 2019-07-21    | open_session  |
| 3       | 2          | 2019-07-21    | send_message  |
| 3       | 2          | 2019-07-21    | end_session   |
| 3       | 5          | 2019-07-21    | open_session  |
| 3       | 5          | 2019-07-21    | scroll_down   |
| 3       | 5          | 2019-07-21    | end_session   |
| 4       | 3          | 2019-06-25    | open_session  |
| 4       | 3          | 2019-06-25    | end_session   |
+---------+------------+---------------+---------------+
Result table:
+---------------------------+
| average_sessions_per_user |
+---------------------------+
| 1.33                      |
+---------------------------+
User 1 and 2 each had 1 session in the past 30 days while user 3 had 2 sessions so the average is (1 + 1 + 2) / 3 = 1.33.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITY;
GO
CREATE TABLE ACTIVITY (
    USER_ID INT NOT NULL,
    SESSION_ID INT NOT NULL,
    ACTIVITY_DATE DATE NOT NULL,
    ACTIVITY_TYPE VARCHAR(50) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITY (USER_ID, SESSION_ID, ACTIVITY_DATE, ACTIVITY_TYPE) VALUES
(1, 1, '2019-07-20', 'open_session'),
(1, 1, '2019-07-20', 'scroll_down'),
(1, 1, '2019-07-20', 'end_session'),
(2, 4, '2019-07-20', 'open_session'),
(2, 4, '2019-07-21', 'send_message'),
(2, 4, '2019-07-21', 'end_session'),
(3, 2, '2019-07-21', 'open_session'),
(3, 2, '2019-07-21', 'send_message'),
(3, 2, '2019-07-21', 'end_session'),
(3, 5, '2019-07-21', 'open_session'),
(3, 5, '2019-07-21', 'scroll_down'),
(3, 5, '2019-07-21', 'end_session'),
(4, 3, '2019-06-25', 'open_session'),
(4, 3, '2019-06-25', 'end_session');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITY;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
ROUND(COUNT(DISTINCT SESSION_ID)*1.0/COUNT(DISTINCT USER_ID),2) AS AVERAGE_SESSIONS_PER_USER
FROM
    ACTIVITY
WHERE
    ACTIVITY_DATE BETWEEN DATEADD(DAY, -29, '2019-07-27') AND '2019-07-27'
```

# [1148. Article Views I](https://leetcode.com/problems/article-views-i/)
```
Table: Views
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| article_id    | int     |
| author_id     | int     |
| viewer_id     | int     |
| view_date     | date    |
+---------------+---------+
There is no primary key (column with unique values) for this table, the table may have duplicate rows.
Each row of this table indicates that some viewer viewed an article (written by some author) on some date. 
Note that equal author_id and viewer_id indicate the same person.

Write a solution to find all the authors that viewed at least one of their own articles.
Return the result table sorted by id in ascending order.
The result format is in the following example.

Example 1:

Input: 
Views table:
+------------+-----------+-----------+------------+
| article_id | author_id | viewer_id | view_date  |
+------------+-----------+-----------+------------+
| 1          | 3         | 5         | 2019-08-01 |
| 1          | 3         | 6         | 2019-08-02 |
| 2          | 7         | 7         | 2019-08-01 |
| 2          | 7         | 6         | 2019-08-02 |
| 4          | 7         | 1         | 2019-07-22 |
| 3          | 4         | 4         | 2019-07-21 |
| 3          | 4         | 4         | 2019-07-21 |
+------------+-----------+-----------+------------+
Output: 
+------+
| id   |
+------+
| 4    |
| 7    |
+------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS VIEWS;
GO
CREATE TABLE VIEWS (
    ARTICLE_ID INT NOT NULL,
    AUTHOR_ID INT NOT NULL,
    VIEWER_ID INT NOT NULL,
    VIEW_DATE DATE NOT NULL
);

GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO VIEWS (ARTICLE_ID, AUTHOR_ID, VIEWER_ID, VIEW_DATE) VALUES
(1, 3, 5, '2019-08-01'),
(1, 3, 6, '2019-08-02'),
(2, 7, 7, '2019-08-01'),
(2, 7, 6, '2019-08-02'),
(4, 7, 1, '2019-07-22'),
(3, 4, 4, '2019-07-21'),
(3, 4, 4, '2019-07-21');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM VIEWS;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT DISTINCT AUTHOR_ID AS ID
FROM VIEWS
WHERE AUTHOR_ID = VIEWER_ID
ORDER BY ID ASC;
```

# [1173. Immediate Food Delivery I](https://leetcode.com/problems/immediate-food-delivery-i/)
```
Table: Delivery
+-----------------------------+---------+
| Column Name                 | Type    |
+-----------------------------+---------+
| delivery_id                 | int     |
| customer_id                 | int     |
| order_date                  | date    |
| customer_pref_delivery_date | date    |
+-----------------------------+---------+
delivery_id is the primary key of this table.
The table holds information about food delivery to customers that make orders at some date and specify a preferred delivery date (on the same order date or after it).
If the preferred delivery date of the customer is the same as the order date then the order is called immediate otherwise it's called scheduled.

Write an SQL query to find the percentage of immediate orders in the table, rounded to 2 decimal places.
The query result format is in the following example:

Delivery table:
+-------------+-------------+------------+-----------------------------+
| delivery_id | customer_id | order_date | customer_pref_delivery_date |
+-------------+-------------+------------+-----------------------------+
| 1           | 1           | 2019-08-01 | 2019-08-02                  |
| 2           | 5           | 2019-08-02 | 2019-08-02                  |
| 3           | 1           | 2019-08-11 | 2019-08-11                  |
| 4           | 3           | 2019-08-24 | 2019-08-26                  |
| 5           | 4           | 2019-08-21 | 2019-08-22                  |
| 6           | 2           | 2019-08-11 | 2019-08-13                  |
+-------------+-------------+------------+-----------------------------+
Result table:
+----------------------+
| immediate_percentage |
+----------------------+
| 33.33                |
+----------------------+
The orders with delivery id 2 and 3 are immediate while the others are scheduled.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS DELIVERY;
GO
CREATE TABLE DELIVERY (
    DELIVERY_ID INT PRIMARY KEY,
    CUSTOMER_ID INT NOT NULL,
    ORDER_DATE DATE NOT NULL,
    CUSTOMER_PREF_DELIVERY_DATE DATE NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO DELIVERY (DELIVERY_ID, CUSTOMER_ID, ORDER_DATE, CUSTOMER_PREF_DELIVERY_DATE) VALUES
(1, 1, '2019-08-01', '2019-08-02'),
(2, 5, '2019-08-02', '2019-08-02'),
(3, 1, '2019-08-11', '2019-08-11'),
(4, 3, '2019-08-24', '2019-08-26'),
(5, 4, '2019-08-21', '2019-08-22'),
(6, 2, '2019-08-11', '2019-08-13');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM DELIVERY;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT 
  ROUND(
    SUM(CASE WHEN ORDER_DATE = CUSTOMER_PREF_DELIVERY_DATE THEN 1 ELSE 0 END) * 100.0 / COUNT(*),2
    ) AS IMMEDIATE_PERCENTAGE 
FROM 
  DELIVERY;
```

# [1179. Reformat Department Table](https://leetcode.com/problems/reformat-department-table/)
```
Table: Department
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| revenue     | int     |
| month       | varchar |
+-------------+---------+
In SQL,(id, month) is the primary key of this table.
The table has information about the revenue of each department per month.
The month has values in ["Jan","Feb","Mar","Apr","May","Jun","Jul","Aug","Sep","Oct","Nov","Dec"].
 
Reformat the table such that there is a department id column and a revenue column for each month.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Department table:
+------+---------+-------+
| id   | revenue | month |
+------+---------+-------+
| 1    | 8000    | Jan   |
| 2    | 9000    | Jan   |
| 3    | 10000   | Feb   |
| 1    | 7000    | Feb   |
| 1    | 6000    | Mar   |
+------+---------+-------+
Output: 
+------+-------------+-------------+-------------+-----+-------------+
| id   | Jan_Revenue | Feb_Revenue | Mar_Revenue | ... | Dec_Revenue |
+------+-------------+-------------+-------------+-----+-------------+
| 1    | 8000        | 7000        | 6000        | ... | null        |
| 2    | 9000        | null        | null        | ... | null        |
| 3    | null        | 10000       | null        | ... | null        |
+------+-------------+-------------+-------------+-----+-------------+
Explanation: The revenue from Apr to Dec is null.
Note that the result table has 13 columns (1 for the department id + 12 for the months).
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS REVENUE;
GO
CREATE TABLE REVENUE (
    ID INT NOT NULL,
    REVENUE INT NOT NULL,
    MONTH VARCHAR(10) NOT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO REVENUE (ID, REVENUE, MONTH) VALUES
(1, 8000, 'Jan'),
(2, 9000, 'Jan'),
(3, 10000, 'Feb'),
(1, 7000, 'Feb'),
(1, 6000, 'Mar');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM REVENUE;
/*******************************************************************************
4. SOLUTION:
*******************************************************************************/
SELECT
    ID,
    SUM(CASE WHEN MONTH = 'Jan' THEN REVENUE ELSE NULL END) AS JAN_REVENUE,
    SUM(CASE WHEN MONTH = 'Feb' THEN REVENUE ELSE NULL END) AS FEB_REVENUE,
    SUM(CASE WHEN MONTH = 'Mar' THEN REVENUE ELSE NULL END) AS MAR_REVENUE,
    SUM(CASE WHEN MONTH = 'Apr' THEN REVENUE ELSE NULL END) AS APR_REVENUE,
    SUM(CASE WHEN MONTH = 'May' THEN REVENUE ELSE NULL END) AS MAY_REVENUE,
    SUM(CASE WHEN MONTH = 'Jun' THEN REVENUE ELSE NULL END) AS JUN_REVENUE,
    SUM(CASE WHEN MONTH = 'Jul' THEN REVENUE ELSE NULL END) AS JUL_REVENUE,
    SUM(CASE WHEN MONTH = 'Aug' THEN REVENUE ELSE NULL END) AS AUG_REVENUE,
    SUM(CASE WHEN MONTH = 'Sep' THEN REVENUE ELSE NULL END) AS SEP_REVENUE,
    SUM(CASE WHEN MONTH = 'Oct' THEN REVENUE ELSE NULL END) AS OCT_REVENUE,
    SUM(CASE WHEN MONTH = 'Nov' THEN REVENUE ELSE NULL END) AS NOV_REVENUE,
    SUM(CASE WHEN MONTH = 'Dec' THEN REVENUE ELSE NULL END) AS DEC_REVENUE
FROM REVENUE
GROUP BY ID;
--------------------------------
SELECT
    ID,
    [Jan] AS JAN_REVENUE,
    [Feb] AS FEB_REVENUE,
    [Mar] AS MAR_REVENUE,
    [Apr] AS APR_REVENUE,
    [May] AS MAY_REVENUE,
    [Jun] AS JUN_REVENUE,
    [Jul] AS JUL_REVENUE,
    [Aug] AS AUG_REVENUE,
    [Sep] AS SEP_REVENUE,
    [Oct] AS OCT_REVENUE,
    [Nov] AS NOV_REVENUE,
    [Dec] AS DEC_REVENUE
FROM (
    SELECT ID, REVENUE, MONTH FROM REVENUE
) S
PIVOT (
    SUM(REVENUE)
    FOR MONTH IN (
        [Jan],[Feb],[Mar],[Apr],[May],[Jun],
        [Jul],[Aug],[Sep],[Oct],[Nov],[Dec] )
) P;
```

# [1211. Queries Quality and Percentage](https://leetcode.com/problems/queries-quality-and-percentage/)
```
Table: Queries
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| query_name  | varchar |
| result      | varchar |
| position    | int     |
| rating      | int     |
+-------------+---------+
This table may have duplicate rows.
This table contains information collected from some queries on a database.
The position column has a value from 1 to 500.
The rating column has a value from 1 to 5. Query with rating less than 3 is a poor query.
 
We define query quality as:
- The average of the ratio between query rating and its position.
We also define poor query percentage as:
- The percentage of all queries with rating less than 3.

Write a solution to find each query_name, the quality and poor_query_percentage.
Both quality and poor_query_percentage should be rounded to 2 decimal places.
Return the result table in any order.

The result format is in the following example.
Example 1:

Input: 
Queries table:
+------------+-------------------+----------+--------+
| query_name | result            | position | rating |
+------------+-------------------+----------+--------+
| Dog        | Golden Retriever  | 1        | 5      |
| Dog        | German Shepherd   | 2        | 5      |
| Dog        | Mule              | 200      | 1      |
| Cat        | Shirazi           | 5        | 2      |
| Cat        | Siamese           | 3        | 3      |
| Cat        | Sphynx            | 7        | 4      |
+------------+-------------------+----------+--------+
Output: 
+------------+---------+-----------------------+
| query_name | quality | poor_query_percentage |
+------------+---------+-----------------------+
| Dog        | 2.50    | 33.33                 |
| Cat        | 0.66    | 33.33                 |
+------------+---------+-----------------------+
Explanation: 
Dog queries quality is ((5 / 1) + (5 / 2) + (1 / 200)) / 3 = 2.50
Dog queries poor_ query_percentage is (1 / 3) * 100 = 33.33

Cat queries quality equals ((2 / 5) + (3 / 3) + (4 / 7)) / 3 = 0.66
Cat queries poor_ query_percentage is (1 / 3) * 100 = 33.33
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS QUERIES;
GO
CREATE TABLE QUERIES (
    QUERY_NAME VARCHAR(50),
    RESULT VARCHAR(100),
    POSITION INT,
    RATING INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO QUERIES VALUES
('Dog', 'Golden Retriever', 1, 5),
('Dog', 'German Shepherd', 2, 5),
('Dog', 'Mule', 200, 1),
('Cat', 'Shirazi', 5, 2),
('Cat', 'Siamese', 3, 3),
('Cat', 'Sphynx', 7, 4);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM QUERIES ORDER BY QUERY_NAME, POSITION;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT QUERY_NAME,
       ROUND(SUM(RATING*1.0/POSITION)/COUNT(*),2) AS QUALITY,
       ROUND(COUNT(CASE WHEN RATING<3 THEN 1 ELSE NULL END)*100.00/COUNT(*), 2) AS POOR_QUERY_PERCENTAGE 
FROM QUERIES
GROUP BY QUERY_NAME
```

# [1241. Number of Comments per Post](https://leetcode.com/problems/number-of-comments-per-post/)
```
Table: Submissions
+---------------+----------+
| Column Name   | Type     |
+---------------+----------+
| sub_id        | int      |
| parent_id     | int      |
+---------------+----------+
This table may have duplicate rows.
Each row can be a post or comment on the post.
parent_id is null for posts.
parent_id for comments is sub_id for another post in the table.
 
Write a solution to find the number of comments per post. The result table should contain post_id and its corresponding number_of_comments.
- The Submissions table may contain duplicate comments. You should count the number of unique comments per post.
- The Submissions table may contain duplicate posts. You should treat them as one post.
- The result table should be ordered by post_id in ascending order.

The result format is in the following example.
Example 1:

Input: 
Submissions table:
+---------+------------+
| sub_id  | parent_id  |
+---------+------------+
| 1       | Null       |
| 2       | Null       |
| 1       | Null       |
| 12      | Null       |
| 3       | 1          |
| 5       | 2          |
| 3       | 1          |
| 4       | 1          |
| 9       | 1          |
| 10      | 2          |
| 6       | 7          |
+---------+------------+
Output: 
+---------+--------------------+
| post_id | number_of_comments |
+---------+--------------------+
| 1       | 3                  |
| 2       | 2                  |
| 12      | 0                  |
+---------+--------------------+
Explanation: 
The post with id 1 has three comments in the table with id 3, 4, and 9. The comment with id 3 is repeated in the table, we counted it only once.
The post with id 2 has two comments in the table with id 5 and 10.
The post with id 12 has no comments in the table.
The comment with id 6 is a comment on a deleted post with id 7 so we ignored it.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SUBMISSIONS;
GO
CREATE TABLE SUBMISSIONS (
    SUB_ID INT,
    PARENT_ID INT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SUBMISSIONS VALUES
(1, NULL),
(2, NULL),
(1, NULL),
(12, NULL),
(3, 1),
(5, 2),
(3, 1),
(4, 1),
(9, 1),
(10, 2),
(6, 7);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SUBMISSIONS;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH POSTS AS (
  SELECT 
    DISTINCT SUB_ID AS POST_ID 
  FROM 
    SUBMISSIONS 
  WHERE 
    PARENT_ID IS NULL
) 
SELECT 
  P.POST_ID, 
  COUNT(DISTINCT C.SUB_ID) AS NUMBER_OF_COMMENTS 
FROM 
  POSTS P
  LEFT JOIN SUBMISSIONS C ON (
    P.POST_ID = C.PARENT_ID
  ) 
GROUP BY 
  P.POST_ID;
```

# [1251. Average Selling Price](https://leetcode.com/problems/average-selling-price/)
```
Table: Prices
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| start_date    | date    |
| end_date      | date    |
| price         | int     |
+---------------+---------+
(product_id, start_date, end_date) is the primary key (combination of columns with unique values) for this table.
Each row of this table indicates the price of the product_id in the period from start_date to end_date.
For each product_id there will be no two overlapping periods. That means there will be no two intersecting periods for the same product_id.

Table: UnitsSold
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| purchase_date | date    |
| units         | int     |
+---------------+---------+
This table may contain duplicate rows.
Each row of this table indicates the date, units, and product_id of each product sold. 
 
Write a solution to find the average selling price for each product. average_price should be rounded to 2 decimal places. If a product does not have any sold units, its average selling price is assumed to be 0.
Return the result table in any order.

The result format is in the following example.
Example 1:

Input: 
Prices table:
+------------+------------+------------+--------+
| product_id | start_date | end_date   | price  |
+------------+------------+------------+--------+
| 1          | 2019-02-17 | 2019-02-28 | 5      |
| 1          | 2019-03-01 | 2019-03-22 | 20     |
| 2          | 2019-02-01 | 2019-02-20 | 15     |
| 2          | 2019-02-21 | 2019-03-31 | 30     |
+------------+------------+------------+--------+
UnitsSold table:
+------------+---------------+-------+
| product_id | purchase_date | units |
+------------+---------------+-------+
| 1          | 2019-02-25    | 100   |
| 1          | 2019-03-01    | 15    |
| 2          | 2019-02-10    | 200   |
| 2          | 2019-03-22    | 30    |
+------------+---------------+-------+
Output: 
+------------+---------------+
| product_id | average_price |
+------------+---------------+
| 1          | 6.96          |
| 2          | 16.96         |
+------------+---------------+
Explanation: 
Average selling price = Total Price of Product / Number of products sold.
Average selling price for product 1 = ((100 * 5) + (15 * 20)) / 115 = 6.96
Average selling price for product 2 = ((200 * 15) + (30 * 30)) / 230 = 16.96
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS UNITSSOLD;
DROP TABLE IF EXISTS PRICES;
GO
CREATE TABLE PRICES (
    PRODUCT_ID INT,
    START_DATE DATE,
    END_DATE DATE,
    PRICE INT
);
GO
CREATE TABLE UNITSSOLD (
    PRODUCT_ID INT,
    PURCHASE_DATE DATE,
    UNITS INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRICES VALUES
(1, '2019-02-17', '2019-02-28', 5),
(1, '2019-03-01', '2019-03-22', 20),
(2, '2019-02-01', '2019-02-20', 15),
(2, '2019-02-21', '2019-03-31', 30);
GO
INSERT INTO UNITSSOLD VALUES
(1, '2019-02-25', 100),
(1, '2019-03-01', 15),
(2, '2019-02-10', 200),
(2, '2019-03-22', 30);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRICES ORDER BY PRODUCT_ID, START_DATE;
SELECT * FROM UNITSSOLD ORDER BY PRODUCT_ID, PURCHASE_DATE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  P.PRODUCT_ID, 
  ISNULL(
    ROUND(SUM(P.PRICE * U.UNITS * 1.0) / SUM(U.UNITS),2),0
  ) AS AVERAGE_PRICE 
FROM 
  PRICES P 
  LEFT JOIN UNITSSOLD U ON P.PRODUCT_ID = U.PRODUCT_ID 
  AND U.PURCHASE_DATE BETWEEN P.START_DATE AND P.END_DATE 
GROUP BY 
  P.PRODUCT_ID;
```

# [1280. Students and Examinations](https://leetcode.com/problems/students-and-examinations/)
```
Table: Students
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| student_id    | int     |
| student_name  | varchar |
+---------------+---------+
student_id is the primary key (column with unique values) for this table.
Each row of this table contains the ID and the name of one student in the school.
 
Table: Subjects
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| subject_name | varchar |
+--------------+---------+
subject_name is the primary key (column with unique values) for this table.
Each row of this table contains the name of one subject in the school.

Table: Examinations
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| student_id   | int     |
| subject_name | varchar |
+--------------+---------+
There is no primary key (column with unique values) for this table. It may contain duplicates.
Each student from the Students table takes every course from the Subjects table.
Each row of this table indicates that a student with ID student_id attended the exam of subject_name.
 

Write a solution to find the number of times each student attended each exam.
Return the result table ordered by student_id and subject_name.
The result format is in the following example.

Example 1:

Input: 
Students table:
+------------+--------------+
| student_id | student_name |
+------------+--------------+
| 1          | Alice        |
| 2          | Bob          |
| 13         | John         |
| 6          | Alex         |
+------------+--------------+
Subjects table:
+--------------+
| subject_name |
+--------------+
| Math         |
| Physics      |
| Programming  |
+--------------+
Examinations table:
+------------+--------------+
| student_id | subject_name |
+------------+--------------+
| 1          | Math         |
| 1          | Physics      |
| 1          | Programming  |
| 2          | Programming  |
| 1          | Physics      |
| 1          | Math         |
| 13         | Math         |
| 13         | Programming  |
| 13         | Physics      |
| 2          | Math         |
| 1          | Math         |
+------------+--------------+
Output: 
+------------+--------------+--------------+----------------+
| student_id | student_name | subject_name | attended_exams |
+------------+--------------+--------------+----------------+
| 1          | Alice        | Math         | 3              |
| 1          | Alice        | Physics      | 2              |
| 1          | Alice        | Programming  | 1              |
| 2          | Bob          | Math         | 1              |
| 2          | Bob          | Physics      | 0              |
| 2          | Bob          | Programming  | 1              |
| 6          | Alex         | Math         | 0              |
| 6          | Alex         | Physics      | 0              |
| 6          | Alex         | Programming  | 0              |
| 13         | John         | Math         | 1              |
| 13         | John         | Physics      | 1              |
| 13         | John         | Programming  | 1              |
+------------+--------------+--------------+----------------+
Explanation: 
The result table should contain all students and all subjects.
Alice attended the Math exam 3 times, the Physics exam 2 times, and the Programming exam 1 time.
Bob attended the Math exam 1 time, the Programming exam 1 time, and did not attend the Physics exam.
Alex did not attend any exams.
John attended the Math exam 1 time, the Physics exam 1 time, and the Programming exam 1 time.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS EXAMINATIONS;
DROP TABLE IF EXISTS SUBJECTS;
DROP TABLE IF EXISTS STUDENTS;
GO
CREATE TABLE STUDENTS (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(50)
);
GO
CREATE TABLE SUBJECTS (
    SUBJECT_NAME VARCHAR(50)
);
GO
CREATE TABLE EXAMINATIONS (
    STUDENT_ID INT,
    SUBJECT_NAME VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO STUDENTS VALUES
(1, 'Alice'),
(2, 'Bob'),
(13, 'John'),
(6, 'Alex');
GO
INSERT INTO SUBJECTS VALUES
('Math'),
('Physics'),
('Programming');
GO
INSERT INTO EXAMINATIONS VALUES
(1, 'Math'),
(1, 'Physics'),
(1, 'Programming'),
(2, 'Programming'),
(1, 'Physics'),
(1, 'Math'),
(13, 'Math'),
(13, 'Programming'),
(13, 'Physics'),
(2, 'Math'),
(1, 'Math');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM STUDENTS ORDER BY STUDENT_ID;
SELECT * FROM SUBJECTS ORDER BY SUBJECT_NAME;
SELECT * FROM EXAMINATIONS ORDER BY STUDENT_ID, SUBJECT_NAME;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  S.STUDENT_ID, 
  S.STUDENT_NAME, 
  SB.SUBJECT_NAME, 
  COUNT(E.STUDENT_ID) AS ATTENDED_EXAMS 
FROM 
  STUDENTS S CROSS 
  JOIN SUBJECTS SB
  LEFT JOIN EXAMINATIONS E ON (
    S.STUDENT_ID = E.STUDENT_ID 
    AND SB.SUBJECT_NAME = E.SUBJECT_NAME
  ) 
GROUP BY 
  S.STUDENT_ID, S.STUDENT_NAME, SB.SUBJECT_NAME 
ORDER BY 
  1, 2, 3
```

# [1294. Weather Type in Each Country](https://leetcode.com/problems/weather-type-in-each-country/)
```
Table: Countries
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| country_id    | int     |
| country_name  | varchar |
+---------------+---------+
country_id is the primary key (column with unique values) for this table.
Each row of this table contains the ID and the name of one country.

Table: Weather
+---------------+------+
| Column Name   | Type |
+---------------+------+
| country_id    | int  |
| weather_state | int  |
| day           | date |
+---------------+------+
(country_id, day) is the primary key (combination of columns with unique values) for this table.
Each row of this table indicates the weather state in a country for one day.

Write a solution to find the type of weather in each country for November 2019.
The type of weather is:
- Cold if the average weather_state is less than or equal 15,
- Hot if the average weather_state is greater than or equal to 25, and
- Warm otherwise.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Countries table:
+------------+--------------+
| country_id | country_name |
+------------+--------------+
| 2          | USA          |
| 3          | Australia    |
| 7          | Peru         |
| 5          | China        |
| 8          | Morocco      |
| 9          | Spain        |
+------------+--------------+
Weather table:
+------------+---------------+------------+
| country_id | weather_state | day        |
+------------+---------------+------------+
| 2          | 15            | 2019-11-01 |
| 2          | 12            | 2019-10-28 |
| 2          | 12            | 2019-10-27 |
| 3          | -2            | 2019-11-10 |
| 3          | 0             | 2019-11-11 |
| 3          | 3             | 2019-11-12 |
| 5          | 16            | 2019-11-07 |
| 5          | 18            | 2019-11-09 |
| 5          | 21            | 2019-11-23 |
| 7          | 25            | 2019-11-28 |
| 7          | 22            | 2019-12-01 |
| 7          | 20            | 2019-12-02 |
| 8          | 25            | 2019-11-05 |
| 8          | 27            | 2019-11-15 |
| 8          | 31            | 2019-11-25 |
| 9          | 7             | 2019-10-23 |
| 9          | 3             | 2019-12-23 |
+------------+---------------+------------+
Output: 
+--------------+--------------+
| country_name | weather_type |
+--------------+--------------+
| USA          | Cold         |
| Australia    | Cold         |
| Peru         | Hot          |
| Morocco      | Hot          |
| China        | Warm         |
+--------------+--------------+
Explanation: 
Average weather_state in USA in November is (15) / 1 = 15 so weather type is Cold.
Average weather_state in Austraila in November is (-2 + 0 + 3) / 3 = 0.333 so weather type is Cold.
Average weather_state in Peru in November is (25) / 1 = 25 so the weather type is Hot.
Average weather_state in China in November is (16 + 18 + 21) / 3 = 18.333 so weather type is Warm.
Average weather_state in Morocco in November is (25 + 27 + 31) / 3 = 27.667 so weather type is Hot.
We know nothing about the average weather_state in Spain in November so we do not include it in the result
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS WEATHER;
DROP TABLE IF EXISTS COUNTRIES;
GO
CREATE TABLE COUNTRIES (
    COUNTRY_ID INT,
    COUNTRY_NAME VARCHAR(50)
);
GO
CREATE TABLE WEATHER (
    COUNTRY_ID INT,
    WEATHER_STATE INT,
    DAY DATE
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO COUNTRIES VALUES
(2, 'USA'),
(3, 'Australia'),
(7, 'Peru'),
(5, 'China'),
(8, 'Morocco'),
(9, 'Spain');
GO
INSERT INTO WEATHER VALUES
(2, 15, '2019-11-01'),
(2, 12, '2019-10-28'),
(2, 12, '2019-10-27'),
(3, -2, '2019-11-10'),
(3, 0, '2019-11-11'),
(3, 3, '2019-11-12'),
(5, 16, '2019-11-07'),
(5, 18, '2019-11-09'),
(5, 21, '2019-11-23'),
(7, 25, '2019-11-28'),
(7, 22, '2019-12-01'),
(7, 20, '2019-12-02'),
(8, 25, '2019-11-05'),
(8, 27, '2019-11-15'),
(8, 31, '2019-11-25'),
(9, 7, '2019-10-23'),
(9, 3, '2019-12-23');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM COUNTRIES ORDER BY COUNTRY_ID;
SELECT * FROM WEATHER ORDER BY COUNTRY_ID, DAY;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  COUNTRY_NAME,
  (
    CASE
      WHEN AVG(W.WEATHER_STATE * 1.0) <= 15.0 THEN 'Cold'
      WHEN AVG(W.WEATHER_STATE * 1.0) >= 25.0 THEN 'Hot'
      ELSE 'Warm'
    END
  ) AS WEATHER_TYPE
FROM COUNTRIES C 
INNER JOIN WEATHER W
  ON C.COUNTRY_ID = W.COUNTRY_ID
WHERE DAY BETWEEN '2019-11-01' AND '2019-11-30'
GROUP BY COUNTRY_NAME;
```

# [1303. Find the Team Size](https://leetcode.com/problems/find-the-team-size/)
```
Table: Employee
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| employee_id   | int     |
| team_id       | int     |
+---------------+---------+
employee_id is the primary key for this table.
Each row of this table contains the ID of each employee and their respective team.

Write an SQL query to find the team size of each of the employees.
Return result table in any order.

The query result format is in the following example:
Employee Table:
+-------------+------------+
| employee_id | team_id    |
+-------------+------------+
|     1       |     8      |
|     2       |     8      |
|     3       |     8      |
|     4       |     7      |
|     5       |     9      |
|     6       |     9      |
+-------------+------------+
Result table:
+-------------+------------+
| employee_id | team_size  |
+-------------+------------+
|     1       |     3      |
|     2       |     3      |
|     3       |     3      |
|     4       |     1      |
|     5       |     2      |
|     6       |     2      |
+-------------+------------+
Employees with Id 1,2,3 are part of a team with team_id = 8.
Employees with Id 4 is part of a team with team_id = 7.
Employees with Id 5,6 are part of a team with team_id = 9.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEE;
GO
CREATE TABLE EMPLOYEE (
    EMPLOYEE_ID INT,
    TEAM_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE VALUES
(1, 8),
(2, 8),
(3, 8),
(4, 7),
(5, 9),
(6, 9);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE ORDER BY EMPLOYEE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  EMPLOYEE_ID,
  COUNT(*) OVER(PARTITION BY TEAM_ID) AS TEAM_SIZE
FROM EMPLOYEE;
```

# [1322. Ads Performance](https://leetcode.com/problems/ads-performance/)
```
Table: Ads
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| ad_id         | int     |
| user_id       | int     |
| action        | enum    |
+---------------+---------+
(ad_id, user_id) is the primary key for this table.
Each row of this table contains the ID of an Ad, the ID of a user and the action taken by this user regarding this Ad.
The action column is an ENUM type of ('Clicked', 'Viewed', 'Ignored').
 
A company is running Ads and wants to calculate the performance of each Ad.

Performance of the Ad is measured using Click-Through Rate (CTR) where:
CTR = (Number of Clicks) / (Number of Clicks + Number of Views) * 100
Write an SQL query to find the ctr of each Ad.
Round ctr to 2 decimal points. Order the result table by ctr in descending order and by ad_id in ascending order in case of a tie.
The query result format is in the following example:

Ads table:
+-------+---------+---------+
| ad_id | user_id | action  |
+-------+---------+---------+
| 1     | 1       | Clicked |
| 2     | 2       | Clicked |
| 3     | 3       | Viewed  |
| 5     | 5       | Ignored |
| 1     | 7       | Ignored |
| 2     | 7       | Viewed  |
| 3     | 5       | Clicked |
| 1     | 4       | Viewed  |
| 2     | 11      | Viewed  |
| 1     | 2       | Clicked |
+-------+---------+---------+
Result table:
+-------+-------+
| ad_id | ctr   |
+-------+-------+
| 1     | 66.67 |
| 3     | 50.00 |
| 2     | 33.33 |
| 5     | 0.00  |
+-------+-------+
for ad_id = 1, ctr = (2/(2+1)) * 100 = 66.67
for ad_id = 2, ctr = (1/(1+2)) * 100 = 33.33
for ad_id = 3, ctr = (1/(1+1)) * 100 = 50.00
for ad_id = 5, ctr = 0.00, Note that ad_id = 5 has no clicks or views.
Note that we don't care about Ignored Ads.
Result table is ordered by the ctr. in case of a tie we order them by ad_id
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ADS;
GO
CREATE TABLE ADS (
    AD_ID INT,
    USER_ID INT,
    ACTION VARCHAR(20)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ADS VALUES
(1, 1, 'Clicked'),
(2, 2, 'Clicked'),
(3, 3, 'Viewed'),
(5, 5, 'Ignored'),
(1, 7, 'Ignored'),
(2, 7, 'Viewed'),
(3, 5, 'Clicked'),
(1, 4, 'Viewed'),
(2, 11, 'Viewed'),
(1, 2, 'Clicked');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ADS ORDER BY AD_ID, USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    AD_ID,
    ROUND(
        ISNULL(
            SUM(CASE WHEN ACTION = 'Clicked' THEN 1 ELSE 0 END) * 100.0
            /
            NULLIF(SUM(CASE WHEN ACTION IN ('Clicked', 'Viewed') THEN 1 ELSE 0 END),0),0),
        2
    ) AS CTR
FROM ADS
GROUP BY AD_ID
ORDER BY CTR DESC, AD_ID;
```

# [1327. List the Products Ordered in a Period](https://leetcode.com/problems/list-the-products-ordered-in-a-period/)
```
Table: Products
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| product_id       | int     |
| product_name     | varchar |
| product_category | varchar |
+------------------+---------+
product_id is the primary key (column with unique values) for this table.
This table contains data about the company's products.
 
Table: Orders
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| order_date    | date    |
| unit          | int     |
+---------------+---------+
This table may have duplicate rows.
product_id is a foreign key (reference column) to the Products table.
unit is the number of products ordered in order_date.

Write a solution to get the names of products that have at least 100 units ordered in February 2020 and their amount.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Products table:
+-------------+-----------------------+------------------+
| product_id  | product_name          | product_category |
+-------------+-----------------------+------------------+
| 1           | Leetcode Solutions    | Book             |
| 2           | Jewels of Stringology | Book             |
| 3           | HP                    | Laptop           |
| 4           | Lenovo                | Laptop           |
| 5           | Leetcode Kit          | T-shirt          |
+-------------+-----------------------+------------------+
Orders table:
+--------------+--------------+----------+
| product_id   | order_date   | unit     |
+--------------+--------------+----------+
| 1            | 2020-02-05   | 60       |
| 1            | 2020-02-10   | 70       |
| 2            | 2020-01-18   | 30       |
| 2            | 2020-02-11   | 80       |
| 3            | 2020-02-17   | 2        |
| 3            | 2020-02-24   | 3        |
| 4            | 2020-03-01   | 20       |
| 4            | 2020-03-04   | 30       |
| 4            | 2020-03-04   | 60       |
| 5            | 2020-02-25   | 50       |
| 5            | 2020-02-27   | 50       |
| 5            | 2020-03-01   | 50       |
+--------------+--------------+----------+
Output: 
+--------------------+---------+
| product_name       | unit    |
+--------------------+---------+
| Leetcode Solutions | 130     |
| Leetcode Kit       | 100     |
+--------------------+---------+
Explanation: 
Products with product_id = 1 is ordered in February a total of (60 + 70) = 130.
Products with product_id = 2 is ordered in February a total of 80.
Products with product_id = 3 is ordered in February a total of (2 + 3) = 5.
Products with product_id = 4 was not ordered in February 2020.
Products with product_id = 5 is ordered in February a total of (50 + 50) = 100.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    PRODUCT_NAME VARCHAR(100),
    PRODUCT_CATEGORY VARCHAR(50)
);
GO
CREATE TABLE ORDERS (
    PRODUCT_ID INT,
    ORDER_DATE DATE,
    UNIT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(1, 'Leetcode Solutions', 'Book'),
(2, 'Jewels of Stringology', 'Book'),
(3, 'HP', 'Laptop'),
(4, 'Lenovo', 'Laptop'),
(5, 'Leetcode Kit', 'T-shirt');
GO
INSERT INTO ORDERS VALUES
(1, '2020-02-05', 60),
(1, '2020-02-10', 70),
(2, '2020-01-18', 30),
(2, '2020-02-11', 80),
(3, '2020-02-17', 2),
(3, '2020-02-24', 3),
(4, '2020-03-01', 20),
(4, '2020-03-04', 30),
(4, '2020-03-04', 60),
(5, '2020-02-25', 50),
(5, '2020-02-27', 50),
(5, '2020-03-01', 50);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
SELECT * FROM ORDERS ORDER BY PRODUCT_ID, ORDER_DATE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  P.PRODUCT_NAME,
  SUM(O.UNIT) AS UNIT
FROM PRODUCTS P
INNER JOIN ORDERS O
ON P.PRODUCT_ID = O.PRODUCT_ID
WHERE FORMAT(O.ORDER_DATE, 'yyyy-MM') = '2020-02'
GROUP BY P.PRODUCT_NAME
HAVING SUM(O.UNIT) >= 100;
```

# [1350. Students With Invalid Departments](https://leetcode.com/problems/students-with-invalid-departments/)
```
Table: Departments
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| name          | varchar |
+---------------+---------+
id is the primary key of this table.
The table has information about the id of each department of a university.
 
Table: Students
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| name          | varchar |
| department_id | int     |
+---------------+---------+
id is the primary key of this table.
The table has information about the id of each student at a university and the id of the department he/she studies at.

Write an SQL query to find the id and the name of all students who are enrolled in departments that no longer exists.
Return the result table in any order.

The query result format is in the following example:
Departments table:
+------+--------------------------+
| id   | name                     |
+------+--------------------------+
| 1    | Electrical Engineering   |
| 7    | Computer Engineering     |
| 13   | Bussiness Administration |
+------+--------------------------+
Students table:
+------+----------+---------------+
| id   | name     | department_id |
+------+----------+---------------+
| 23   | Alice    | 1             |
| 1    | Bob      | 7             |
| 5    | Jennifer | 13            |
| 2    | John     | 14            |
| 4    | Jasmine  | 77            |
| 3    | Steve    | 74            |
| 6    | Luis     | 1             |
| 8    | Jonathan | 7             |
| 7    | Daiana   | 33            |
| 11   | Madelynn | 1             |
+------+----------+---------------+
Result table:
+------+----------+
| id   | name     |
+------+----------+
| 2    | John     |
| 7    | Daiana   |
| 4    | Jasmine  |
| 3    | Steve    |
+------+----------+
John, Daiana, Steve and Jasmine are enrolled in departments 14, 33, 74 and 77 respectively. department 14, 33, 74 and 77 doesn't exist in the Departments table.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS STUDENTS;
DROP TABLE IF EXISTS DEPARTMENTS;
GO
CREATE TABLE DEPARTMENTS (
    ID INT,
    NAME VARCHAR(100)
);
GO
CREATE TABLE STUDENTS (
    ID INT,
    NAME VARCHAR(50),
    DEPARTMENT_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO DEPARTMENTS VALUES
(1, 'Electrical Engineering'),
(7, 'Computer Engineering'),
(13, 'Bussiness Administration');
GO
INSERT INTO STUDENTS VALUES
(23, 'Alice', 1),
(1, 'Bob', 7),
(5, 'Jennifer', 13),
(2, 'John', 14),
(4, 'Jasmine', 77),
(3, 'Steve', 74),
(6, 'Luis', 1),
(8, 'Jonathan', 7),
(7, 'Daiana', 33),
(11, 'Madelynn', 1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM DEPARTMENTS ORDER BY ID;
SELECT * FROM STUDENTS ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  STUDENTS.ID,
  STUDENTS.NAME
FROM STUDENTS
LEFT JOIN DEPARTMENTS
  ON STUDENTS.DEPARTMENT_ID = DEPARTMENTS.ID
WHERE DEPARTMENTS.ID IS NULL;
```

# [1378. Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/)
```
Table: Employees
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| name          | varchar |
+---------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains the id and the name of an employee in a company.
 
Table: EmployeeUNI
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| unique_id     | int     |
+---------------+---------+
(id, unique_id) is the primary key (combination of columns with unique values) for this table.
Each row of this table contains the id and the corresponding unique id of an employee in the company.

Write a solution to show the unique ID of each user, If a user does not have a unique ID replace just show null.
Return the result table in any order.

The result format is in the following example.
Example 1:

Input: 
Employees table:
+----+----------+
| id | name     |
+----+----------+
| 1  | Alice    |
| 7  | Bob      |
| 11 | Meir     |
| 90 | Winston  |
| 3  | Jonathan |
+----+----------+
EmployeeUNI table:
+----+-----------+
| id | unique_id |
+----+-----------+
| 3  | 1         |
| 11 | 2         |
| 90 | 3         |
+----+-----------+
Output: 
+-----------+----------+
| unique_id | name     |
+-----------+----------+
| null      | Alice    |
| null      | Bob      |
| 2         | Meir     |
| 3         | Winston  |
| 1         | Jonathan |
+-----------+----------+
Explanation: 
Alice and Bob do not have a unique ID, We will show null instead.
The unique ID of Meir is 2.
The unique ID of Winston is 3.
The unique ID of Jonathan is 1.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEEUNI;
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    ID INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE EMPLOYEEUNI (
    ID INT,
    UNIQUE_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(1, 'Alice'),
(7, 'Bob'),
(11, 'Meir'),
(90, 'Winston'),
(3, 'Jonathan');
GO
INSERT INTO EMPLOYEEUNI VALUES
(3, 1),
(11, 2),
(90, 3);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY ID;
SELECT * FROM EMPLOYEEUNI ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  EU.UNIQUE_ID,
  E.NAME
FROM EMPLOYEES E
LEFT JOIN EMPLOYEEUNI EU
ON E.ID = EU.ID;
```

# [1407. Top Travellers](https://leetcode.com/problems/top-travellers/)
```
Table: Users
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| name          | varchar |
+---------------+---------+
id is the column with unique values for this table.
name is the name of the user.
 
Table: Rides
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| user_id       | int     |
| distance      | int     |
+---------------+---------+
id is the column with unique values for this table.
user_id is the id of the user who traveled the distance "distance".

Write a solution to report the distance traveled by each user.

Return the result table ordered by travelled_distance in descending order, if two or more users traveled the same distance, order them by their name in ascending order.

The result format is in the following example.

Example 1:

Input: 
Users table:
+------+-----------+
| id   | name      |
+------+-----------+
| 1    | Alice     |
| 2    | Bob       |
| 3    | Alex      |
| 4    | Donald    |
| 7    | Lee       |
| 13   | Jonathan  |
| 19   | Elvis     |
+------+-----------+
Rides table:
+------+----------+----------+
| id   | user_id  | distance |
+------+----------+----------+
| 1    | 1        | 120      |
| 2    | 2        | 317      |
| 3    | 3        | 222      |
| 4    | 7        | 100      |
| 5    | 13       | 312      |
| 6    | 19       | 50       |
| 7    | 7        | 120      |
| 8    | 19       | 400      |
| 9    | 7        | 230      |
+------+----------+----------+
Output: 
+----------+--------------------+
| name     | travelled_distance |
+----------+--------------------+
| Elvis    | 450                |
| Lee      | 450                |
| Bob      | 317                |
| Jonathan | 312                |
| Alex     | 222                |
| Alice    | 120                |
| Donald   | 0                  |
+----------+--------------------+
Explanation: 
Elvis and Lee traveled 450 miles, Elvis is the top traveler as his name is alphabetically smaller than Lee.
Bob, Jonathan, Alex, and Alice have only one ride and we just order them by the total distances of the ride.
Donald did not have any rides, the distance traveled by him is 0.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS RIDES;
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    ID INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE RIDES (
    ID INT,
    USER_ID INT,
    DISTANCE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(1, 'Alice'),
(2, 'Bob'),
(3, 'Alex'),
(4, 'Donald'),
(7, 'Lee'),
(13, 'Jonathan'),
(19, 'Elvis');
GO
INSERT INTO RIDES VALUES
(1, 1, 120),
(2, 2, 317),
(3, 3, 222),
(4, 7, 100),
(5, 13, 312),
(6, 19, 50),
(7, 7, 120),
(8, 19, 400),
(9, 7, 230);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY ID;
SELECT * FROM RIDES ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  NAME, TRAVELLED_DISTANCE 
FROM 
  (
    SELECT 
      U.ID, U.NAME, ISNULL(SUM(R.DISTANCE), 0) AS TRAVELLED_DISTANCE 
    FROM 
      USERS U 
      LEFT JOIN RIDES R ON (U.ID = R.USER_ID) 
    GROUP BY 
      U.ID, U.NAME
  ) D 
ORDER BY 2 DESC, 1;
```

# [1421. NPV Queries](https://leetcode.com/problems/npv-queries/)
```
Table: NPV
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| year          | int     |
| npv           | int     |
+---------------+---------+
(id, year) is the primary key (combination of columns with unique values) of this table.
The table has information about the id and the year of each inventory and the corresponding net present value.

Table: Queries
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| year          | int     |
+---------------+---------+
(id, year) is the primary key (combination of columns with unique values) of this table.
The table has information about the id and the year of each inventory query.

Write a solution to find the npv of each query of the Queries table.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
NPV table:
+------+--------+--------+
| id   | year   | npv    |
+------+--------+--------+
| 1    | 2018   | 100    |
| 7    | 2020   | 30     |
| 13   | 2019   | 40     |
| 1    | 2019   | 113    |
| 2    | 2008   | 121    |
| 3    | 2009   | 12     |
| 11   | 2020   | 99     |
| 7    | 2019   | 0      |
+------+--------+--------+
Queries table:
+------+--------+
| id   | year   |
+------+--------+
| 1    | 2019   |
| 2    | 2008   |
| 3    | 2009   |
| 7    | 2018   |
| 7    | 2019   |
| 7    | 2020   |
| 13   | 2019   |
+------+--------+
Output: 
+------+--------+--------+
| id   | year   | npv    |
+------+--------+--------+
| 1    | 2019   | 113    |
| 2    | 2008   | 121    |
| 3    | 2009   | 12     |
| 7    | 2018   | 0      |
| 7    | 2019   | 0      |
| 7    | 2020   | 30     |
| 13   | 2019   | 40     |
+------+--------+--------+
Explanation: 
The npv value of (7, 2018) is not present in the NPV table, we consider it 0.
The npv values of all other queries can be found in the NPV table.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS NPV;
DROP TABLE IF EXISTS QUERIES;
GO
CREATE TABLE NPV (
    ID INT,
    YEAR INT,
    NPV INT
);
GO
CREATE TABLE QUERIES (
    ID INT,
    YEAR INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO NPV VALUES
(1, 2018, 100),
(7, 2020, 30),
(13, 2019, 40),
(1, 2019, 113),
(2, 2008, 121),
(3, 2009, 12),
(11, 2020, 99),
(7, 2019, 0);
GO
INSERT INTO QUERIES VALUES
(1, 2019),
(2, 2008),
(3, 2009),
(7, 2018),
(7, 2019),
(7, 2020),
(13, 2019);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM NPV ORDER BY ID, YEAR;
SELECT * FROM QUERIES ORDER BY ID, YEAR;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  Q.ID,
  Q.YEAR,
  ISNULL(N.NPV, 0) AS NPV
FROM QUERIES Q
LEFT JOIN NPV N
ON Q.ID = N.ID AND Q.YEAR = N.YEAR;
```

# [1435. Create a Session Bar Chart](https://leetcode.com/problems/create-a-session-bar-chart/)
```
Table: Sessions
+---------------------+---------+
| Column Name         | Type    |
+---------------------+---------+
| session_id          | int     |
| duration            | int     |
+---------------------+---------+
session_id is the column of unique values for this table.
duration is the time in seconds that a user has visited the application.

You want to know how long a user visits your application. You decided to create bins of "[0-5>", "[5-10>", "[10-15>", and "15 minutes or more" and count the number of sessions on it.

Write a solution to report the (bin, total).

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Sessions table:
+-------------+---------------+
| session_id  | duration      |
+-------------+---------------+
| 1           | 30            |
| 2           | 199           |
| 3           | 299           |
| 4           | 580           |
| 5           | 1000          |
+-------------+---------------+
Output: 
+--------------+--------------+
| bin          | total        |
+--------------+--------------+
| [0-5>        | 3            |
| [5-10>       | 1            |
| [10-15>      | 0            |
| 15 or more   | 1            |
+--------------+--------------+
Explanation: 
For session_id 1, 2, and 3 have a duration greater or equal than 0 minutes and less than 5 minutes.
For session_id 4 has a duration greater or equal than 5 minutes and less than 10 minutes.
There is no session with a duration greater than or equal to 10 minutes and less than 15 minutes.
For session_id 5 has a duration greater than or equal to 15 minutes.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SESSIONS;
GO
CREATE TABLE SESSIONS (
    SESSION_ID INT,
    DURATION INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SESSIONS VALUES
(1, 30),
(2, 199),
(3, 299),
(4, 580),
(5, 1000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SESSIONS ORDER BY SESSION_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  '[0-5>' AS BIN, 
  COUNT(1) AS TOTAL 
FROM SESSIONS WHERE DURATION < 300 
UNION 
SELECT 
  '[5-10>' AS BIN, 
  COUNT(1) AS TOTAL 
FROM SESSIONS WHERE 300 <= DURATION AND DURATION < 600 
UNION 
SELECT 
  '[10-15>' AS BIN, 
  COUNT(1) AS TOTAL 
FROM SESSIONS WHERE 600 <= DURATION AND DURATION < 900 
UNION 
SELECT 
  '15 OR MORE' AS BIN, 
  COUNT(1) AS TOTAL 
FROM SESSIONS WHERE 900 <= DURATION;
```

# [1484. Group Sold Products By The Date](https://leetcode.com/problems/group-sold-products-by-the-date/)
```
Table Activities:
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| sell_date   | date    |
| product     | varchar |
+-------------+---------+
There is no primary key (column with unique values) for this table. It may contain duplicates.
Each row of this table contains the product name and the date it was sold in a market.
 
Write a solution to find for each date the number of different products sold and their names.

The sold products names for each date should be sorted lexicographically.

Return the result table ordered by sell_date.

The result format is in the following example.

Example 1:

Input: 
Activities table:
+------------+------------+
| sell_date  | product    |
+------------+------------+
| 2020-05-30 | Headphone  |
| 2020-06-01 | Pencil     |
| 2020-06-02 | Mask       |
| 2020-05-30 | Basketball |
| 2020-06-01 | Bible      |
| 2020-06-02 | Mask       |
| 2020-05-30 | T-Shirt    |
+------------+------------+
Output: 
+------------+----------+------------------------------+
| sell_date  | num_sold | products                     |
+------------+----------+------------------------------+
| 2020-05-30 | 3        | Basketball,Headphone,T-shirt |
| 2020-06-01 | 2        | Bible,Pencil                 |
| 2020-06-02 | 1        | Mask                         |
+------------+----------+------------------------------+
Explanation: 
For 2020-05-30, Sold items were (Headphone, Basketball, T-shirt), we sort them lexicographically and separate them by a comma.
For 2020-06-01, Sold items were (Pencil, Bible), we sort them lexicographically and separate them by a comma.
For 2020-06-02, the Sold item is (Mask), we just return it.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITIES;
GO
CREATE TABLE ACTIVITIES (
    SELL_DATE DATE,
    PRODUCT VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITIES VALUES
('2020-05-30', 'Headphone'),
('2020-06-01', 'Pencil'),
('2020-06-02', 'Mask'),
('2020-05-30', 'Basketball'),
('2020-06-01', 'Bible'),
('2020-06-02', 'Mask'),
('2020-05-30', 'T-Shirt');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITIES ORDER BY SELL_DATE, PRODUCT;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH T AS (
    SELECT DISTINCT * FROM ACTIVITIES
    )
SELECT 
     SELL_DATE
    ,COUNT(1) AS NUM_SOLD
    ,STRING_AGG(PRODUCT,',') WITHIN GROUP (ORDER BY PRODUCT) AS PRODUCTS
FROM T
GROUP BY SELL_DATE
ORDER BY SELL_DATE
```

# [1495. Friendly Movies Streamed Last Month](https://leetcode.com/problems/friendly-movies-streamed-last-month/)
```
Table: TVProgram
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| program_date  | date    |
| content_id    | int     |
| channel       | varchar |
+---------------+---------+
(program_date, content_id) is the primary key (combination of columns with unique values) for this table.
This table contains information of the programs on the TV.
content_id is the id of the program in some channel on the TV.

Table: Content
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| content_id       | varchar |
| title            | varchar |
| Kids_content     | enum    |
| content_type     | varchar |
+------------------+---------+
content_id is the primary key (column with unique values) for this table.
Kids_content is an ENUM (category) of types ('Y', 'N') where: 
'Y' means is content for kids otherwise 'N' is not content for kids.
content_type is the category of the content as movies, series, etc.

Write a solution to report the distinct titles of the kid-friendly movies streamed in June 2020.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
TVProgram table:
+--------------------+--------------+-------------+
| program_date       | content_id   | channel     |
+--------------------+--------------+-------------+
| 2020-06-10 08:00   | 1            | LC-Channel  |
| 2020-05-11 12:00   | 2            | LC-Channel  |
| 2020-05-12 12:00   | 3            | LC-Channel  |
| 2020-05-13 14:00   | 4            | Disney Ch   |
| 2020-06-18 14:00   | 4            | Disney Ch   |
| 2020-07-15 16:00   | 5            | Disney Ch   |
+--------------------+--------------+-------------+
Content table:
+------------+----------------+---------------+---------------+
| content_id | title          | Kids_content  | content_type  |
+------------+----------------+---------------+---------------+
| 1          | Leetcode Movie | N             | Movies        |
| 2          | Alg. for Kids  | Y             | Series        |
| 3          | Database Sols  | N             | Series        |
| 4          | Aladdin        | Y             | Movies        |
| 5          | Cinderella     | Y             | Movies        |
+------------+----------------+---------------+---------------+
Output: 
+--------------+
| title        |
+--------------+
| Aladdin      |
+--------------+
Explanation: 
"Leetcode Movie" is not a content for kids.
"Alg. for Kids" is not a movie.
"Database Sols" is not a movie
"Alladin" is a movie, content for kids and was streamed in June 2020.
"Cinderella" was not streamed in June 2020.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS TVPROGRAM;
DROP TABLE IF EXISTS CONTENT;
GO
CREATE TABLE TVPROGRAM (
    PROGRAM_DATE DATETIME,
    CONTENT_ID INT,
    CHANNEL VARCHAR(50)
);
GO
CREATE TABLE CONTENT (
    CONTENT_ID INT,
    TITLE VARCHAR(100),
    KIDS_CONTENT CHAR(1),
    CONTENT_TYPE VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TVPROGRAM VALUES
('2020-06-10 08:00:00', 1, 'LC-Channel'),
('2020-05-11 12:00:00', 2, 'LC-Channel'),
('2020-05-12 12:00:00', 3, 'LC-Channel'),
('2020-05-13 14:00:00', 4, 'Disney Ch'),
('2020-06-18 14:00:00', 4, 'Disney Ch'),
('2020-07-15 16:00:00', 5, 'Disney Ch');
GO
INSERT INTO CONTENT VALUES
(1, 'Leetcode Movie', 'N', 'Movies'),
(2, 'Alg. for Kids', 'Y', 'Series'),
(3, 'Database Sols', 'N', 'Series'),
(4, 'Aladdin', 'Y', 'Movies'),
(5, 'Cinderella', 'Y', 'Movies');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TVPROGRAM ORDER BY PROGRAM_DATE;
SELECT * FROM CONTENT ORDER BY CONTENT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT DISTINCT C.TITLE
FROM CONTENT C
INNER JOIN TVPROGRAM TV ON C.CONTENT_ID = TV.CONTENT_ID 
WHERE
    C.KIDS_CONTENT = 'Y'
    AND C.CONTENT_TYPE = 'Movies'
    AND FORMAT(TV.PROGRAM_DATE, 'yyyy-MM') = '2020-06';
```

# [1511. Customer Order Frequency](https://leetcode.com/problems/customer-order-frequency/)
```
Table: Customers
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| customer_id   | int     |
| name          | varchar |
| country       | varchar |
+---------------+---------+
customer_id is the column with unique values for this table.
This table contains information about the customers in the company.

Table: Product
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| description   | varchar |
| price         | int     |
+---------------+---------+
product_id is the column with unique values for this table.
This table contains information on the products in the company.
price is the product cost.

Table: Orders
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| order_id      | int     |
| customer_id   | int     |
| product_id    | int     |
| order_date    | date    |
| quantity      | int     |
+---------------+---------+
order_id is the column with unique values for this table.
This table contains information on customer orders.
customer_id is the id of the customer who bought "quantity" products with id "product_id".
Order_date is the date in format ('YYYY-MM-DD') when the order was shipped.

Write a solution to report the customer_id and customer_name of customers who have spent at least $100 in each month of June and July 2020.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Customers table:
+--------------+-----------+-------------+
| customer_id  | name      | country     |
+--------------+-----------+-------------+
| 1            | Winston   | USA         |
| 2            | Jonathan  | Peru        |
| 3            | Moustafa  | Egypt       |
+--------------+-----------+-------------+
Product table:
+--------------+-------------+-------------+
| product_id   | description | price       |
+--------------+-------------+-------------+
| 10           | LC Phone    | 300         |
| 20           | LC T-Shirt  | 10          |
| 30           | LC Book     | 45          |
| 40           | LC Keychain | 2           |
+--------------+-------------+-------------+
Orders table:
+--------------+-------------+-------------+-------------+-----------+
| order_id     | customer_id | product_id  | order_date  | quantity  |
+--------------+-------------+-------------+-------------+-----------+
| 1            | 1           | 10          | 2020-06-10  | 1         |
| 2            | 1           | 20          | 2020-07-01  | 1         |
| 3            | 1           | 30          | 2020-07-08  | 2         |
| 4            | 2           | 10          | 2020-06-15  | 2         |
| 5            | 2           | 40          | 2020-07-01  | 10        |
| 6            | 3           | 20          | 2020-06-24  | 2         |
| 7            | 3           | 30          | 2020-06-25  | 2         |
| 9            | 3           | 30          | 2020-05-08  | 3         |
+--------------+-------------+-------------+-------------+-----------+
Output: 
+--------------+------------+
| customer_id  | name       |  
+--------------+------------+
| 1            | Winston    |
+--------------+------------+
Explanation: 
Winston spent $300 (300 * 1) in June and $100 ( 10 * 1 + 45 * 2) in July 2020.
Jonathan spent $600 (300 * 2) in June and $20 ( 2 * 10) in July 2020.
Moustafa spent $110 (10 * 2 + 45 * 2) in June and $0 in July 2020.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
DROP TABLE IF EXISTS PRODUCT;
DROP TABLE IF EXISTS CUSTOMERS;
GO
CREATE TABLE CUSTOMERS (
    CUSTOMER_ID INT,
    NAME VARCHAR(50),
    COUNTRY VARCHAR(50)
);
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT,
    DESCRIPTION VARCHAR(100),
    PRICE INT
);
GO
CREATE TABLE ORDERS (
    ORDER_ID INT,
    CUSTOMER_ID INT,
    PRODUCT_ID INT,
    ORDER_DATE DATE,
    QUANTITY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CUSTOMERS VALUES
(1, 'Winston', 'USA'),
(2, 'Jonathan', 'Peru'),
(3, 'Moustafa', 'Egypt');
GO
INSERT INTO PRODUCT VALUES
(10, 'LC Phone', 300),
(20, 'LC T-Shirt', 10),
(30, 'LC Book', 45),
(40, 'LC Keychain', 2);
GO
INSERT INTO ORDERS VALUES
(1, 1, 10, '2020-06-10', 1),
(2, 1, 20, '2020-07-01', 1),
(3, 1, 30, '2020-07-08', 2),
(4, 2, 10, '2020-06-15', 2),
(5, 2, 40, '2020-07-01', 10),
(6, 3, 20, '2020-06-24', 2),
(7, 3, 30, '2020-06-25', 2),
(9, 3, 30, '2020-05-08', 3);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CUSTOMERS ORDER BY CUSTOMER_ID;
SELECT * FROM PRODUCT ORDER BY PRODUCT_ID;
SELECT * FROM ORDERS ORDER BY ORDER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  C.CUSTOMER_ID, 
  C.NAME 
FROM 
  ORDERS AS O 
  JOIN PRODUCT AS P ON O.PRODUCT_ID = P.PRODUCT_ID 
  JOIN CUSTOMERS AS C ON O.CUSTOMER_ID = C.CUSTOMER_ID 
WHERE 
  YEAR(O.ORDER_DATE) = 2020 
GROUP BY 
  C.CUSTOMER_ID, 
  C.NAME 
HAVING 
  SUM(
    CASE WHEN MONTH(O.ORDER_DATE) = 6 THEN O.QUANTITY * P.PRICE ELSE 0 END
  ) >= 100 
  AND SUM(
    CASE WHEN MONTH(O.ORDER_DATE) = 7 THEN O.QUANTITY * P.PRICE ELSE 0 END
  ) >= 100;
```

# [1517. Find Users With Valid E-Mails](https://leetcode.com/problems/find-users-with-valid-e-mails/)
```
Table: Users
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| user_id       | int     |
| name          | varchar |
| mail          | varchar |
+---------------+---------+
user_id is the primary key (column with unique values) for this table.
This table contains information of the users signed up in a website. Some e-mails are invalid.

Write a solution to find the users who have valid emails.

A valid e-mail has a prefix name and a domain where:

The prefix name is a string that may contain letters (upper or lower case), digits, underscore '_', period '.', and/or dash '-'. The prefix name must start with a letter.
The domain must be exactly '@leetcode.com' in lowercase.
Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Users table:
+---------+-----------+-------------------------+
| user_id | name      | mail                    |
+---------+-----------+-------------------------+
| 1       | Winston   | winston@leetcode.com    |
| 2       | Jonathan  | jonathanisgreat         |
| 3       | Annabelle | bella-@leetcode.com     |
| 4       | Sally     | sally.come@leetcode.com |
| 5       | Marwan    | quarz#2020@leetcode.com |
| 6       | David     | david69@gmail.com       |
| 7       | Shapiro   | .shapo@leetcode.com     |
+---------+-----------+-------------------------+
Output: 
+---------+-----------+-------------------------+
| user_id | name      | mail                    |
+---------+-----------+-------------------------+
| 1       | Winston   | winston@leetcode.com    |
| 3       | Annabelle | bella-@leetcode.com     |
| 4       | Sally     | sally.come@leetcode.com |
+---------+-----------+-------------------------+
Explanation: 
The mail of user 2 does not have a domain.
The mail of user 5 has the # sign which is not allowed.
The mail of user 6 does not have the leetcode domain.
The mail of user 7 starts with a period.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    USER_ID INT,
    NAME VARCHAR(50),
    MAIL VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(1, 'Winston', 'winston@leetcode.com'),
(2, 'Jonathan', 'jonathanisgreat'),
(3, 'Annabelle', 'bella-@leetcode.com'),
(4, 'Sally', 'sally.come@leetcode.com'),
(5, 'Marwan', 'quarz#2020@leetcode.com'),
(6, 'David', 'david69@gmail.com'),
(7, 'Shapiro', '.shapo@leetcode.com');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
    *
FROM
    USERS
WHERE
    -- last 13 digits should be '@leetcode.com'
    RIGHT(MAIL,13) = '@leetcode.com' COLLATE Latin1_General_CS_AS
    -- before the '@leetcode.com', there should not be any digit which are not a-z , A-Z , 0-9 , - , . , _
    AND LEFT(MAIL, LEN(MAIL) - 13) NOT LIKE '%[^a-zA-Z0-9_.-]%'
    -- 1st digit should be any digit of a-z or A-Z
    AND LEFT(MAIL,1) LIKE '[a-zA-Z]%';
```

# [1527. Patients With a Condition](https://leetcode.com/problems/patients-with-a-condition/)
```
Table: Patients
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| patient_id   | int     |
| patient_name | varchar |
| conditions   | varchar |
+--------------+---------+
patient_id is the primary key (column with unique values) for this table.
'conditions' contains 0 or more code separated by spaces. 
This table contains information of the patients in the hospital.
 
Write a solution to find the patient_id, patient_name, and conditions of the patients who have Type I Diabetes. Type I Diabetes always starts with DIAB1 prefix.
Return the result table in any order.
The result format is in the following example.
Example 1:

Input: 
Patients table:
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
| 1          | Daniel       | YFEV COUGH   |
| 2          | Alice        |              |
| 3          | Bob          | DIAB100 MYOP |
| 4          | George       | ACNE DIAB100 |
| 5          | Alain        | DIAB201      |
+------------+--------------+--------------+
Output: 
+------------+--------------+--------------+
| patient_id | patient_name | conditions   |
+------------+--------------+--------------+
| 3          | Bob          | DIAB100 MYOP |
| 4          | George       | ACNE DIAB100 | 
+------------+--------------+--------------+
Explanation: Bob and George both have a condition that starts with DIAB1.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PATIENTS;
GO
CREATE TABLE PATIENTS (
    PATIENT_ID INT,
    PATIENT_NAME VARCHAR(50),
    CONDITIONS VARCHAR(255)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PATIENTS VALUES
(1, 'Daniel', 'YFEV COUGH'),
(2, 'Alice', ''),
(3, 'Bob', 'DIAB100 MYOP'),
(4, 'George', 'ACNE DIAB100'),
(5, 'Alain', 'DIAB201');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PATIENTS ORDER BY PATIENT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT *
FROM PATIENTS
WHERE
    CONDITIONS LIKE 'DIAB1%' OR
    CONDITIONS LIKE '% DIAB1%';
```

# [1543. Fix Product Name Format](https://leetcode.com/problems/fix-product-name-format/)
```
Table: Sales
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| sale_id      | int     |
| product_name | varchar |
| sale_date    | date    |
+--------------+---------+
sale_id is the column with unique values for this table.
Each row of this table contains the product name and the date it was sold.
Since table Sales was filled manually in the year 2000, product_name may contain leading and/or trailing white spaces, also they are case-insensitive.

Write a solution to report
- product_name in lowercase without leading or trailing white spaces.
- sale_date in the format ('YYYY-MM').
- total the number of times the product was sold in this month.
Return the result table ordered by product_name in ascending order. In case of a tie, order it by sale_date in ascending order.
The result format is in the following example.
Example 1:

Input: 
Sales table:
+---------+--------------+------------+
| sale_id | product_name | sale_date  |
+---------+--------------+------------+
| 1       | LCPHONE      | 2000-01-16 |
| 2       | LCPhone      | 2000-01-17 |
| 3       | LcPhOnE      | 2000-02-18 |
| 4       | LCKeyCHAiN   | 2000-02-19 |
| 5       | LCKeyChain   | 2000-02-28 |
| 6       | Matryoshka   | 2000-03-31 |
+---------+--------------+------------+
Output: 
+--------------+-----------+-------+
| product_name | sale_date | total |
+--------------+-----------+-------+
| lckeychain   | 2000-02   | 2     |
| lcphone      | 2000-01   | 2     |
| lcphone      | 2000-02   | 1     |
| matryoshka   | 2000-03   | 1     |
+--------------+-----------+-------+
Explanation: 
In January, 2 LcPhones were sold. Please note that the product names are not case sensitive and may contain spaces.
In February, 2 LCKeychains and 1 LCPhone were sold.
In March, one matryoshka was sold.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SALES;
GO
CREATE TABLE SALES (
    SALE_ID INT,
    PRODUCT_NAME VARCHAR(100),
    SALE_DATE DATE
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALES VALUES
(1, 'LCPHONE', '2000-01-16'),
(2, 'LCPhone', '2000-01-17'),
(3, 'LcPhOnE', '2000-02-18'),
(4, 'LCKeyCHAiN', '2000-02-19'),
(5, 'LCKeyChain', '2000-02-28'),
(6, 'Matryoshka', '2000-03-31');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALES ORDER BY SALE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH
    T AS (
        SELECT
            LOWER(TRIM(PRODUCT_NAME)) AS PRODUCT_NAME,
            FORMAT(SALE_DATE, 'yyyy-MM') AS SALE_DATE
        FROM SALES
    )
SELECT PRODUCT_NAME, SALE_DATE, COUNT(1) AS TOTAL
FROM T
GROUP BY PRODUCT_NAME, SALE_DATE
ORDER BY 1, 2;
```

# [1565. Unique Orders and Customers Per Month](https://leetcode.com/problems/unique-orders-and-customers-per-month/)
```
Table: Orders
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| order_id      | int     |
| order_date    | date    |
| customer_id   | int     |
| invoice       | int     |
+---------------+---------+
order_id is the column with unique values for this table.
This table contains information about the orders made by customer_id.

Write a solution to find the number of unique orders and the number of unique customers with invoices > $20 for each different month.

Return the result table sorted in any order.

The result format is in the following example.

Example 1:

Input: 
Orders table:
+----------+------------+-------------+------------+
| order_id | order_date | customer_id | invoice    |
+----------+------------+-------------+------------+
| 1        | 2020-09-15 | 1           | 30         |
| 2        | 2020-09-17 | 2           | 90         |
| 3        | 2020-10-06 | 3           | 20         |
| 4        | 2020-10-20 | 3           | 21         |
| 5        | 2020-11-10 | 1           | 10         |
| 6        | 2020-11-21 | 2           | 15         |
| 7        | 2020-12-01 | 4           | 55         |
| 8        | 2020-12-03 | 4           | 77         |
| 9        | 2021-01-07 | 3           | 31         |
| 10       | 2021-01-15 | 2           | 20         |
+----------+------------+-------------+------------+
Output: 
+---------+-------------+----------------+
| month   | order_count | customer_count |
+---------+-------------+----------------+
| 2020-09 | 2           | 2              |
| 2020-10 | 1           | 1              |
| 2020-12 | 2           | 1              |
| 2021-01 | 1           | 1              |
+---------+-------------+----------------+
Explanation: 
In September 2020 we have two orders from 2 different customers with invoices > $20.
In October 2020 we have two orders from 1 customer, and only one of the two orders has invoice > $20.
In November 2020 we have two orders from 2 different customers but invoices < $20, so we don't include that month.
In December 2020 we have two orders from 1 customer both with invoices > $20.
In January 2021 we have two orders from 2 different customers, but only one of them with invoice > $20.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
GO
CREATE TABLE ORDERS (
    ORDER_ID INT,
    ORDER_DATE DATE,
    CUSTOMER_ID INT,
    INVOICE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ORDERS VALUES
(1, '2020-09-15', 1, 30),
(2, '2020-09-17', 2, 90),
(3, '2020-10-06', 3, 20),
(4, '2020-10-20', 3, 21),
(5, '2020-11-10', 1, 10),
(6, '2020-11-21', 2, 15),
(7, '2020-12-01', 4, 55),
(8, '2020-12-03', 4, 77),
(9, '2021-01-07', 3, 31),
(10, '2021-01-15', 2, 20);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ORDERS ORDER BY ORDER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    FORMAT(ORDER_DATE, 'yyyy-MM') AS MONTH,
    COUNT(DISTINCT ORDER_ID) AS ORDER_COUNT,
    COUNT(DISTINCT CUSTOMER_ID) AS CUSTOMER_COUNT
FROM
    ORDERS
WHERE
    INVOICE > 20
GROUP BY
    FORMAT(ORDER_DATE, 'yyyy-MM')
ORDER BY
    MONTH;
```

# [1571. Warehouse Manager](https://leetcode.com/problems/warehouse-manager/)
```
Table: Warehouse
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| name         | varchar |
| product_id   | int     |
| units        | int     |
+--------------+---------+
(name, product_id) is the primary key (combination of columns with unique values) for this table.
Each row of this table contains the information of the products in each warehouse.

Table: Products
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| product_id    | int     |
| product_name  | varchar |
| Width         | int     |
| Length        | int     |
| Height        | int     |
+---------------+---------+
product_id is the primary key (column with unique values) for this table.
Each row of this table contains information about the product dimensions (Width, Lenght, and Height) in feets of each product.

Write a solution to report the number of cubic feet of volume the inventory occupies in each warehouse.

Return the result table in any order.

The query result format is in the following example.

Example 1:

Input: 
Warehouse table:
+------------+--------------+-------------+
| name       | product_id   | units       |
+------------+--------------+-------------+
| LCHouse1   | 1            | 1           |
| LCHouse1   | 2            | 10          |
| LCHouse1   | 3            | 5           |
| LCHouse2   | 1            | 2           |
| LCHouse2   | 2            | 2           |
| LCHouse3   | 4            | 1           |
+------------+--------------+-------------+
Products table:
+------------+--------------+------------+----------+-----------+
| product_id | product_name | Width      | Length   | Height    |
+------------+--------------+------------+----------+-----------+
| 1          | LC-TV        | 5          | 50       | 40        |
| 2          | LC-KeyChain  | 5          | 5        | 5         |
| 3          | LC-Phone     | 2          | 10       | 10        |
| 4          | LC-T-Shirt   | 4          | 10       | 20        |
+------------+--------------+------------+----------+-----------+
Output: 
+----------------+------------+
| warehouse_name | volume     | 
+----------------+------------+
| LCHouse1       | 12250      | 
| LCHouse2       | 20250      |
| LCHouse3       | 800        |
+----------------+------------+
Explanation: 
Volume of product_id = 1 (LC-TV), 5x50x40 = 10000
Volume of product_id = 2 (LC-KeyChain), 5x5x5 = 125 
Volume of product_id = 3 (LC-Phone), 2x10x10 = 200
Volume of product_id = 4 (LC-T-Shirt), 4x10x20 = 800
LCHouse1: 1 unit of LC-TV + 10 units of LC-KeyChain + 5 units of LC-Phone.
          Total volume: 1*10000 + 10*125  + 5*200 = 12250 cubic feet
LCHouse2: 2 units of LC-TV + 2 units of LC-KeyChain.
          Total volume: 2*10000 + 2*125 = 20250 cubic feet
LCHouse3: 1 unit of LC-T-Shirt.
          Total volume: 1*800 = 800 cubic feet.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS WAREHOUSE;
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE WAREHOUSE (
    NAME VARCHAR(50),
    PRODUCT_ID INT,
    UNITS INT
);
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    PRODUCT_NAME VARCHAR(50),
    WIDTH INT,
    LENGTH INT,
    HEIGHT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO WAREHOUSE VALUES
('LCHouse1', 1, 1),
('LCHouse1', 2, 10),
('LCHouse1', 3, 5),
('LCHouse2', 1, 2),
('LCHouse2', 2, 2),
('LCHouse3', 4, 1);
GO
INSERT INTO PRODUCTS VALUES
(1, 'LC-TV', 5, 50, 40),
(2, 'LC-KeyChain', 5, 5, 5),
(3, 'LC-Phone', 2, 10, 10),
(4, 'LC-T-Shirt', 4, 10, 20);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM WAREHOUSE ORDER BY NAME, PRODUCT_ID;
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    W.NAME AS WAREHOUSE_NAME,
    SUM(W.UNITS * P.WIDTH * P.LENGTH * P.HEIGHT) AS VOLUME
FROM
    WAREHOUSE W
JOIN
    PRODUCTS P ON W.PRODUCT_ID = P.PRODUCT_ID
GROUP BY
    W.NAME;
```

# [1581. Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/)
```
Table: Visits
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| visit_id    | int     |
| customer_id | int     |
+-------------+---------+
visit_id is the column with unique values for this table.
This table contains information about the customers who visited the mall.

Table: Transactions
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| transaction_id | int     |
| visit_id       | int     |
| amount         | int     |
+----------------+---------+
transaction_id is column with unique values for this table.
This table contains information about the transactions made during the visit_id.

Write a solution to find the IDs of the users who visited without making any transactions and the number of times they made these types of visits.

Return the result table sorted in any order.

The result format is in the following example.

Example 1:

Input: 
Visits
+----------+-------------+
| visit_id | customer_id |
+----------+-------------+
| 1        | 23          |
| 2        | 9           |
| 4        | 30          |
| 5        | 54          |
| 6        | 96          |
| 7        | 54          |
| 8        | 54          |
+----------+-------------+
Transactions
+----------------+----------+--------+
| transaction_id | visit_id | amount |
+----------------+----------+--------+
| 2              | 5        | 310    |
| 3              | 5        | 300    |
| 9              | 5        | 200    |
| 12             | 1        | 910    |
| 13             | 2        | 970    |
+----------------+----------+--------+
Output: 
+-------------+----------------+
| customer_id | count_no_trans |
+-------------+----------------+
| 54          | 2              |
| 30          | 1              |
| 96          | 1              |
+-------------+----------------+
Explanation: 
Customer with id = 23 visited the mall once and made one transaction during the visit with id = 12.
Customer with id = 9 visited the mall once and made one transaction during the visit with id = 13.
Customer with id = 30 visited the mall once and did not make any transactions.
Customer with id = 54 visited the mall three times. During 2 visits they did not make any transactions, and during one visit they made 3 transactions.
Customer with id = 96 visited the mall once and did not make any transactions.
As we can see, users with IDs 30 and 96 visited the mall one time without making any transactions. Also, user 54 visited the mall twice and did not make any transactions.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS TRANSACTIONS;
DROP TABLE IF EXISTS VISITS;
GO
CREATE TABLE VISITS (
    VISIT_ID INT,
    CUSTOMER_ID INT
);
GO
CREATE TABLE TRANSACTIONS (
    TRANSACTION_ID INT,
    VISIT_ID INT,
    AMOUNT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO VISITS VALUES
(1, 23),
(2, 9),
(4, 30),
(5, 54),
(6, 96),
(7, 54),
(8, 54);
GO
INSERT INTO TRANSACTIONS VALUES
(2, 5, 310),
(3, 5, 300),
(9, 5, 200),
(12, 1, 910),
(13, 2, 970);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM VISITS ORDER BY VISIT_ID;
SELECT * FROM TRANSACTIONS ORDER BY TRANSACTION_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    V.CUSTOMER_ID,
    COUNT(V.VISIT_ID) AS COUNT_NO_TRANS
FROM
    VISITS V
LEFT JOIN
    TRANSACTIONS T ON V.VISIT_ID = T.VISIT_ID
WHERE
    T.VISIT_ID IS NULL
GROUP BY
    V.CUSTOMER_ID;
```

# [1587. Bank Account Summary II](https://leetcode.com/problems/bank-account-summary-ii/)
```
Table: Users
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| account      | int     |
| name         | varchar |
+--------------+---------+
account is the primary key (column with unique values) for this table.
Each row of this table contains the account number of each user in the bank.
There will be no two users having the same name in the table.

Table: Transactions
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| trans_id      | int     |
| account       | int     |
| amount        | int     |
| transacted_on | date    |
+---------------+---------+
trans_id is the primary key (column with unique values) for this table.
Each row of this table contains all changes made to all accounts.
amount is positive if the user received money and negative if they transferred money.
All accounts start with a balance of 0.
 
Write a solution to report the name and balance of users with a balance higher than 10000. The balance of an account is equal to the sum of the amounts of all transactions involving that account.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Users table:
+------------+--------------+
| account    | name         |
+------------+--------------+
| 900001     | Alice        |
| 900002     | Bob          |
| 900003     | Charlie      |
+------------+--------------+
Transactions table:
+------------+------------+------------+---------------+
| trans_id   | account    | amount     | transacted_on |
+------------+------------+------------+---------------+
| 1          | 900001     | 7000       |  2020-08-01   |
| 2          | 900001     | 7000       |  2020-09-01   |
| 3          | 900001     | -3000      |  2020-09-02   |
| 4          | 900002     | 1000       |  2020-09-12   |
| 5          | 900003     | 6000       |  2020-08-07   |
| 6          | 900003     | 6000       |  2020-09-07   |
| 7          | 900003     | -4000      |  2020-09-11   |
+------------+------------+------------+---------------+
Output: 
+------------+------------+
| name       | balance    |
+------------+------------+
| Alice      | 11000      |
+------------+------------+
Explanation: 
Alice's balance is (7000 + 7000 - 3000) = 11000.
Bob's balance is 1000.
Charlie's balance is (6000 + 6000 - 4000) = 8000.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS TRANSACTIONS;
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    ACCOUNT INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE TRANSACTIONS (
    TRANS_ID INT,
    ACCOUNT INT,
    AMOUNT INT,
    TRANSACTED_ON DATE
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(900001, 'Alice'),
(900002, 'Bob'),
(900003, 'Charlie');
GO
INSERT INTO TRANSACTIONS VALUES
(1, 900001, 7000, '2020-08-01'),
(2, 900001, 7000, '2020-09-01'),
(3, 900001, -3000, '2020-09-02'),
(4, 900002, 1000, '2020-09-12'),
(5, 900003, 6000, '2020-08-07'),
(6, 900003, 6000, '2020-09-07'),
(7, 900003, -4000, '2020-09-11');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY ACCOUNT;
SELECT * FROM TRANSACTIONS ORDER BY TRANS_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    U.NAME,
    SUM(T.AMOUNT) AS BALANCE
FROM
    USERS U
JOIN
    TRANSACTIONS T ON U.ACCOUNT = T.ACCOUNT
GROUP BY
    U.NAME
HAVING
    SUM(T.AMOUNT) > 10000;
```

# [1607. Sellers With No Sales](https://leetcode.com/problems/sellers-with-no-sales/)
```
Table: Customer
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| customer_id   | int     |
| customer_name | varchar |
+---------------+---------+
customer_id is the column with unique values for this table.
Each row of this table contains the information of each customer in the WebStore.

Table: Orders
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| order_id      | int     |
| sale_date     | date    |
| order_cost    | int     |
| customer_id   | int     |
| seller_id     | int     |
+---------------+---------+
order_id is the column with unique values for this table.
Each row of this table contains all orders made in the webstore.
sale_date is the date when the transaction was made between the customer (customer_id) and the seller (seller_id).

Table: Seller
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| seller_id     | int     |
| seller_name   | varchar |
+---------------+---------+
seller_id is the column with unique values for this table.
Each row of this table contains the information of each seller.

Write a solution to report the names of all sellers who did not make any sales in 2020.

Return the result table ordered by seller_name in ascending order.

The result format is in the following example.

Example 1:

Input: 
Customer table:
+--------------+---------------+
| customer_id  | customer_name |
+--------------+---------------+
| 101          | Alice         |
| 102          | Bob           |
| 103          | Charlie       |
+--------------+---------------+
Orders table:
+-------------+------------+--------------+-------------+-------------+
| order_id    | sale_date  | order_cost   | customer_id | seller_id   |
+-------------+------------+--------------+-------------+-------------+
| 1           | 2020-03-01 | 1500         | 101         | 1           |
| 2           | 2020-05-25 | 2400         | 102         | 2           |
| 3           | 2019-05-25 | 800          | 101         | 3           |
| 4           | 2020-09-13 | 1000         | 103         | 2           |
| 5           | 2019-02-11 | 700          | 101         | 2           |
+-------------+------------+--------------+-------------+-------------+
Seller table:
+-------------+-------------+
| seller_id   | seller_name |
+-------------+-------------+
| 1           | Daniel      |
| 2           | Elizabeth   |
| 3           | Frank       |
+-------------+-------------+
Output: 
+-------------+
| seller_name |
+-------------+
| Frank       |
+-------------+
Explanation: 
Daniel made 1 sale in March 2020.
Elizabeth made 2 sales in 2020 and 1 sale in 2019.
Frank made 1 sale in 2019 but no sales in 2020.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
DROP TABLE IF EXISTS SELLER;
DROP TABLE IF EXISTS CUSTOMER;
GO
CREATE TABLE CUSTOMER (
    CUSTOMER_ID INT,
    CUSTOMER_NAME VARCHAR(50)
);
GO
CREATE TABLE SELLER (
    SELLER_ID INT,
    SELLER_NAME VARCHAR(50)
);
GO
CREATE TABLE ORDERS (
    ORDER_ID INT,
    SALE_DATE DATE,
    ORDER_COST INT,
    CUSTOMER_ID INT,
    SELLER_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CUSTOMER VALUES
(101, 'Alice'),
(102, 'Bob'),
(103, 'Charlie');
GO
INSERT INTO SELLER VALUES
(1, 'Daniel'),
(2, 'Elizabeth'),
(3, 'Frank');
GO
INSERT INTO ORDERS VALUES
(1, '2020-03-01', 1500, 101, 1),
(2, '2020-05-25', 2400, 102, 2),
(3, '2019-05-25', 800, 101, 3),
(4, '2020-09-13', 1000, 103, 2),
(5, '2019-02-11', 700, 101, 2);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CUSTOMER ORDER BY CUSTOMER_ID;
SELECT * FROM SELLER ORDER BY SELLER_ID;
SELECT * FROM ORDERS ORDER BY ORDER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    S.SELLER_NAME
FROM
    SELLER S
LEFT JOIN
    ORDERS O ON S.SELLER_ID = O.SELLER_ID AND YEAR(O.SALE_DATE) = 2020
WHERE
    O.ORDER_ID IS NULL;
```

# [1623. All Valid Triplets That Can Represent a Country](https://leetcode.com/problems/all-valid-triplets-that-can-represent-a-country/)
```
Table: SchoolA
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| student_id    | int     |
| student_name  | varchar |
+---------------+---------+
student_id is the primary key for this table.
Each row of this table contains the name and the id of a student in school A.
All student_name are distinct.
 
Table: SchoolB
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| student_id    | int     |
| student_name  | varchar |
+---------------+---------+
student_id is the primary key for this table.
Each row of this table contains the name and the id of a student in school B.
All student_name are distinct.
 
Table: SchoolC
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| student_id    | int     |
| student_name  | varchar |
+---------------+---------+
student_id is the primary key for this table.
Each row of this table contains the name and the id of a student in school C.
All student_name are distinct.

There is a country with three schools, where each student is enrolled in exactly one school. The country is joining a competition and wants to select one student from each school to represent the country such that:
member_A is selected from SchoolA,
member_B is selected from SchoolB,
member_C is selected from SchoolC, and
The selected students' names and IDs are pairwise distinct (i.e. no two students share the same name, and no two students share the same ID).

Write an SQL query to find all the possible triplets representing the country under the given constraints.
Return the result table in any order.
The query result format is in the following example.

SchoolA table:
+------------+--------------+
| student_id | student_name |
+------------+--------------+
| 1          | Alice        |
| 2          | Bob          |
+------------+--------------+
SchoolB table:
+------------+--------------+
| student_id | student_name |
+------------+--------------+
| 3          | Tom          |
+------------+--------------+
SchoolC table:
+------------+--------------+
| student_id | student_name |
+------------+--------------+
| 3          | Tom          |
| 2          | Jerry        |
| 10         | Alice        |
+------------+--------------+
Result table:
+----------+----------+----------+
| member_A | member_B | member_C |
+----------+----------+----------+
| Alice    | Tom      | Jerry    |
| Bob      | Tom      | Alice    |
+----------+----------+----------+
Let us see all the possible triplets.
- (Alice, Tom, Tom) --> Rejected because member_B and member_C have the same name and the same ID.
- (Alice, Tom, Jerry) --> Valid triplet.
- (Alice, Tom, Alice) --> Rejected because member_A and member_C have the same name.
- (Bob, Tom, Tom) --> Rejected because member_B and member_C have the same name and the same ID.
- (Bob, Tom, Jerry) --> Rejected because member_A and member_C have the same ID.
- (Bob, Tom, Alice) --> Valid triplet.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS SCHOOLA;
DROP TABLE IF EXISTS SCHOOLB;
DROP TABLE IF EXISTS SCHOOLC;
GO
CREATE TABLE SCHOOLA (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(50)
);
GO
CREATE TABLE SCHOOLB (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(50)
);
GO
CREATE TABLE SCHOOLC (
    STUDENT_ID INT,
    STUDENT_NAME VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SCHOOLA VALUES
(1, 'Alice'),
(2, 'Bob');
GO
INSERT INTO SCHOOLB VALUES
(3, 'Tom');
GO
INSERT INTO SCHOOLC VALUES
(3, 'Tom'),
(2, 'Jerry'),
(10, 'Alice');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SCHOOLA ORDER BY STUDENT_ID;
SELECT * FROM SCHOOLB ORDER BY STUDENT_ID;
SELECT * FROM SCHOOLC ORDER BY STUDENT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    SA.STUDENT_NAME AS MEMBER_A,
    SB.STUDENT_NAME AS MEMBER_B,
    SC.STUDENT_NAME AS MEMBER_C
FROM
    SCHOOLA SA
CROSS JOIN
    SCHOOLB SB
CROSS JOIN
    SCHOOLC SC
WHERE
    SA.STUDENT_NAME != SB.STUDENT_NAME
    AND SA.STUDENT_NAME != SC.STUDENT_NAME
    AND SB.STUDENT_NAME != SC.STUDENT_NAME
    AND SA.STUDENT_ID != SB.STUDENT_ID
    AND SA.STUDENT_ID != SC.STUDENT_ID
    AND SB.STUDENT_ID != SC.STUDENT_ID;
--------------------------------
SELECT
    S1.STUDENT_NAME AS MEMBER_A,
    S2.STUDENT_NAME AS MEMBER_B,
    S3.STUDENT_NAME AS MEMBER_C
FROM
    SCHOOLA S1
JOIN
    SCHOOLB S2 ON S1.STUDENT_NAME != S2.STUDENT_NAME AND S1.STUDENT_ID != S2.STUDENT_ID
JOIN
    SCHOOLC S3 ON S2.STUDENT_NAME != S3.STUDENT_NAME AND S1.STUDENT_NAME != S3.STUDENT_NAME AND S1.STUDENT_ID != S3.STUDENT_ID AND S2.STUDENT_ID != S3.STUDENT_ID
```

# [1633. Percentage of Users Attended a Contest](https://leetcode.com/problems/percentage-of-users-attended-a-contest/)
```
Table: Users
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| user_id     | int     |
| user_name   | varchar |
+-------------+---------+
user_id is the primary key (column with unique values) for this table.
Each row of this table contains the name and the id of a user.
 
Table: Register
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| contest_id  | int     |
| user_id     | int     |
+-------------+---------+
(contest_id, user_id) is the primary key (combination of columns with unique values) for this table.
Each row of this table contains the id of a user and the contest they registered into.
 
Write a solution to find the percentage of the users registered in each contest rounded to two decimals.

Return the result table ordered by percentage in descending order. In case of a tie, order it by contest_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Users table:
+---------+-----------+
| user_id | user_name |
+---------+-----------+
| 6       | Alice     |
| 2       | Bob       |
| 7       | Alex      |
+---------+-----------+
Register table:
+------------+---------+
| contest_id | user_id |
+------------+---------+
| 215        | 6       |
| 209        | 2       |
| 208        | 2       |
| 210        | 6       |
| 208        | 6       |
| 209        | 7       |
| 209        | 6       |
| 215        | 7       |
| 208        | 7       |
| 210        | 2       |
| 207        | 2       |
| 210        | 7       |
+------------+---------+
Output: 
+------------+------------+
| contest_id | percentage |
+------------+------------+
| 208        | 100.0      |
| 209        | 100.0      |
| 210        | 100.0      |
| 215        | 66.67      |
| 207        | 33.33      |
+------------+------------+
Explanation: 
All the users registered in contests 208, 209, and 210. The percentage is 100% and we sort them in the answer table by contest_id in ascending order.
Alice and Alex registered in contest 215 and the percentage is ((2/3) * 100) = 66.67%
Bob registered in contest 207 and the percentage is ((1/3) * 100) = 33.33%
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS REGISTER;
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    USER_ID INT,
    USER_NAME VARCHAR(50)
);
GO
CREATE TABLE REGISTER (
    CONTEST_ID INT,
    USER_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(6, 'Alice'),
(2, 'Bob'),
(7, 'Alex');
GO
INSERT INTO REGISTER VALUES
(215, 6),
(209, 2),
(208, 2),
(210, 6),
(208, 6),
(209, 7),
(209, 6),
(215, 7),
(208, 7),
(210, 2),
(207, 2),
(210, 7);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY USER_ID;
SELECT * FROM REGISTER ORDER BY CONTEST_ID, USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    CONTEST_ID,
    ROUND(COUNT(USER_ID) * 100.0 / (SELECT COUNT(*) FROM USERS), 2) AS PERCENTAGE
FROM
    REGISTER
GROUP BY
    CONTEST_ID
ORDER BY
    PERCENTAGE DESC, CONTEST_ID;
```

# [1661. Average Time of Process per Machine](https://leetcode.com/problems/average-time-of-process-per-machine/)
```
Table: Activity
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| machine_id     | int     |
| process_id     | int     |
| activity_type  | enum    |
| timestamp      | float   |
+----------------+---------+
The table shows the user activities for a factory website.
(machine_id, process_id, activity_type) is the primary key (combination of columns with unique values) of this table.
machine_id is the ID of a machine.
process_id is the ID of a process running on the machine with ID machine_id.
activity_type is an ENUM (category) of type ('start', 'end').
timestamp is a float representing the current time in seconds.
'start' means the machine starts the process at the given timestamp and 'end' means the machine ends the process at the given timestamp.
The `start` timestamp will always be less than or equal to the `end` timestamp for every `(machine_id, process_id)` pair.
It is guaranteed that each (machine_id, process_id) pair has a 'start' and 'end' timestamp.
 
There is a factory website that has several machines, each running one or more processes. Write a solution to find the average time each machine takes to complete a process.

The time to complete a process is the 'end' timestamp minus the 'start' timestamp. The average time is calculated by the total time to complete every process on the machine divided by the number of processes that were run on that machine.

The resulting table should have the machine_id along with the average time as processing_time, which should be rounded to 3 decimal places.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Activity table:
+------------+------------+---------------+-----------+
| machine_id | process_id | activity_type | timestamp |
+------------+------------+---------------+-----------+
| 0          | 0          | start         | 0.712     |
| 0          | 0          | end           | 1.520     |
| 0          | 1          | start         | 3.140     |
| 0          | 1          | end           | 4.120     |
| 1          | 0          | start         | 0.550     |
| 1          | 0          | end           | 1.550     |
| 1          | 1          | start         | 0.430     |
| 1          | 1          | end           | 1.420     |
| 2          | 0          | start         | 4.100     |
| 2          | 0          | end           | 4.512     |
| 2          | 1          | start         | 2.500     |
| 2          | 1          | end           | 5.000     |
+------------+------------+---------------+-----------+
Output: 
+------------+-----------------+
| machine_id | processing_time |
+------------+-----------------+
| 0          | 0.894           |
| 1          | 0.995           |
| 2          | 1.456           |
+------------+-----------------+
Explanation: 
There are 3 machines running 2 processes each.
Machine 0's average time is ((1.520 - 0.712) + (4.120 - 3.140)) / 2 = 0.894
Machine 1's average time is ((1.550 - 0.550) + (1.420 - 0.430)) / 2 = 0.995
Machine 2's average time is ((4.512 - 4.100) + (5.000 - 2.500)) / 2 = 1.456
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITY;
GO
CREATE TABLE ACTIVITY (
    MACHINE_ID INT,
    PROCESS_ID INT,
    ACTIVITY_TYPE VARCHAR(10),
    TIMESTAMP DECIMAL(10,3)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITY VALUES
(0, 0, 'start', 0.712),
(0, 0, 'end',   1.520),
(0, 1, 'start', 3.140),
(0, 1, 'end',   4.120),
(1, 0, 'start', 0.550),
(1, 0, 'end',   1.550),
(1, 1, 'start', 0.430),
(1, 1, 'end',   1.420),
(2, 0, 'start', 4.100),
(2, 0, 'end',   4.512),
(2, 1, 'start', 2.500),
(2, 1, 'end',   5.000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITY
ORDER BY MACHINE_ID, PROCESS_ID, TIMESTAMP;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    A1.MACHINE_ID,
    ROUND(AVG(CAST(A2.TIMESTAMP AS DECIMAL(10, 3)) - CAST(A1.TIMESTAMP AS DECIMAL(10, 3))), 3) AS PROCESSING_TIME
FROM
    ACTIVITY A1
JOIN
    ACTIVITY A2 ON A1.MACHINE_ID = A2.MACHINE_ID
    AND A1.PROCESS_ID = A2.PROCESS_ID
    AND A1.ACTIVITY_TYPE = 'START'
    AND A2.ACTIVITY_TYPE = 'END'
GROUP BY
    A1.MACHINE_ID;
```

# [1667. Fix Names in a Table](https://leetcode.com/problems/fix-names-in-a-table/)
```
Table: Users
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| user_id        | int     |
| name           | varchar |
+----------------+---------+
user_id is the primary key (column with unique values) for this table.
This table contains the ID and the name of the user. The name consists of only lowercase and uppercase characters.
 
Write a solution to fix the names so that only the first character is uppercase and the rest are lowercase.

Return the result table ordered by user_id.

The result format is in the following example. 

Example 1:

Input: 
Users table:
+---------+-------+
| user_id | name  |
+---------+-------+
| 1       | aLice |
| 2       | bOB   |
+---------+-------+
Output: 
+---------+-------+
| user_id | name  |
+---------+-------+
| 1       | Alice |
| 2       | Bob   |
+---------+-------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    USER_ID INT,
    NAME VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(1, 'aLice'),
(2, 'bOB');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    USER_ID,
    UPPER(LEFT(NAME, 1)) + LOWER(SUBSTRING(NAME, 2, LEN(NAME))) AS NAME
FROM
    USERS
ORDER BY
    USER_ID;
```

# [1677. Products Worth Over Invoices](https://leetcode.com/problems/products-worth-over-invoices/)
```
Table: Product

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| name        | varchar |
+-------------+---------+
product_id is the column with unique values for this table.
This table contains the ID and the name of the product. The name consists of only lowercase English letters. No two products have the same name.

Table: Invoice
+-------------+------+
| Column Name | Type |
+-------------+------+
| invoice_id  | int  |
| product_id  | int  |
| rest        | int  |
| paid        | int  |
| canceled    | int  |
| refunded    | int  |
+-------------+------+
invoice_id is the column with unique values for this table and the id of this invoice.
product_id is the id of the product for this invoice.
rest is the amount left to pay for this invoice.
paid is the amount paid for this invoice.
canceled is the amount canceled for this invoice.
refunded is the amount refunded for this invoice.

Write a solution that will, for all products, return each product name with the total amount due, paid, canceled, and refunded across all invoices.

Return the result table ordered by product_name.

The result format is in the following example.

Example 1:

Input: 
Product table:
+------------+-------+
| product_id | name  |
+------------+-------+
| 0          | ham   |
| 1          | bacon |
+------------+-------+
Invoice table:
+------------+------------+------+------+----------+----------+
| invoice_id | product_id | rest | paid | canceled | refunded |
+------------+------------+------+------+----------+----------+
| 23         | 0          | 2    | 0    | 5        | 0        |
| 12         | 0          | 0    | 4    | 0        | 3        |
| 1          | 1          | 1    | 1    | 0        | 1        |
| 2          | 1          | 1    | 0    | 1        | 1        |
| 3          | 1          | 0    | 1    | 1        | 1        |
| 4          | 1          | 1    | 1    | 1        | 0        |
+------------+------------+------+------+----------+----------+
Output: 
+-------+------+------+----------+----------+
| name  | rest | paid | canceled | refunded |
+-------+------+------+----------+----------+
| bacon | 3    | 3    | 3        | 3        |
| ham   | 2    | 4    | 5        | 3        |
+-------+------+------+----------+----------+
Explanation: 
- The amount of money left to pay for bacon is 1 + 1 + 0 + 1 = 3
- The amount of money paid for bacon is 1 + 0 + 1 + 1 = 3
- The amount of money canceled for bacon is 0 + 1 + 1 + 1 = 3
- The amount of money refunded for bacon is 1 + 1 + 1 + 0 = 3
- The amount of money left to pay for ham is 2 + 0 = 2
- The amount of money paid for ham is 0 + 4 = 4
- The amount of money canceled for ham is 5 + 0 = 5
- The amount of money refunded for ham is 0 + 3 = 3
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS INVOICE;
DROP TABLE IF EXISTS PRODUCT;
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE INVOICE (
    INVOICE_ID INT,
    PRODUCT_ID INT,
    REST INT,
    PAID INT,
    CANCELED INT,
    REFUNDED INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCT VALUES
(0, 'ham'),
(1, 'bacon');
GO
INSERT INTO INVOICE VALUES
(23, 0, 2, 0, 5, 0),
(12, 0, 0, 4, 0, 3),
(1, 1, 1, 1, 0, 1),
(2, 1, 1, 0, 1, 1),
(3, 1, 0, 1, 1, 1),
(4, 1, 1, 1, 1, 0);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCT ORDER BY PRODUCT_ID;
SELECT * FROM INVOICE ORDER BY INVOICE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  P.NAME,
  ISNULL(SUM(I.REST), 0) AS REST,
  ISNULL(SUM(I.PAID), 0) AS PAID,
  ISNULL(SUM(I.CANCELED), 0) AS CANCELED,
  ISNULL(SUM(I.REFUNDED), 0) AS REFUNDED
FROM PRODUCT P
LEFT JOIN INVOICE I
ON I.PRODUCT_ID = P.PRODUCT_ID
GROUP BY P.NAME
ORDER BY 1;
```

# [1683. Invalid Tweets](https://leetcode.com/problems/invalid-tweets/)
```
Table: Tweets
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| tweet_id       | int     |
| content        | varchar |
+----------------+---------+
tweet_id is the primary key (column with unique values) for this table.
content consists of alphanumeric characters, '!', or ' ' and no other special characters.
This table contains all the tweets in a social media app.
 
Write a solution to find the IDs of the invalid tweets. The tweet is invalid if the number of characters used in the content of the tweet is strictly greater than 15.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Tweets table:
+----------+-----------------------------------+
| tweet_id | content                           |
+----------+-----------------------------------+
| 1        | Let us Code                       |
| 2        | More than fifteen chars are here! |
+----------+-----------------------------------+
Output: 
+----------+
| tweet_id |
+----------+
| 2        |
+----------+
Explanation: 
Tweet 1 has length = 11. It is a valid tweet.
Tweet 2 has length = 33. It is an invalid tweet.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TWEETS;
GO
CREATE TABLE TWEETS (
    TWEET_ID INT,
    CONTENT VARCHAR(255)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TWEETS VALUES
(1, 'Let us Code'),
(2, 'More than fifteen chars are here!');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TWEETS ORDER BY TWEET_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    TWEET_ID
FROM
    TWEETS
WHERE
    LEN(CONTENT) > 15;
```

# [1693. Daily Leads and Partners](https://leetcode.com/problems/daily-leads-and-partners/)
```
Table: DailySales
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| date_id     | date    |
| make_name   | varchar |
| lead_id     | int     |
| partner_id  | int     |
+-------------+---------+
There is no primary key (column with unique values) for this table. It may contain duplicates.
This table contains the date and the name of the product sold and the IDs of the lead and partner it was sold to.
The name consists of only lowercase English letters.
 
For each date_id and make_name, find the number of distinct lead_id's and distinct partner_id's.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
DailySales table:
+-----------+-----------+---------+------------+
| date_id   | make_name | lead_id | partner_id |
+-----------+-----------+---------+------------+
| 2020-12-8 | toyota    | 0       | 1          |
| 2020-12-8 | toyota    | 1       | 0          |
| 2020-12-8 | toyota    | 1       | 2          |
| 2020-12-7 | toyota    | 0       | 2          |
| 2020-12-7 | toyota    | 0       | 1          |
| 2020-12-8 | honda     | 1       | 2          |
| 2020-12-8 | honda     | 2       | 1          |
| 2020-12-7 | honda     | 0       | 1          |
| 2020-12-7 | honda     | 1       | 2          |
| 2020-12-7 | honda     | 2       | 1          |
+-----------+-----------+---------+------------+
Output: 
+-----------+-----------+--------------+-----------------+
| date_id   | make_name | unique_leads | unique_partners |
+-----------+-----------+--------------+-----------------+
| 2020-12-8 | toyota    | 2            | 3               |
| 2020-12-7 | toyota    | 1            | 2               |
| 2020-12-8 | honda     | 2            | 2               |
| 2020-12-7 | honda     | 3            | 2               |
+-----------+-----------+--------------+-----------------+
Explanation: 
For 2020-12-8, toyota gets leads = [0, 1] and partners = [0, 1, 2] while honda gets leads = [1, 2] and partners = [1, 2].
For 2020-12-7, toyota gets leads = [0] and partners = [1, 2] while honda gets leads = [0, 1, 2] and partners = [1, 2].
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS DAILYSALES;
GO
CREATE TABLE DAILYSALES (
    DATE_ID DATE,
    MAKE_NAME VARCHAR(50),
    LEAD_ID INT,
    PARTNER_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO DAILYSALES VALUES
('2020-12-08', 'toyota', 0, 1),
('2020-12-08', 'toyota', 1, 0),
('2020-12-08', 'toyota', 1, 2),
('2020-12-07', 'toyota', 0, 2),
('2020-12-07', 'toyota', 0, 1),
('2020-12-08', 'honda', 1, 2),
('2020-12-08', 'honda', 2, 1),
('2020-12-07', 'honda', 0, 1),
('2020-12-07', 'honda', 1, 2),
('2020-12-07', 'honda', 2, 1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM DAILYSALES ORDER BY DATE_ID, MAKE_NAME, LEAD_ID, PARTNER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    DATE_ID,
    MAKE_NAME,
    COUNT(DISTINCT LEAD_ID) AS UNIQUE_LEADS,
    COUNT(DISTINCT PARTNER_ID) AS UNIQUE_PARTNERS
FROM
    DAILYSALES
GROUP BY
    DATE_ID,
    MAKE_NAME;
```

# [1729. Find Followers Count](https://leetcode.com/problems/find-followers-count/)
```
Table: Followers
+-------------+------+
| Column Name | Type |
+-------------+------+
| user_id     | int  |
| follower_id | int  |
+-------------+------+
(user_id, follower_id) is the primary key (combination of columns with unique values) for this table.
This table contains the IDs of a user and a follower in a social media app where the follower follows the user.
 
Write a solution that will, for each user, return the number of followers.

Return the result table ordered by user_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Followers table:
+---------+-------------+
| user_id | follower_id |
+---------+-------------+
| 0       | 1           |
| 1       | 0           |
| 2       | 0           |
| 2       | 1           |
+---------+-------------+
Output: 
+---------+----------------+
| user_id | followers_count|
+---------+----------------+
| 0       | 1              |
| 1       | 1              |
| 2       | 2              |
+---------+----------------+
Explanation: 
The followers of 0 are {1}
The followers of 1 are {0}
The followers of 2 are {0,1}
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS FOLLOWERS;
GO
CREATE TABLE FOLLOWERS (
    USER_ID INT,
    FOLLOWER_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO FOLLOWERS VALUES
(0, 1),
(1, 0),
(2, 0),
(2, 1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM FOLLOWERS ORDER BY USER_ID, FOLLOWER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    USER_ID,
    COUNT(FOLLOWER_ID) AS FOLLOWERS_COUNT
FROM
    FOLLOWERS
GROUP BY
    USER_ID
ORDER BY
    USER_ID;
```

# [1731. The Number of Employees Which Report to Each Employee](https://leetcode.com/problems/the-number-of-employees-which-report-to-each-employee/)
```
Table: Employees
+-------------+----------+
| Column Name | Type     |
+-------------+----------+
| employee_id | int      |
| name        | varchar  |
| reports_to  | int      |
| age         | int      |
+-------------+----------+
employee_id is the column with unique values for this table.
This table contains information about the employees and the id of the manager they report to. Some employees do not report to anyone (reports_to is null). 
 
For this problem, we will consider a manager an employee who has at least 1 other employee reporting to them.
Write a solution to report the ids and the names of all managers, the number of employees who report directly to them, and the average age of the reports rounded to the nearest integer.
Return the result table ordered by employee_id.
The result format is in the following example.

Example 1:

Input: 
Employees table:
+-------------+---------+------------+-----+
| employee_id | name    | reports_to | age |
+-------------+---------+------------+-----+
| 9           | Hercy   | null       | 43  |
| 6           | Alice   | 9          | 41  |
| 4           | Bob     | 9          | 36  |
| 2           | Winston | null       | 37  |
+-------------+---------+------------+-----+
Output: 
+-------------+-------+---------------+-------------+
| employee_id | name  | reports_count | average_age |
+-------------+-------+---------------+-------------+
| 9           | Hercy | 2             | 39          |
+-------------+-------+---------------+-------------+
Explanation: Hercy has 2 people report directly to him, Alice and Bob. Their average age is (41+36)/2 = 38.5, which is 39 after rounding it to the nearest integer.
Example 2:

Input: 
Employees table:
+-------------+---------+------------+-----+ 
| employee_id | name    | reports_to | age |
|-------------|---------|------------|-----|
| 1           | Michael | null       | 45  |
| 2           | Alice   | 1          | 38  |
| 3           | Bob     | 1          | 42  |
| 4           | Charlie | 2          | 34  |
| 5           | David   | 2          | 40  |
| 6           | Eve     | 3          | 37  |
| 7           | Frank   | null       | 50  |
| 8           | Grace   | null       | 48  |
+-------------+---------+------------+-----+ 
Output: 
+-------------+---------+---------------+-------------+
| employee_id | name    | reports_count | average_age |
| ----------- | ------- | ------------- | ----------- |
| 1           | Michael | 2             | 40          |
| 2           | Alice   | 2             | 37          |
| 3           | Bob     | 1             | 37          |
+-------------+---------+---------------+-------------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    EMPLOYEE_ID INT,
    NAME VARCHAR(50),
    REPORTS_TO INT NULL,
    AGE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(1, 'Michael', NULL, 45),
(2, 'Alice', 1, 38),
(3, 'Bob', 1, 42),
(4, 'Charlie', 2, 34),
(5, 'David', 2, 40),
(6, 'Eve', 3, 37),
(7, 'Frank', NULL, 50),
(8, 'Grace', NULL, 48);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY EMPLOYEE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    M.EMPLOYEE_ID,
    M.NAME,
    COUNT(R.EMPLOYEE_ID) AS REPORTS_COUNT,
    ROUND(AVG(CAST(R.AGE AS DECIMAL)), 0) AS AVERAGE_AGE
FROM
    EMPLOYEES M -- M FOR MANAGER
JOIN
    EMPLOYEES R ON M.EMPLOYEE_ID = R.REPORTS_TO -- R FOR REPORT
GROUP BY
    M.EMPLOYEE_ID,
    M.NAME
ORDER BY
    M.EMPLOYEE_ID;
```

# [1741. Find Total Time Spent by Each Employee](https://leetcode.com/problems/find-total-time-spent-by-each-employee/)
```
Table: Employees
+-------------+------+
| Column Name | Type |
+-------------+------+
| emp_id      | int  |
| event_day   | date |
| in_time     | int  |
| out_time    | int  |
+-------------+------+
(emp_id, event_day, in_time) is the primary key (combinations of columns with unique values) of this table.
The table shows the employees' entries and exits in an office.
event_day is the day at which this event happened, in_time is the minute at which the employee entered the office, and out_time is the minute at which they left the office.
in_time and out_time are between 1 and 1440.
It is guaranteed that no two events on the same day intersect in time, and in_time < out_time.

Write a solution to calculate the total time in minutes spent by each employee on each day at the office. Note that within one day, an employee can enter and leave more than once. The time spent in the office for a single entry is out_time - in_time.

Return the result table in any order.
The result format is in the following example.
Example 1:

Input: 
Employees table:
+--------+------------+---------+----------+
| emp_id | event_day  | in_time | out_time |
+--------+------------+---------+----------+
| 1      | 2020-11-28 | 4       | 32       |
| 1      | 2020-11-28 | 55      | 200      |
| 1      | 2020-12-03 | 1       | 42       |
| 2      | 2020-11-28 | 3       | 33       |
| 2      | 2020-12-09 | 47      | 74       |
+--------+------------+---------+----------+
Output: 
+------------+--------+------------+
| day        | emp_id | total_time |
+------------+--------+------------+
| 2020-11-28 | 1      | 173        |
| 2020-11-28 | 2      | 30         |
| 2020-12-03 | 1      | 41         |
| 2020-12-09 | 2      | 27         |
+------------+--------+------------+
Explanation: 
Employee 1 has three events: two on day 2020-11-28 with a total of (32 - 4) + (200 - 55) = 173, and one on day 2020-12-03 with a total of (42 - 1) = 41.
Employee 2 has two events: one on day 2020-11-28 with a total of (33 - 3) = 30, and one on day 2020-12-09 with a total of (74 - 47) = 27.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    EMP_ID INT,
    EVENT_DAY DATE,
    IN_TIME INT,
    OUT_TIME INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(1, '2020-11-28', 4, 32),
(1, '2020-11-28', 55, 200),
(1, '2020-12-03', 1, 42),
(2, '2020-11-28', 3, 33),
(2, '2020-12-09', 47, 74);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY EMP_ID, EVENT_DAY, IN_TIME;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    EVENT_DAY AS DAY,
    EMP_ID,
    SUM(OUT_TIME - IN_TIME) AS TOTAL_TIME
FROM
    EMPLOYEES
GROUP BY
    EVENT_DAY,
    EMP_ID;
```

# [175. Combine Two Tables](https://leetcode.com/problems/combine-two-tables/)
```
Table: Person
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| personId    | int     |
| lastName    | varchar |
| firstName   | varchar |
+-------------+---------+
personId is the primary key (column with unique values) for this table.
This table contains information about the ID of some persons and their first and last names.
 
Table: Address
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| addressId   | int     |
| personId    | int     |
| city        | varchar |
| state       | varchar |
+-------------+---------+
addressId is the primary key (column with unique values) for this table.
Each row of this table contains information about the city and state of one person with ID = PersonId.
 

Write a solution to report the first name, last name, city, and state of each person in the Person table. If the address of a personId is not present in the Address table, report null instead.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Person table:
+----------+----------+-----------+
| personId | lastName | firstName |
+----------+----------+-----------+
| 1        | Wang     | Allen     |
| 2        | Alice    | Bob       |
+----------+----------+-----------+
Address table:
+-----------+----------+---------------+------------+
| addressId | personId | city          | state      |
+-----------+----------+---------------+------------+
| 1         | 2        | New York City | New York   |
| 2         | 3        | Leetcode      | California |
+-----------+----------+---------------+------------+
Output: 
+-----------+----------+---------------+----------+
| firstName | lastName | city          | state    |
+-----------+----------+---------------+----------+
| Allen     | Wang     | Null          | Null     |
| Bob       | Alice    | New York City | New York |
+-----------+----------+---------------+----------+
Explanation: 
There is no address in the address table for the personId = 1 so we return null in their city and state.
addressId = 1 contains information about the address of personId = 2.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ADDRESS;
DROP TABLE IF EXISTS PERSON;
GO
CREATE TABLE PERSON (
    PERSONID INT,
    LASTNAME VARCHAR(50),
    FIRSTNAME VARCHAR(50)
);
GO
CREATE TABLE ADDRESS (
    ADDRESSID INT,
    PERSONID INT,
    CITY VARCHAR(100),
    STATE VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PERSON VALUES
(1, 'Wang', 'Allen'),
(2, 'Alice', 'Bob');
GO
INSERT INTO ADDRESS VALUES
(1, 2, 'New York City', 'New York'),
(2, 3, 'Leetcode', 'California');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PERSON ORDER BY PERSONID;
SELECT * FROM ADDRESS ORDER BY ADDRESSID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    P.FIRSTNAME,
    P.LASTNAME,
    A.CITY,
    A.STATE
FROM
    PERSON P
LEFT JOIN
    ADDRESS A ON P.PERSONID = A.PERSONID;
```

# [1757. Recyclable and Low Fat Products](https://leetcode.com/problems/recyclable-and-low-fat-products/)
```
Table: Products
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| low_fats    | enum    |
| recyclable  | enum    |
+-------------+---------+
product_id is the primary key (column with unique values) for this table.
low_fats is an ENUM (category) of type ('Y', 'N') where 'Y' means this product is low fat and 'N' means it is not.
recyclable is an ENUM (category) of types ('Y', 'N') where 'Y' means this product is recyclable and 'N' means it is not.
 
Write a solution to find the ids of products that are both low fat and recyclable.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Products table:
+-------------+----------+------------+
| product_id  | low_fats | recyclable |
+-------------+----------+------------+
| 0           | Y        | N          |
| 1           | Y        | Y          |
| 2           | N        | Y          |
| 3           | Y        | Y          |
| 4           | N        | N          |
+-------------+----------+------------+
Output: 
+-------------+
| product_id  |
+-------------+
| 1           |
| 3           |
+-------------+
Explanation: Only products 1 and 3 are both low fat and recyclable.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    LOW_FATS CHAR(1),
    RECYCLABLE CHAR(1)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(0, 'Y', 'N'),
(1, 'Y', 'Y'),
(2, 'N', 'Y'),
(3, 'Y', 'Y'),
(4, 'N', 'N');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT PRODUCT_ID
FROM PRODUCTS
WHERE LOW_FATS = 'Y' AND RECYCLABLE = 'Y';
```

# [1777. Product's Price for Each Store](https://leetcode.com/problems/products-price-for-each-store/)
```
Table: Products
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| store       | enum    |
| price       | int     |
+-------------+---------+
In SQL, (product_id, store) is the primary key for this table.
store is a category of type ('store1', 'store2', 'store3') where each represents the store this product is available at.
price is the price of the product at this store.

Find the price of each product in each store.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Products table:
+-------------+--------+-------+
| product_id  | store  | price |
+-------------+--------+-------+
| 0           | store1 | 95    |
| 0           | store3 | 105   |
| 0           | store2 | 100   |
| 1           | store1 | 70    |
| 1           | store3 | 80    |
+-------------+--------+-------+
Output: 
+-------------+--------+--------+--------+
| product_id  | store1 | store2 | store3 |
+-------------+--------+--------+--------+
| 0           | 95     | 100    | 105    |
| 1           | 70     | null   | 80     |
+-------------+--------+--------+--------+
Explanation: 
Product 0 price's are 95 for store1, 100 for store2 and, 105 for store3.
Product 1 price's are 70 for store1, 80 for store3 and, it's not sold in store2.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    STORE VARCHAR(50),
    PRICE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(0, 'store1', 95),
(0, 'store3', 105),
(0, 'store2', 100),
(1, 'store1', 70),
(1, 'store3', 80);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID, STORE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    PRODUCT_ID,
    MAX(CASE WHEN STORE = 'store1' THEN PRICE END) AS STORE1,
    MAX(CASE WHEN STORE = 'store2' THEN PRICE END) AS STORE2,
    MAX(CASE WHEN STORE = 'store3' THEN PRICE END) AS STORE3
FROM
    PRODUCTS
GROUP BY
    PRODUCT_ID;
```

# [1789. Primary Department for Each Employee](https://leetcode.com/problems/primary-department-for-each-employee/)
```
Table: Employee
+---------------+---------+
| Column Name   |  Type   |
+---------------+---------+
| employee_id   | int     |
| department_id | int     |
| primary_flag  | varchar |
+---------------+---------+
(employee_id, department_id) is the primary key (combination of columns with unique values) for this table.
employee_id is the id of the employee.
department_id is the id of the department to which the employee belongs.
primary_flag is an ENUM (category) of type ('Y', 'N'). If the flag is 'Y', the department is the primary department for the employee. If the flag is 'N', the department is not the primary.

Employees can belong to multiple departments. When the employee joins other departments, they need to decide which department is their primary department. Note that when an employee belongs to only one department, their primary column is 'N'.

Write a solution to report all the employees with their primary department. For employees who belong to one department, report their only department.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Employee table:
+-------------+---------------+--------------+
| employee_id | department_id | primary_flag |
+-------------+---------------+--------------+
| 1           | 1             | N            |
| 2           | 1             | Y            |
| 2           | 2             | N            |
| 3           | 3             | N            |
| 4           | 2             | N            |
| 4           | 3             | Y            |
| 4           | 4             | N            |
+-------------+---------------+--------------+
Output: 
+-------------+---------------+
| employee_id | department_id |
+-------------+---------------+
| 1           | 1             |
| 2           | 1             |
| 3           | 3             |
| 4           | 3             |
+-------------+---------------+
Explanation: 
- The Primary department for employee 1 is 1.
- The Primary department for employee 2 is 1.
- The Primary department for employee 3 is 3.
- The Primary department for employee 4 is 3.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEE;
GO
CREATE TABLE EMPLOYEE (
    EMPLOYEE_ID INT,
    DEPARTMENT_ID INT,
    PRIMARY_FLAG CHAR(1)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE VALUES
(1, 1, 'N'),
(2, 1, 'Y'),
(2, 2, 'N'),
(3, 3, 'N'),
(4, 2, 'N'),
(4, 3, 'Y'),
(4, 4, 'N');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE ORDER BY EMPLOYEE_ID, DEPARTMENT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT EMPLOYEE_ID, DEPARTMENT_ID
FROM EMPLOYEE
WHERE PRIMARY_FLAG = 'Y'
UNION
SELECT EMPLOYEE_ID, MIN(DEPARTMENT_ID) AS DEPARTMENT_ID 
FROM EMPLOYEE
GROUP BY EMPLOYEE_ID
HAVING COUNT(EMPLOYEE_ID) = 1;
-------------------------
SELECT E.EMPLOYEE_ID, 
COALESCE(
MAX(CASE WHEN E.PRIMARY_FLAG = 'Y' THEN E.DEPARTMENT_ID ELSE NULL END),
MIN(CASE WHEN E.PRIMARY_FLAG = 'N' THEN E.DEPARTMENT_ID ELSE NULL END)
) 
DEPARTMENT_ID 
FROM EMPLOYEE E
GROUP BY E.EMPLOYEE_ID
HAVING 
COUNT(CASE WHEN E.PRIMARY_FLAG = 'Y' THEN E.DEPARTMENT_ID ELSE NULL END) = 1 
OR COUNT(CASE WHEN E.PRIMARY_FLAG = 'N' THEN E.DEPARTMENT_ID ELSE NULL END) = 1
```

# [1795. Rearrange Products Table](https://leetcode.com/problems/rearrange-products-table/)
```
Table: Products
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| store1      | int     |
| store2      | int     |
| store3      | int     |
+-------------+---------+
product_id is the primary key (column with unique values) for this table.
Each row in this table indicates the product's price in 3 different stores: store1, store2, and store3.
If the product is not available in a store, the price will be null in that store's column.
 
Write a solution to rearrange the Products table so that each row has (product_id, store, price). If a product is not available in a store, do not include a row with that product_id and store combination in the result table.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Products table:
+------------+--------+--------+--------+
| product_id | store1 | store2 | store3 |
+------------+--------+--------+--------+
| 0          | 95     | 100    | 105    |
| 1          | 70     | null   | 80     |
+------------+--------+--------+--------+
Output: 
+------------+--------+-------+
| product_id | store  | price |
+------------+--------+-------+
| 0          | store1 | 95    |
| 0          | store2 | 100   |
| 0          | store3 | 105   |
| 1          | store1 | 70    |
| 1          | store3 | 80    |
+------------+--------+-------+
Explanation: 
Product 0 is available in all three stores with prices 95, 100, and 105 respectively.
Product 1 is available in store1 with price 70 and store3 with price 80. The product is not available in store2.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    STORE1 INT NULL,
    STORE2 INT NULL,
    STORE3 INT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(0, 95, 100, 105),
(1, 70, NULL, 80);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT PRODUCT_ID, 'store1' AS STORE, STORE1 AS PRICE
FROM PRODUCTS
WHERE STORE1 IS NOT NULL
UNION ALL
SELECT PRODUCT_ID, 'store2' AS STORE, STORE2 AS PRICE
FROM PRODUCTS
WHERE STORE2 IS NOT NULL
UNION ALL
SELECT PRODUCT_ID, 'store3' AS STORE, STORE3 AS PRICE
FROM PRODUCTS
WHERE STORE3 IS NOT NULL;
```

# [1809. Ad-Free Sessions](https://leetcode.com/problems/ad-free-sessions/)
```
Table: Playback
+-------------+------+
| Column Name | Type |
+-------------+------+
| session_id  | int  |
| customer_id | int  |
| start_time  | int  |
| end_time    | int  |
+-------------+------+
session_id is the column with unique values for this table.
customer_id is the ID of the customer watching this session.
The session runs during the inclusive interval between start_time and end_time.
It is guaranteed that start_time <= end_time and that two sessions for the same customer do not intersect.

Table: Ads
+-------------+------+
| Column Name | Type |
+-------------+------+
| ad_id       | int  |
| customer_id | int  |
| timestamp   | int  |
+-------------+------+
ad_id is the column with unique values for this table.
customer_id is the ID of the customer viewing this ad.
timestamp is the moment of time at which the ad was shown.

Write a solution to report all the sessions that did not get shown any ads.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Playback table:
+------------+-------------+------------+----------+
| session_id | customer_id | start_time | end_time |
+------------+-------------+------------+----------+
| 1          | 1           | 1          | 5        |
| 2          | 1           | 15         | 23       |
| 3          | 2           | 10         | 12       |
| 4          | 2           | 17         | 28       |
| 5          | 2           | 2          | 8        |
+------------+-------------+------------+----------+
Ads table:
+-------+-------------+-----------+
| ad_id | customer_id | timestamp |
+-------+-------------+-----------+
| 1     | 1           | 5         |
| 2     | 2           | 17        |
| 3     | 2           | 20        |
+-------+-------------+-----------+
Output: 
+------------+
| session_id |
+------------+
| 2          |
| 3          |
| 5          |
+------------+
Explanation: 
The ad with ID 1 was shown to user 1 at time 5 while they were in session 1.
The ad with ID 2 was shown to user 2 at time 17 while they were in session 4.
The ad with ID 3 was shown to user 2 at time 20 while they were in session 4.
We can see that sessions 1 and 4 had at least one ad. Sessions 2, 3, and 5 did not have any ads, so we return them.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ADS;
DROP TABLE IF EXISTS PLAYBACK;
GO
CREATE TABLE PLAYBACK (
    SESSION_ID INT,
    CUSTOMER_ID INT,
    START_TIME INT,
    END_TIME INT
);
GO
CREATE TABLE ADS (
    AD_ID INT,
    CUSTOMER_ID INT,
    TIMESTAMP INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PLAYBACK VALUES
(1, 1, 1, 5),
(2, 1, 15, 23),
(3, 2, 10, 12),
(4, 2, 17, 28),
(5, 2, 2, 8);
GO
INSERT INTO ADS VALUES
(1, 1, 5),
(2, 2, 17),
(3, 2, 20);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PLAYBACK ORDER BY SESSION_ID;
SELECT * FROM ADS ORDER BY AD_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT DISTINCT
    P.SESSION_ID
FROM
    PLAYBACK P
LEFT JOIN
    ADS A ON P.CUSTOMER_ID = A.CUSTOMER_ID
    AND A.TIMESTAMP BETWEEN P.START_TIME AND P.END_TIME
WHERE
    A.AD_ID IS NULL;
```

# [181. Employees Earning More Than Their Managers](https://leetcode.com/problems/employees-earning-more-than-their-managers/)
```
Table: Employee
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| name        | varchar |
| salary      | int     |
| managerId   | int     |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table indicates the ID of an employee, their name, salary, and the ID of their manager.
 
Write a solution to find the employees who earn more than their managers.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Employee table:
+----+-------+--------+-----------+
| id | name  | salary | managerId |
+----+-------+--------+-----------+
| 1  | Joe   | 70000  | 3         |
| 2  | Henry | 80000  | 4         |
| 3  | Sam   | 60000  | Null      |
| 4  | Max   | 90000  | Null      |
+----+-------+--------+-----------+
Output: 
+----------+
| Employee |
+----------+
| Joe      |
+----------+
Explanation: Joe is the only employee who earns more than his manager.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEE;
GO
CREATE TABLE EMPLOYEE (
    ID INT,
    NAME VARCHAR(50),
    SALARY INT,
    MANAGERID INT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE VALUES
(1, 'Joe', 70000, 3),
(2, 'Henry', 80000, 4),
(3, 'Sam', 60000, NULL),
(4, 'Max', 90000, NULL);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    E1.NAME AS EMPLOYEE
FROM
    EMPLOYEE E1
JOIN
    EMPLOYEE E2 ON E1.MANAGERID = E2.ID
WHERE
    E1.SALARY > E2.SALARY;
```

# [182. Duplicate Emails](https://leetcode.com/problems/duplicate-emails/)
```
Table: Person
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| email       | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains an email. The emails will not contain uppercase letters.

Write a solution to report all the duplicate emails. Note that it's guaranteed that the email field is not NULL.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Person table:
+----+---------+
| id | email   |
+----+---------+
| 1  | a@b.com |
| 2  | c@d.com |
| 3  | a@b.com |
+----+---------+
Output: 
+---------+
| Email   |
+---------+
| a@b.com |
+---------+
Explanation: a@b.com is repeated two times.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PERSON;
GO
CREATE TABLE PERSON (
    ID INT,
    EMAIL VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PERSON VALUES
(1, 'a@b.com'),
(2, 'c@d.com'),
(3, 'a@b.com');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PERSON ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    EMAIL
FROM
    PERSON
GROUP BY
    EMAIL
HAVING
    COUNT(EMAIL) > 1;
```

# [1821. Find Customers With Positive Revenue this Year](https://leetcode.com/problems/find-customers-with-positive-revenue-this-year/)
```
Table: Customers
+--------------+------+
| Column Name  | Type |
+--------------+------+
| customer_id  | int  |
| year         | int  |
| revenue      | int  |
+--------------+------+
(customer_id, year) is the primary key (combination of columns with unique values) for this table.
This table contains the customer ID and the revenue of customers in different years.
Note that this revenue can be negative.

Write a solution to report the customers with postive revenue in the year 2021.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Customers table:
+-------------+------+---------+
| customer_id | year | revenue |
+-------------+------+---------+
| 1           | 2018 | 50      |
| 1           | 2021 | 30      |
| 1           | 2020 | 70      |
| 2           | 2021 | -50     |
| 3           | 2018 | 10      |
| 3           | 2016 | 50      |
| 4           | 2021 | 20      |
+-------------+------+---------+
Output: 
+-------------+
| customer_id |
+-------------+
| 1           |
| 4           |
+-------------+
Explanation: 
Customer 1 has revenue equal to 30 in the year 2021.
Customer 2 has revenue equal to -50 in the year 2021.
Customer 3 has no revenue in the year 2021.
Customer 4 has revenue equal to 20 in the year 2021.
Thus only customers 1 and 4 have positive revenue in the year 2021.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CUSTOMERS;
GO
CREATE TABLE CUSTOMERS (
    CUSTOMER_ID INT,
    YEAR INT,
    REVENUE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CUSTOMERS VALUES
(1, 2018, 50),
(1, 2021, 30),
(1, 2020, 70),
(2, 2021, -50),
(3, 2018, 10),
(3, 2016, 50),
(4, 2021, 20);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CUSTOMERS ORDER BY CUSTOMER_ID, YEAR;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    CUSTOMER_ID
FROM
    CUSTOMERS
WHERE
    YEAR = 2021 AND REVENUE > 0;
```

# [183. Customers Who Never Order](https://leetcode.com/problems/customers-who-never-order/)
```
Table: Customers
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| name        | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table indicates the ID and name of a customer.

Table: Orders
+-------------+------+
| Column Name | Type |
+-------------+------+
| id          | int  |
| customerId  | int  |
+-------------+------+
id is the primary key (column with unique values) for this table.
customerId is a foreign key (reference columns) of the ID from the Customers table.
Each row of this table indicates the ID of an order and the ID of the customer who ordered it.
 
Write a solution to find all customers who never order anything.
Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Customers table:
+----+-------+
| id | name  |
+----+-------+
| 1  | Joe   |
| 2  | Henry |
| 3  | Sam   |
| 4  | Max   |
+----+-------+
Orders table:
+----+------------+
| id | customerId |
+----+------------+
| 1  | 3          |
| 2  | 1          |
+----+------------+
Output: 
+-----------+
| Customers |
+-----------+
| Henry     |
| Max       |
+-----------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS CUSTOMERS;
DROP TABLE IF EXISTS ORDERS;
GO

CREATE TABLE CUSTOMERS (
  ID INT,
  NAME VARCHAR(50)
);

CREATE TABLE ORDERS (
  ID INT,
  CUSTOMERID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CUSTOMERS VALUES
(1,'Joe'),
(2,'Henry'),
(3,'Sam'),
(4,'Max');

INSERT INTO ORDERS VALUES
(1,3),
(2,1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CUSTOMERS;
SELECT * FROM ORDERS;
GO
/*******************************************************************************
4. SOLUTION
*******************************************************************************/
SELECT NAME
FROM CUSTOMERS C 
LEFT JOIN ORDERS O ON C.ID = O.CUSTOMERID
WHERE O.CUSTOMERID IS  NULL
```

# [1853. Convert Date Format](https://leetcode.com/problems/convert-date-format/)
```
Table: Days
+-------------+------+
| Column Name | Type |
+-------------+------+
| day         | date |
+-------------+------+
day is the column with unique values for this table.

Write a solution to convert each date in Days into a string formatted as "day_name, month_name day, year".

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Days table:
+------------+
| day        |
+------------+
| 2022-04-12 |
| 2021-08-09 |
| 2020-06-26 |
+------------+
Output: 
+-------------------------+
| day                     |
+-------------------------+
| Tuesday, April 12, 2022 |
| Monday, August 9, 2021  |
| Friday, June 26, 2020   |
+-------------------------+
Explanation: Please note that the output is case-sensitive.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS DAYS;
GO
CREATE TABLE DAYS (
    DAY DATE
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO DAYS VALUES
('2022-04-12'),
('2021-08-09'),
('2020-06-26');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM DAYS ORDER BY DAY;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    FORMAT(DAY, 'dddd, MMMM d, yyyy') AS DAY
FROM
    DAYS;
```

# [1873. Calculate Special Bonus](https://leetcode.com/problems/calculate-special-bonus/)
```
Table: Employees

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| employee_id | int     |
| name        | varchar |
| salary      | int     |
+-------------+---------+
employee_id is the primary key (column with unique values) for this table.
Each row of this table indicates the employee ID, employee name, and salary.
 
Write a solution to calculate the bonus of each employee. The bonus of an employee is 100% of their salary if the ID of the employee is an odd  
number and the employee's name does not start with the character 'M'. The bonus of an employee is 0 otherwise.

Return the result table ordered by employee_id.

The result format is in the following example.

Example 1:

Input: 
Employees table:
+-------------+---------+--------+
| employee_id | name    | salary |
+-------------+---------+--------+
| 2           | Meir    | 3000   |
| 3           | Michael | 3800   |
| 7           | Addilyn | 7400   |
| 8           | Juan    | 6100   |
| 9           | Kannon  | 7700   |
+-------------+---------+--------+
Output: 
+-------------+-------+
| employee_id | bonus |
+-------------+-------+
| 2           | 0     |
| 3           | 0     |
| 7           | 7400  |
| 8           | 0     |
| 9           | 7700  |
+-------------+-------+
Explanation: 
The employees with IDs 2 and 8 get 0 bonus because they have an even employee_id.
The employee with ID 3 gets 0 bonus because their name starts with 'M'.
The rest of the employees get a 100% bonus.
```
```sql
SELECT 
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    EMPLOYEE_ID INT,
    NAME VARCHAR(50),
    SALARY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(2, 'Meir', 3000),
(3, 'Michael', 3800),
(7, 'Addilyn', 7400),
(8, 'Juan', 6100),
(9, 'Kannon', 7700);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY EMPLOYEE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
    EMPLOYEE_ID, 
    CASE 
        WHEN NAME LIKE 'M%' OR EMPLOYEE_ID % 2 = 0 THEN 0 
        ELSE SALARY 
    END AS BONUS
FROM EMPLOYEES
ORDER BY EMPLOYEE_ID;
```

# [1890. The Latest Login in 2020](https://leetcode.com/problems/the-latest-login-in-2020/)
```
Table: Logins
+----------------+----------+
| Column Name    | Type     |
+----------------+----------+
| user_id        | int      |
| time_stamp     | datetime |
+----------------+----------+
(user_id, time_stamp) is the primary key (combination of columns with unique values) for this table.
Each row contains information about the login time for the user with ID user_id.

Write a solution to report the latest login for all users in the year 2020. Do not include the users who did not login in 2020.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Logins table:
+---------+---------------------+
| user_id | time_stamp          |
+---------+---------------------+
| 6       | 2020-06-30 15:06:07 |
| 6       | 2021-04-21 14:06:06 |
| 6       | 2019-03-07 00:18:15 |
| 8       | 2020-02-01 05:10:53 |
| 8       | 2020-12-30 00:46:50 |
| 2       | 2020-01-16 02:49:50 |
| 2       | 2019-08-25 07:59:08 |
| 14      | 2019-07-14 09:00:00 |
| 14      | 2021-01-06 11:59:59 |
+---------+---------------------+
Output: 
+---------+---------------------+
| user_id | last_stamp          |
+---------+---------------------+
| 6       | 2020-06-30 15:06:07 |
| 8       | 2020-12-30 00:46:50 |
| 2       | 2020-01-16 02:49:50 |
+---------+---------------------+
Explanation: 
User 6 logged into their account 3 times but only once in 2020, so we include this login in the result table.
User 8 logged into their account 2 times in 2020, once in February and once in December. We include only the latest one (December) in the result table.
User 2 logged into their account 2 times but only once in 2020, so we include this login in the result table.
User 14 did not login in 2020, so we do not include them in the result table.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS LOGINS;
GO
CREATE TABLE LOGINS (
    USER_ID INT,
    TIME_STAMP DATETIME
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO LOGINS VALUES
(6, '2020-06-30 15:06:07'),
(6, '2021-04-21 14:06:06'),
(6, '2019-03-07 00:18:15'),
(8, '2020-02-01 05:10:53'),
(8, '2020-12-30 00:46:50'),
(2, '2020-01-16 02:49:50'),
(2, '2019-08-25 07:59:08'),
(14, '2019-07-14 09:00:00'),
(14, '2021-01-06 11:59:59');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM LOGINS ORDER BY USER_ID, TIME_STAMP;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT USER_ID, MAX(TIME_STAMP) LAST_STAMP
FROM LOGINS
WHERE YEAR(TIME_STAMP)=2020
GROUP BY USER_ID
```

# [1939. Users That Actively Request Confirmation Messages](https://leetcode.com/problems/users-that-actively-request-confirmation-messages/)
```
Table: Signups
+----------------+----------+
| Column Name    | Type     |
+----------------+----------+
| user_id        | int      |
| time_stamp     | datetime |
+----------------+----------+
user_id is the column with unique values for this table.
Each row contains information about the signup time for the user with ID user_id.

Table: Confirmations
+----------------+----------+
| Column Name    | Type     |
+----------------+----------+
| user_id        | int      |
| time_stamp     | datetime |
| action         | ENUM     |
+----------------+----------+
(user_id, time_stamp) is the primary key (combination of columns with unique values) for this table.
user_id is a foreign key (reference column) to the Signups table.
action is an ENUM (category) of the type ('confirmed', 'timeout')
Each row of this table indicates that the user with ID user_id requested a confirmation message at time_stamp and that confirmation message was either confirmed  
('confirmed') or expired without confirming ('timeout').

Write a solution to find the IDs of the users that requested a confirmation message twice within a 24-hour window. Two messages exactly 24 hours apart are considered  
to be within the window. The action does not affect the answer, only the request time.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Signups table:
+---------+---------------------+
| user_id | time_stamp          |
+---------+---------------------+
| 3       | 2020-03-21 10:16:13 |
| 7       | 2020-01-04 13:57:59 |
| 2       | 2020-07-29 23:09:44 |
| 6       | 2020-12-09 10:39:37 |
+---------+---------------------+
Confirmations table:
+---------+---------------------+-----------+
| user_id | time_stamp          | action    |
+---------+---------------------+-----------+
| 3       | 2021-01-06 03:30:46 | timeout   |
| 3       | 2021-01-06 03:37:45 | timeout   |
| 7       | 2021-06-12 11:57:29 | confirmed |
| 7       | 2021-06-13 11:57:30 | confirmed |
| 2       | 2021-01-22 00:00:00 | confirmed |
| 2       | 2021-01-23 00:00:00 | timeout   |
| 6       | 2021-10-23 14:14:14 | confirmed |
| 6       | 2021-10-24 14:14:13 | timeout   |
+---------+---------------------+-----------+
Output: 
+---------+
| user_id |
+---------+
| 2       |
| 3       |
| 6       |
+---------+
Explanation: 
User 2 requested two messages within exactly 24 hours of each other, so we include them.
User 3 requested two messages within 6 minutes and 59 seconds of each other, so we include them.
User 6 requested two messages within 23 hours, 59 minutes, and 59 seconds of each other, so we include them.
User 7 requested two messages within 24 hours and 1 second of each other, so we exclude them from the answer.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS CONFIRMATIONS;
DROP TABLE IF EXISTS SIGNUPS;
GO
CREATE TABLE SIGNUPS (
    USER_ID INT,
    TIME_STAMP DATETIME
);
GO
CREATE TABLE CONFIRMATIONS (
    USER_ID INT,
    TIME_STAMP DATETIME,
    ACTION VARCHAR(20)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SIGNUPS VALUES
(3, '2020-03-21 10:16:13'),
(7, '2020-01-04 13:57:59'),
(2, '2020-07-29 23:09:44'),
(6, '2020-12-09 10:39:37');
GO
INSERT INTO CONFIRMATIONS VALUES
(3, '2021-01-06 03:30:46', 'timeout'),
(3, '2021-01-06 03:37:45', 'timeout'),
(7, '2021-06-12 11:57:29', 'confirmed'),
(7, '2021-06-13 11:57:30', 'confirmed'),
(2, '2021-01-22 00:00:00', 'confirmed'),
(2, '2021-01-23 00:00:00', 'timeout'),
(6, '2021-10-23 14:14:14', 'confirmed'),
(6, '2021-10-24 14:14:13', 'timeout');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SIGNUPS ORDER BY USER_ID;
SELECT * FROM CONFIRMATIONS ORDER BY USER_ID, TIME_STAMP;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  DISTINCT C1.USER_ID 
FROM 
  CONFIRMATIONS C1 
  INNER JOIN CONFIRMATIONS C2
ON 
  C1.USER_ID = C2.USER_ID 
  AND C1.TIME_STAMP < C2.TIME_STAMP 
  AND DATEDIFF(SECOND, C1.TIME_STAMP, C2.TIME_STAMP) <= 86400;
---------------
WITH 
  USERTOTIMESTAMPDIFF AS (
    SELECT 
      USER_ID, 
      DATEDIFF(SECOND,TIME_STAMP, LEAD(TIME_STAMP) OVER(PARTITION BY USER_ID ORDER BY TIME_STAMP)) AS TIMESTAMP_DIFF 
    FROM 
      CONFIRMATIONS
  ) 
SELECT 
  DISTINCT USER_ID 
FROM 
  USERTOTIMESTAMPDIFF 
WHERE 
  TIMESTAMP_DIFF <= 24 * 60 * 60;
```

# [196. Delete Duplicate Emails](https://leetcode.com/problems/delete-duplicate-emails/)
```
Table: Person
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| email       | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains an email. The emails will not contain uppercase letters.

Write a solution to delete all duplicate emails, keeping only one unique email with the smallest id.
For SQL users, please note that you are supposed to write a DELETE statement and not a SELECT one.
For Pandas users, please note that you are supposed to modify Person in place.

After running your script, the answer shown is the Person table. The driver will first compile and run your piece of code and then show the Person table. The final order of the Person table does not matter.
The result format is in the following example.
Example 1:

Input: 
Person table:
+----+------------------+
| id | email            |
+----+------------------+
| 1  | john@example.com |
| 2  | bob@example.com  |
| 3  | john@example.com |
+----+------------------+
Output: 
+----+------------------+
| id | email            |
+----+------------------+
| 1  | john@example.com |
| 2  | bob@example.com  |
+----+------------------+
Explanation: john@example.com is repeated two times. We keep the row with the smallest Id = 1.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PERSON;
GO
CREATE TABLE PERSON (
    ID INT,
    EMAIL VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PERSON VALUES
(1, 'john@example.com'),
(2, 'bob@example.com'),
(3, 'john@example.com');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PERSON ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
DELETE P1 
FROM PERSON P1, PERSON P2
WHERE P1.EMAIL = P2.EMAIL 
AND P1.ID>P2.ID;
--------------
DELETE FROM PERSON 
WHERE ID NOT IN (
  SELECT MIN(ID)
  FROM PERSON 
  GROUP BY EMAIL 
);
```

# [1965. Employees With Missing Information](https://leetcode.com/problems/employees-with-missing-information/)
```
Table: Employees
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| employee_id | int     |
| name        | varchar |
+-------------+---------+
employee_id is the column with unique values for this table.
Each row of this table indicates the name of the employee whose ID is employee_id.

Table: Salaries
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| employee_id | int     |
| salary      | int     |
+-------------+---------+
employee_id is the column with unique values for this table.
Each row of this table indicates the salary of the employee whose ID is employee_id.

Write a solution to report the IDs of all the employees with missing information. The information of an employee is missing if:
- The employee's name is missing, or
- The employee's salary is missing.
Return the result table ordered by employee_id in ascending order.
The result format is in the following example.
Example 1:

Input: 
Employees table:
+-------------+----------+
| employee_id | name     |
+-------------+----------+
| 2           | Crew     |
| 4           | Haven    |
| 5           | Kristian |
+-------------+----------+
Salaries table:
+-------------+--------+
| employee_id | salary |
+-------------+--------+
| 5           | 76071  |
| 1           | 22517  |
| 4           | 63539  |
+-------------+--------+
Output: 
+-------------+
| employee_id |
+-------------+
| 1           |
| 2           |
+-------------+
Explanation: 
Employees 1, 2, 4, and 5 are working at this company.
The name of employee 1 is missing.
The salary of employee 2 is missing.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS SALARIES;
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    EMPLOYEE_ID INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE SALARIES (
    EMPLOYEE_ID INT,
    SALARY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(2, 'Crew'),
(4, 'Haven'),
(5, 'Kristian');
GO
INSERT INTO SALARIES VALUES
(5, 76071),
(1, 22517),
(4, 63539);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY EMPLOYEE_ID;
SELECT * FROM SALARIES ORDER BY EMPLOYEE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT EMPLOYEE_ID 
FROM EMPLOYEES 
WHERE EMPLOYEE_ID NOT IN(SELECT EMPLOYEE_ID FROM SALARIES) 
UNION ALL 
SELECT EMPLOYEE_ID
FROM SALARIES 
WHERE EMPLOYEE_ID NOT IN (SELECT EMPLOYEE_ID FROM EMPLOYEES) 
ORDER BY EMPLOYEE_ID ASC
-----------------------------------------------
SELECT ISNULL(E.EMPLOYEE_ID,S.EMPLOYEE_ID) AS EMPLOYEE_ID
FROM EMPLOYEES E FULL JOIN SALARIES S
ON E.EMPLOYEE_ID = S.EMPLOYEE_ID 
WHERE S.EMPLOYEE_ID IS NULL OR E.EMPLOYEE_ID IS NULL 
ORDER BY  EMPLOYEE_ID ASC 
```

# [197. Rising Temperature](https://leetcode.com/problems/rising-temperature/)
```
Table: Weather
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| id            | int     |
| recordDate    | date    |
| temperature   | int     |
+---------------+---------+
id is the column with unique values for this table.
There are no different rows with the same recordDate.
This table contains information about the temperature on a certain day.
 
Write a solution to find all dates' id with higher temperatures compared to its previous dates (yesterday).
Return the result table in any order.
The result format is in the following example.
Example 1:
Input: 
Weather table:
+----+------------+-------------+
| id | recordDate | temperature |
+----+------------+-------------+
| 1  | 2015-01-01 | 10          |
| 2  | 2015-01-02 | 25          |
| 3  | 2015-01-03 | 20          |
| 4  | 2015-01-04 | 30          |
+----+------------+-------------+
Output: 
+----+
| id |
+----+
| 2  |
| 4  |
+----+
Explanation: 
In 2015-01-02, the temperature was higher than the previous day (10 -> 25).
In 2015-01-04, the temperature was higher than the previous day (20 -> 30).
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS WEATHER;
GO
CREATE TABLE WEATHER (
    ID INT,
    RECORDDATE DATE,
    TEMPERATURE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO WEATHER VALUES
(1, '2015-01-01', 10),
(2, '2015-01-02', 25),
(3, '2015-01-03', 20),
(4, '2015-01-04', 30);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM WEATHER ORDER BY RECORDDATE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH CTE AS (
  SELECT 
    *, 
    LAG(TEMPERATURE) OVER (ORDER BY RECORDDATE ASC) AS PREV_TEMP, 
    LAG(RECORDDATE) OVER (ORDER BY RECORDDATE ASC) AS PREV_DATE 
  FROM 
    WEATHER
) 
SELECT 
  ID 
FROM 
  CTE 
WHERE 
  TEMPERATURE > PREV_TEMP 
  AND DATEDIFF(DAY, PREV_DATE, RECORDDATE)= 1
```

# [1978. Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/)
```
Table: Employees
+-------------+----------+
| Column Name | Type     |
+-------------+----------+
| employee_id | int      |
| name        | varchar  |
| manager_id  | int      |
| salary      | int      |
+-------------+----------+
In SQL, employee_id is the primary key for this table.
This table contains information about the employees, their salary, and the ID of their manager. Some employees do not have a manager (manager_id is null). 
 
Find the IDs of the employees whose salary is strictly less than $30000 and whose manager left the company.
When a manager leaves the company, their information is deleted from the Employees table, but the reports still have their manager_id set to the manager that left.

Return the result table ordered by employee_id.
The result format is in the following example.
Example 1:

Input:  
Employees table:
+-------------+-----------+------------+--------+
| employee_id | name      | manager_id | salary |
+-------------+-----------+------------+--------+
| 3           | Mila      | 9          | 60301  |
| 12          | Antonella | null       | 31000  |
| 13          | Emery     | null       | 67084  |
| 1           | Kalel     | 11         | 21241  |
| 9           | Mikaela   | null       | 50937  |
| 11          | Joziah    | 6          | 28485  |
+-------------+-----------+------------+--------+
Output: 
+-------------+
| employee_id |
+-------------+
| 11          |
+-------------+

Explanation: 
The employees with a salary less than $30000 are 1 (Kalel) and 11 (Joziah).
Kalel's manager is employee 11, who is still in the company (Joziah).
Joziah's manager is employee 6, who left the company because there is no row for employee 6 as it was deleted.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMPLOYEES;
GO
CREATE TABLE EMPLOYEES (
    EMPLOYEE_ID INT,
    NAME VARCHAR(50),
    MANAGER_ID INT NULL,
    SALARY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEES VALUES
(3, 'Mila', 9, 60301),
(12, 'Antonella', NULL, 31000),
(13, 'Emery', NULL, 67084),
(1, 'Kalel', 11, 21241),
(9, 'Mikaela', NULL, 50937),
(11, 'Joziah', 6, 28485);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEES ORDER BY EMPLOYEE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT E.EMPLOYEE_ID
FROM EMPLOYEES E
LEFT JOIN EMPLOYEES M
ON M.EMPLOYEE_ID = E.MANAGER_ID
WHERE E.SALARY < 30000 AND M.EMPLOYEE_ID IS NULL AND E.MANAGER_ID IS NOT NULL
ORDER BY EMPLOYEE_ID
```

# [2026. Low-Quality Problems](https://leetcode.com/problems/low-quality-problems/)
```
Table: Problems
+-------------+------+
| Column Name | Type |
+-------------+------+
| problem_id  | int  |
| likes       | int  |
| dislikes    | int  |
+-------------+------+
In SQL, problem_id is the primary key column for this table.
Each row of this table indicates the number of likes and dislikes for a LeetCode problem.

Find the IDs of the low-quality problems. A LeetCode problem is low-quality if the like percentage of the problem (number of likes divided by the total number of votes) is strictly less than 60%.

Return the result table ordered by problem_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Problems table:
+------------+-------+----------+
| problem_id | likes | dislikes |
+------------+-------+----------+
| 6          | 1290  | 425      |
| 11         | 2677  | 8659     |
| 1          | 4446  | 2760     |
| 7          | 8569  | 6086     |
| 13         | 2050  | 4164     |
| 10         | 9002  | 7446     |
+------------+-------+----------+
Output: 
+------------+
| problem_id |
+------------+
| 7          |
| 10         |
| 11         |
| 13         |
+------------+
Explanation: The like percentages are as follows:
- Problem 1: (4446 / (4446 + 2760)) * 100 = 61.69858%
- Problem 6: (1290 / (1290 + 425)) * 100 = 75.21866%
- Problem 7: (8569 / (8569 + 6086)) * 100 = 58.47151%
- Problem 10: (9002 / (9002 + 7446)) * 100 = 54.73006%
- Problem 11: (2677 / (2677 + 8659)) * 100 = 23.61503%
- Problem 13: (2050 / (2050 + 4164)) * 100 = 32.99002%
Problems 7, 10, 11, and 13 are low-quality problems because their like percentages are less than 60%.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PROBLEMS;
GO
CREATE TABLE PROBLEMS (
    PROBLEM_ID INT,
    LIKES INT,
    DISLIKES INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PROBLEMS VALUES
(6, 1290, 425),
(11, 2677, 8659),
(1, 4446, 2760),
(7, 8569, 6086),
(13, 2050, 4164),
(10, 9002, 7446);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PROBLEMS ORDER BY PROBLEM_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT PROBLEM_ID
FROM PROBLEMS
WHERE (LIKES*1.0 / (LIKES + DISLIKES)) < 0.6
ORDER BY PROBLEM_ID;
```

# [2072. The Winner University](https://leetcode.com/problems/the-winner-university/)
```
Table: NewYork
+-------------+------+
| Column Name | Type |
+-------------+------+
| student_id  | int  |
| score       | int  |
+-------------+------+
In SQL, student_id is the primary key for this table.
Each row contains information about the score of one student from New York University in an exam.

Table: California
+-------------+------+
| Column Name | Type |
+-------------+------+
| student_id  | int  |
| score       | int  |
+-------------+------+
In SQL, student_id is the primary key for this table.
Each row contains information about the score of one student from California University in an exam.

There is a competition between New York University and California University. The competition is held between the same number of students from both universities. The university that has more excellent students wins the competition. If the two universities have the same number of excellent students, the competition ends in a draw.

An excellent student is a student that scored 90% or more in the exam.

Return:

- "New York University" if New York University wins the competition.
- "California University" if California University wins the competition.
- "No Winner" if the competition ends in a draw.
The result format is in the following example.

Example 1:

Input: 
NewYork table:
+------------+-------+
| student_id | score |
+------------+-------+
| 1          | 90    |
| 2          | 87    |
+------------+-------+
California table:
+------------+-------+
| student_id | score |
+------------+-------+
| 2          | 89    |
| 3          | 88    |
+------------+-------+
Output: 
+---------------------+
| winner              |
+---------------------+
| New York University |
+---------------------+
Explanation:
New York University has 1 excellent student, and California University has 0 excellent students.

Example 2:

Input: 
NewYork table:
+------------+-------+
| student_id | score |
+------------+-------+
| 1          | 89    |
| 2          | 88    |
+------------+-------+
California table:
+------------+-------+
| student_id | score |
+------------+-------+
| 2          | 90    |
| 3          | 87    |
+------------+-------+
Output: 
+-----------------------+
| winner                |
+-----------------------+
| California University |
+-----------------------+
Explanation:
New York University has 0 excellent students, and California University has 1 excellent student.

Example 3:

Input: 
NewYork table:
+------------+-------+
| student_id | score |
+------------+-------+
| 1          | 89    |
| 2          | 90    |
+------------+-------+
California table:
+------------+-------+
| student_id | score |
+------------+-------+
| 2          | 87    |
| 3          | 99    |
+------------+-------+
Output: 
+-----------+
| winner    |
+-----------+
| No Winner |
+-----------+
Explanation:
Both New York University and California University have 1 excellent student.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS NEWYORK;
DROP TABLE IF EXISTS CALIFORNIA;
GO
CREATE TABLE NEWYORK (
    STUDENT_ID INT,
    SCORE INT
);
GO
CREATE TABLE CALIFORNIA (
    STUDENT_ID INT,
    SCORE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO NEWYORK VALUES
(1, 90),
(2, 87);
GO
INSERT INTO CALIFORNIA VALUES
(2, 89),
(3, 88);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM NEWYORK ORDER BY STUDENT_ID;
SELECT * FROM CALIFORNIA ORDER BY STUDENT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH NYU_CTE AS (
    SELECT COUNT(*) AS CNT FROM NEWYORK WHERE SCORE >= 90
), CU_CTE AS (
    SELECT COUNT(*) AS CNT FROM CALIFORNIA WHERE SCORE >= 90
)
SELECT
    (CASE
     WHEN N.CNT > C.CNT THEN 'NEW YORK UNIVERSITY'
     WHEN N.CNT < C.CNT THEN 'CALIFORNIA UNIVERSITY'
     ELSE 'NO WINNER'
     END) AS WINNER
FROM NYU_CTE N, CU_CTE C;
```

# [2082. The Number of Rich Customers](https://leetcode.com/problems/the-number-of-rich-customers/)
```
Table: Store
+-------------+------+
| Column Name | Type |
+-------------+------+
| bill_id     | int  |
| customer_id | int  |
| amount      | int  |
+-------------+------+
bill_id is the primary key (column with unique values) for this table.
Each row contains information about the amount of one bill and the customer associated with it.

Write a solution to report the number of customers who had at least one bill with an amount strictly greater than 500.

The result format is in the following example.

Example 1:

Input: 
Store table:
+---------+-------------+--------+
| bill_id | customer_id | amount |
+---------+-------------+--------+
| 6       | 1           | 549    |
| 8       | 1           | 834    |
| 4       | 2           | 394    |
| 11      | 3           | 657    |
| 13      | 3           | 257    |
+---------+-------------+--------+
Output: 
+------------+
| rich_count |
+------------+
| 2          |
+------------+
Explanation: 
Customer 1 has two bills with amounts strictly greater than 500.
Customer 2 does not have any bills with an amount strictly greater than 500.
Customer 3 has one bill with an amount strictly greater than 500.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS STORE;
GO
CREATE TABLE STORE (
    BILL_ID INT,
    CUSTOMER_ID INT,
    AMOUNT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO STORE VALUES
(6, 1, 549),
(8, 1, 834),
(4, 2, 394),
(11, 3, 657),
(13, 3, 257);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM STORE ORDER BY BILL_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    COUNT(DISTINCT(CUSTOMER_ID)) AS RICH_COUNT
FROM
    STORE
WHERE
    AMOUNT > 500;
```

# [2205. The Number of Users That Are Eligible for Discount](https://leetcode.com/problems/the-number-of-users-that-are-eligible-for-discount/)
```
Table: Purchases
+-------------+----------+
| Column Name | Type     |
+-------------+----------+
| user_id     | int      |
| time_stamp  | datetime |
| amount      | int      |
+-------------+----------+
(user_id, time_stamp) is the primary key (combination of columns with unique values) for this table.
Each row contains information about the purchase time and the amount paid for the user with ID user_id.

A user is eligible for a discount if they had a purchase in the inclusive interval of time [startDate, endDate] with at least minAmount amount. To convert the dates to times, both dates should be considered as the start of the day (i.e., endDate = 2022-03-05 should be considered as the time 2022-03-05 00:00:00).

Write a solution to report the number of users that are eligible for a discount.

The result format is in the following example.

Example 1:

Input: 
Purchases table:
+---------+---------------------+--------+
| user_id | time_stamp          | amount |
+---------+---------------------+--------+
| 1       | 2022-04-20 09:03:00 | 4416   |
| 2       | 2022-03-19 19:24:02 | 678    |
| 3       | 2022-03-18 12:03:09 | 4523   |
| 3       | 2022-03-30 09:43:42 | 626    |
+---------+---------------------+--------+
startDate = 2022-03-08, endDate = 2022-03-20, minAmount = 1000
Output: 
+----------+
| user_cnt |
+----------+
| 1        |
+----------+
Explanation:
Out of the three users, only User 3 is eligible for a discount.
 - User 1 had one purchase with at least minAmount amount, but not within the time interval.
 - User 2 had one purchase within the time interval, but with less than minAmount amount.
 - User 3 is the only user who had a purchase that satisfies both conditions.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PURCHASES;
GO
CREATE TABLE PURCHASES (
    USER_ID INT,
    TIME_STAMP DATETIME,
    AMOUNT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PURCHASES VALUES
(1, '2022-04-20 09:03:00', 4416),
(2, '2022-03-19 19:24:02', 678),
(3, '2022-03-18 12:03:09', 4523),
(3, '2022-03-30 09:43:42', 626);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PURCHASES ORDER BY USER_ID, TIME_STAMP;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
DECLARE @START_DATE DATE;
DECLARE @END_DATE DATE;
DECLARE @MIN_AMOUNT DECIMAL(10,2);

SET @START_DATE = '2022-03-08';
SET @END_DATE = '2022-03-20';
SET @MIN_AMOUNT = 1000;

SELECT 
  COUNT(DISTINCT USER_ID) AS USER_CNT 
FROM 
  PURCHASES 
WHERE 
  TIME_STAMP BETWEEN @START_DATE 
  AND @END_DATE 
  AND AMOUNT >= @MIN_AMOUNT;
```

# [2230. The Users That Are Eligible for Discount](https://leetcode.com/problems/the-users-that-are-eligible-for-discount/)
```
Description
Table: Purchases
+-------------+----------+
| Column Name | Type     |
+-------------+----------+
| user_id     | int      |
| time_stamp  | datetime |
| amount      | int      |
+-------------+----------+
(user_id, time_stamp) is the primary key (combination of columns with unique values) for this table.
Each row contains information about the purchase time and the amount paid for the user with ID user_id.

A user is eligible for a discount if they had a purchase in the inclusive interval of time [startDate, endDate] with at least minAmount amount. To convert the dates to times, both dates should be considered as the start of the day (i.e., endDate = 2022-03-05 should be considered as the time 2022-03-05 00:00:00).

Write a solution to report the IDs of the users that are eligible for a discount.

Return the result table ordered by user_id.

The result format is in the following example.

Example 1:

Input:
Purchases table:
+---------+---------------------+--------+
| user_id | time_stamp          | amount |
+---------+---------------------+--------+
| 1       | 2022-04-20 09:03:00 | 4416   |
| 2       | 2022-03-19 19:24:02 | 678    |
| 3       | 2022-03-18 12:03:09 | 4523   |
| 3       | 2022-03-30 09:43:42 | 626    |
+---------+---------------------+--------+
startDate = 2022-03-08, endDate = 2022-03-20, minAmount = 1000
Output:
+---------+
| user_id |
+---------+
| 3       |
+---------+
Explanation:
Out of the three users, only User 3 is eligible for a discount.
 - User 1 had one purchase with at least minAmount amount, but not within the time interval.
 - User 2 had one purchase within the time interval, but with less than minAmount amount.
 - User 3 is the only user who had a purchase that satisfies both conditions.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PURCHASES;
GO
CREATE TABLE PURCHASES (
    USER_ID INT,
    TIME_STAMP DATETIME,
    AMOUNT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PURCHASES VALUES
(1, '2022-04-20 09:03:00', 4416),
(2, '2022-03-19 19:24:02', 678),
(3, '2022-03-18 12:03:09', 4523),
(3, '2022-03-30 09:43:42', 626);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PURCHASES ORDER BY USER_ID, TIME_STAMP;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
DECLARE @START_DATE DATE;
DECLARE @END_DATE DATE;
DECLARE @MIN_AMOUNT DECIMAL(10,2);

SET @START_DATE = '2022-03-08';
SET @END_DATE = '2022-03-20';
SET @MIN_AMOUNT = 1000;

SELECT DISTINCT
       USER_ID
FROM PURCHASES
WHERE TIME_STAMP BETWEEN @START_DATE AND @END_DATE
  AND AMOUNT >= @MIN_AMOUNT
ORDER BY USER_ID;
```

# [2329. Product Sales Analysis V](https://leetcode.com/problems/product-sales-analysis-v/)
```
Table: Sales
+-------------+-------+
| Column Name | Type  |
+-------------+-------+
| sale_id     | int   |
| product_id  | int   |
| user_id     | int   |
| quantity    | int   |
+-------------+-------+
sale_id contains unique values.
product_id is a foreign key (column with unique values) to Product table.
Each row of this table shows the ID of the product and the quantity purchased by a user.

Table: Product
+-------------+------+
| Column Name | Type |
+-------------+------+
| product_id  | int  |
| price       | int  |
+-------------+------+
product_id contains unique values.
Each row of this table indicates the price of each product.

Write a solution to report the spending of each user.

Return the resulting table ordered by spending in descending order. In case of a tie, order them by user_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Sales table:
+---------+------------+---------+----------+
| sale_id | product_id | user_id | quantity |
+---------+------------+---------+----------+
| 1       | 1          | 101     | 10       |
| 2       | 2          | 101     | 1        |
| 3       | 3          | 102     | 3        |
| 4       | 3          | 102     | 2        |
| 5       | 2          | 103     | 3        |
+---------+------------+---------+----------+
Product table:
+------------+-------+
| product_id | price |
+------------+-------+
| 1          | 10    |
| 2          | 25    |
| 3          | 15    |
+------------+-------+
Output: 
+---------+----------+
| user_id | spending |
+---------+----------+
| 101     | 125      |
| 102     | 75       |
| 103     | 75       |
+---------+----------+
Explanation: 
User 101 spent 10 * 10 + 1 * 25 = 125.
User 102 spent 3 * 15 + 2 * 15 = 75.
User 103 spent 3 * 25 = 75.
Users 102 and 103 spent the same amount and we break the tie by their ID while user 101 is on the top.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS SALES;
DROP TABLE IF EXISTS PRODUCT;
GO
CREATE TABLE SALES (
    SALE_ID INT,
    PRODUCT_ID INT,
    USER_ID INT,
    QUANTITY INT
);
GO
CREATE TABLE PRODUCT (
    PRODUCT_ID INT,
    PRICE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALES VALUES
(1, 1, 101, 10),
(2, 2, 101, 1),
(3, 3, 102, 3),
(4, 3, 102, 2),
(5, 2, 103, 3);
GO
INSERT INTO PRODUCT VALUES
(1, 10),
(2, 25),
(3, 15);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALES ORDER BY SALE_ID;
SELECT * FROM PRODUCT ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    S.USER_ID,
    SUM(S.QUANTITY * P.PRICE) AS SPENDING
FROM
    SALES AS S
JOIN
    PRODUCT AS P ON S.PRODUCT_ID = P.PRODUCT_ID
GROUP BY
    S.USER_ID
ORDER BY
    SPENDING DESC, S.USER_ID;
```

# [2339. All the Matches of the League](https://leetcode.com/problems/all-the-matches-of-the-league/)
```
Table: Teams
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| team_name   | varchar |
+-------------+---------+
team_name is the column with unique values of this table.
Each row of this table shows the name of a team.

Write a solution to report all the possible matches of the league. Note that every two teams play two matches with each other,  
with one team being the home_team once and the other time being the away_team.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Teams table:
+-------------+
| team_name   |
+-------------+
| Leetcode FC |
| Ahly SC     |
| Real Madrid |
+-------------+
Output: 
+-------------+-------------+
| home_team   | away_team   |
+-------------+-------------+
| Real Madrid | Leetcode FC |
| Real Madrid | Ahly SC     |
| Leetcode FC | Real Madrid |
| Leetcode FC | Ahly SC     |
| Ahly SC     | Real Madrid |
| Ahly SC     | Leetcode FC |
+-------------+-------------+
Explanation: All the matches of the league are shown in the table.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TEAMS;
GO
CREATE TABLE TEAMS (
    TEAM_NAME VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TEAMS VALUES
('Leetcode FC'),
('Ahly SC'),
('Real Madrid');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TEAMS;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    T1.TEAM_NAME AS HOME_TEAM,
    T2.TEAM_NAME AS AWAY_TEAM
FROM
    TEAMS AS T1
CROSS JOIN
    TEAMS AS T2
WHERE
    T1.TEAM_NAME != T2.TEAM_NAME;
```

# [2356. Number of Unique Subjects Taught by Each Teacher](https://leetcode.com/problems/number-of-unique-subjects-taught-by-each-teacher/)
```
Table: Teacher
+-------------+------+
| Column Name | Type |
+-------------+------+
| teacher_id  | int  |
| subject_id  | int  |
| dept_id     | int  |
+-------------+------+
(subject_id, dept_id) is the primary key (combinations of columns with unique values) of this table.
Each row in this table indicates that the teacher with teacher_id teaches the subject subject_id in the department dept_id.

Write a solution to calculate the number of unique subjects each teacher teaches in the university.

Return the result table in any order.

The result format is shown in the following example.

Example 1:

Input: 
Teacher table:
+------------+------------+---------+
| teacher_id | subject_id | dept_id |
+------------+------------+---------+
| 1          | 2          | 3       |
| 1          | 2          | 4       |
| 1          | 3          | 3       |
| 2          | 1          | 1       |
| 2          | 2          | 1       |
| 2          | 3          | 1       |
| 2          | 4          | 1       |
+------------+------------+---------+
Output:  
+------------+-----+
| teacher_id | cnt |
+------------+-----+
| 1          | 2   |
| 2          | 4   |
+------------+-----+
Explanation: 
Teacher 1:
  - They teach subject 2 in departments 3 and 4.
  - They teach subject 3 in department 3.
Teacher 2:
  - They teach subject 1 in department 1.
  - They teach subject 2 in department 1.
  - They teach subject 3 in department 1.
  - They teach subject 4 in department 1.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TEACHER;
GO
CREATE TABLE TEACHER (
    TEACHER_ID INT,
    SUBJECT_ID INT,
    DEPT_ID INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TEACHER VALUES
(1, 2, 3),
(1, 2, 4),
(1, 3, 3),
(2, 1, 1),
(2, 2, 1),
(2, 3, 1),
(2, 4, 1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TEACHER ORDER BY TEACHER_ID, SUBJECT_ID, DEPT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    TEACHER_ID,
    COUNT(DISTINCT SUBJECT_ID) AS CNT
FROM
    TEACHER
GROUP BY
    TEACHER_ID;
```

# [2377. Sort the Olympic Table](https://leetcode.com/problems/sort-the-olympic-table/)
```
Table: Olympic
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| country       | varchar |
| gold_medals   | int     |
| silver_medals | int     |
| bronze_medals | int     |
+---------------+---------+
In SQL, country is the primary key for this table.
Each row in this table shows a country name and the number of gold, silver, and bronze medals it won in the Olympic games.

The Olympic table is sorted according to the following rules:

- The country with more gold medals comes first.
- If there is a tie in the gold medals, the country with more silver medals comes first.
- If there is a tie in the silver medals, the country with more bronze medals comes first.
- If there is a tie in the bronze medals, the countries with the tie are sorted in ascending order lexicographically.

Write a solution to sort the Olympic table.

The result format is shown in the following example.

Example 1:

Input: 
Olympic table:
+-------------+-------------+---------------+---------------+
| country     | gold_medals | silver_medals | bronze_medals |
+-------------+-------------+---------------+---------------+
| China       | 10          | 10            | 20            |
| South Sudan | 0           | 0             | 1             |
| USA         | 10          | 10            | 20            |
| Israel      | 2           | 2             | 3             |
| Egypt       | 2           | 2             | 2             |
+-------------+-------------+---------------+---------------+
Output: 
+-------------+-------------+---------------+---------------+
| country     | gold_medals | silver_medals | bronze_medals |
+-------------+-------------+---------------+---------------+
| China       | 10          | 10            | 20            |
| USA         | 10          | 10            | 20            |
| Israel      | 2           | 2             | 3             |
| Egypt       | 2           | 2             | 2             |
| South Sudan | 0           | 0             | 1             |
+-------------+-------------+---------------+---------------+
Explanation: 
- The tie between China and USA is broken by their lexicographical names. Since "China" is lexicographically smaller than "USA", it comes first.
- Israel comes before Egypt because it has more bronze medals.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS OLYMPIC;
GO
CREATE TABLE OLYMPIC (
    COUNTRY VARCHAR(50),
    GOLD_MEDALS INT,
    SILVER_MEDALS INT,
    BRONZE_MEDALS INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO OLYMPIC VALUES
('China', 10, 10, 20),
('South Sudan', 0, 0, 1),
('USA', 10, 10, 20),
('Israel', 2, 2, 3),
('Egypt', 2, 2, 2);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM OLYMPIC;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  COUNTRY,
  GOLD_MEDALS,
  SILVER_MEDALS,
  BRONZE_MEDALS
FROM OLYMPIC
ORDER BY
  GOLD_MEDALS DESC,
  SILVER_MEDALS DESC,
  BRONZE_MEDALS DESC,
  COUNTRY;
```

# [2480. Form a Chemical Bond](https://leetcode.com/problems/form-a-chemical-bond/)
```
Table: Elements
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| symbol      | varchar |
| type        | enum    |
| electrons   | int     |
+-------------+---------+
symbol is the primary key (column with unique values) for this table.
Each row of this table contains information of one element.
type is an ENUM (category) of type ('Metal', 'Nonmetal', 'Noble')
 - If type is Noble, electrons is 0.
 - If type is Metal, electrons is the number of electrons that one atom of this element can give.
 - If type is Nonmetal, electrons is the number of electrons that one atom of this element needs.

Two elements can form a bond if one of them is 'Metal' and the other is 'Nonmetal'.

Write a solution to find all the pairs of elements that can form a bond.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Elements table:
+--------+----------+-----------+
| symbol | type     | electrons |
+--------+----------+-----------+
| He     | Noble    | 0         |
| Na     | Metal    | 1         |
| Ca     | Metal    | 2         |
| La     | Metal    | 3         |
| Cl     | Nonmetal | 1         |
| O      | Nonmetal | 2         |
| N      | Nonmetal | 3         |
+--------+----------+-----------+
Output: 
+-------+----------+
| metal | nonmetal |
+-------+----------+
| La    | Cl       |
| Ca    | Cl       |
| Na    | Cl       |
| La    | O        |
| Ca    | O        |
| Na    | O        |
| La    | N        |
| Ca    | N        |
| Na    | N        |
+-------+----------+
Explanation: 
Metal elements are La, Ca, and Na.
Nonmeal elements are Cl, O, and N.
Each Metal element pairs with a Nonmetal element in the output table.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ELEMENTS;
GO
CREATE TABLE ELEMENTS (
    SYMBOL VARCHAR(10),
    TYPE VARCHAR(20),
    ELECTRONS INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ELEMENTS VALUES
('He', 'Noble', 0),
('Na', 'Metal', 1),
('Ca', 'Metal', 2),
('La', 'Metal', 3),
('Cl', 'Nonmetal', 1),
('O', 'Nonmetal', 2),
('N', 'Nonmetal', 3);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ELEMENTS;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    A.SYMBOL AS METAL,
    B.SYMBOL AS NONMETAL
FROM
    ELEMENTS AS A
CROSS JOIN
    ELEMENTS AS B
WHERE
    A.TYPE = 'Metal' AND B.TYPE = 'Nonmetal';
```

# [2504. Concatenate the Name and the Profession](https://leetcode.com/problems/concatenate-the-name-and-the-profession/)
```
Table: Person
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| person_id   | int     |
| name        | varchar |
| profession  | ENUM    |
+-------------+---------+
person_id is the primary key (column with a unique value) for this table.
Each row in this table contains a person's ID, name, and profession.
The profession column in an enum of the type ('Doctor', 'Singer', 'Actor', 'Player', 'Engineer', or 'Lawyer')

Write a solution to report each person's name followed by the first letter of their profession enclosed in parentheses.

Return the result table ordered by person_id in descending order.

The result format is shown in the following example.

Example 1:

Input: 
Person table:
+-----------+-------+------------+
| person_id | name  | profession |
+-----------+-------+------------+
| 1         | Alex  | Singer     |
| 3         | Alice | Actor      |
| 2         | Bob   | Player     |
| 4         | Messi | Doctor     |
| 6         | Tyson | Engineer   |
| 5         | Meir  | Lawyer     |
+-----------+-------+------------+
Output: 
+-----------+----------+
| person_id | name     |
+-----------+----------+
| 6         | Tyson(E) |
| 5         | Meir(L)  |
| 4         | Messi(D) |
| 3         | Alice(A) |
| 2         | Bob(P)   |
| 1         | Alex(S)  |
+-----------+----------+
Explanation: Note that there should not be any white space between the name and the first letter of the profession.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PERSON;
GO
CREATE TABLE PERSON (
    PERSON_ID INT,
    NAME VARCHAR(50),
    PROFESSION VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PERSON VALUES
(1, 'Alex', 'Singer'),
(3, 'Alice', 'Actor'),
(2, 'Bob', 'Player'),
(4, 'Messi', 'Doctor'),
(6, 'Tyson', 'Engineer'),
(5, 'Meir', 'Lawyer');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PERSON ORDER BY PERSON_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    PERSON_ID,
    CONCAT(NAME, '(', SUBSTRING(PROFESSION, 1, 1), ')') AS NAME
FROM
    PERSON
ORDER BY
    PERSON_ID DESC;
```

# [2668. Find Latest Salaries](https://leetcode.com/problems/find-latest-salaries/)
```
Table: Salary
+---------------+---------+ 
| Column Name   | Type    | 
+---------------+---------+ 
| emp_id        | int     | 
| firstname     | varchar |
| lastname      | varchar |
| salary        | varchar |
| department_id | varchar |
+---------------+---------+
(emp_id, salary) is the primary key (combination of columns with unique values) for this table.
Each row contains employees details and their yearly salaries, however, some of the records are old and contain outdated salary information. 

Write a solution to find the current salary of each employee assuming that salaries increase each year. Output their emp_id, firstname, lastname, salary, and department_id.

Return the result table ordered by emp_id in ascending order.

The result format is in the following example.

Example 1:

Input:
Salary table:
+--------+-----------+----------+--------+---------------+
| emp_id | firstname | lastname | salary | department_id |
+--------+-----------+----------+--------+---------------+ 
| 1      | Todd      | Wilson   | 110000 | D1006         |
| 1      | Todd      | Wilson   | 106119 | D1006         | 
| 2      | Justin    | Simon    | 128922 | D1005         | 
| 2      | Justin    | Simon    | 130000 | D1005         | 
| 3      | Kelly     | Rosario  | 42689  | D1002         | 
| 4      | Patricia  | Powell   | 162825 | D1004         |
| 4      | Patricia  | Powell   | 170000 | D1004         |
| 5      | Sherry    | Golden   | 44101  | D1002         | 
| 6      | Natasha   | Swanson  | 79632  | D1005         | 
| 6      | Natasha   | Swanson  | 90000  | D1005         |
+--------+-----------+----------+--------+---------------+
Output:
+--------+-----------+----------+--------+---------------+
| emp_id | firstname | lastname | salary | department_id |
+--------+-----------+----------+--------+---------------+ 
| 1      | Todd      | Wilson   | 110000 | D1006         |
| 2      | Justin    | Simon    | 130000 | D1005         | 
| 3      | Kelly     | Rosario  | 42689  | D1002         | 
| 4      | Patricia  | Powell   | 170000 | D1004         |
| 5      | Sherry    | Golden   | 44101  | D1002         | 
| 6      | Natasha   | Swanson  | 90000  | D1005         |
+--------+-----------+----------+--------+---------------+

Explanation:
- emp_id 1 has two records with a salary of 110000, 106119 out of these 110000 is an updated salary (Assuming salary is increasing each year)
- emp_id 2 has two records with a salary of 128922, 130000 out of these 130000 is an updated salary.
- emp_id 3 has only one salary record so that is already an updated salary.
- emp_id 4 has two records with a salary of 162825, 170000 out of these 170000 is an updated salary.
- emp_id 5 has only one salary record so that is already an updated salary.
- emp_id 6 has two records with a salary of 79632, 90000 out of these 90000 is an updated salary.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SALARY;
GO
CREATE TABLE SALARY (
    EMP_ID INT,
    FIRSTNAME VARCHAR(50),
    LASTNAME VARCHAR(50),
    SALARY INT,
    DEPARTMENT_ID VARCHAR(10)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALARY VALUES
(1, 'Todd', 'Wilson', 110000, 'D1006'),
(1, 'Todd', 'Wilson', 106119, 'D1006'),
(2, 'Justin', 'Simon', 128922, 'D1005'),
(2, 'Justin', 'Simon', 130000, 'D1005'),
(3, 'Kelly', 'Rosario', 42689, 'D1002'),
(4, 'Patricia', 'Powell', 162825, 'D1004'),
(4, 'Patricia', 'Powell', 170000, 'D1004'),
(5, 'Sherry', 'Golden', 44101, 'D1002'),
(6, 'Natasha', 'Swanson', 79632, 'D1005'),
(6, 'Natasha', 'Swanson', 90000, 'D1005');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALARY ORDER BY EMP_ID, SALARY;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    EMP_ID,
    FIRSTNAME,
    LASTNAME,
    MAX(SALARY) AS SALARY,
    DEPARTMENT_ID
FROM
    SALARY
GROUP BY
    EMP_ID,
    FIRSTNAME,
    LASTNAME,
    DEPARTMENT_ID
ORDER BY
    EMP_ID;
```

# [2669. Count Artist Occurrences On Spotify Ranking List](https://leetcode.com/problems/count-artist-occurrences-on-spotify-ranking-list/)
```
Table: Spotify
+-------------+---------+ 
| Column Name | Type    | 
+-------------+---------+ 
| id          | int     | 
| track_name  | varchar |
| artist      | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row contains an id, track_name, and artist.

Write a solution to find how many times each artist appeared on the Spotify ranking list.

Return the result table having the artist's name along with the corresponding number of occurrences ordered by occurrence count in descending order. If the occurrences are equal, then it’s ordered by the artist’s name in ascending order.

The result format is in the following example​​​​​.

Example 1:

Input:
Spotify table: 
+---------+--------------------+------------+ 
| id      | track_name         | artist     |  
+---------+--------------------+------------+
| 303651  | Heart Won't Forget | Sia        |
| 1046089 | Shape of you       | Ed Sheeran |
| 33445   | I'm the one        | DJ Khalid  |
| 811266  | Young Dumb & Broke | DJ Khalid  | 
| 505727  | Happier            | Ed Sheeran |
+---------+--------------------+------------+ 
Output:
+------------+-------------+
| artist     | occurrences | 
+------------+-------------+
| DJ Khalid  | 2           |
| Ed Sheeran | 2           |
| Sia        | 1           | 
+------------+-------------+ 

Explanation: The count of occurrences is listed in descending order under the column name "occurrences". If the number of occurrences is the same, the artist's names are sorted in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SPOTIFY;
GO
CREATE TABLE SPOTIFY (
    ID INT,
    TRACK_NAME VARCHAR(100),
    ARTIST VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SPOTIFY VALUES
(303651, 'Heart Won''t Forget', 'Sia'),
(1046089, 'Shape of you', 'Ed Sheeran'),
(33445, 'I''m the one', 'DJ Khalid'),
(811266, 'Young Dumb & Broke', 'DJ Khalid'),
(505727, 'Happier', 'Ed Sheeran');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SPOTIFY ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    ARTIST,
    COUNT(1) AS OCCURRENCES
FROM SPOTIFY
GROUP BY ARTIST
ORDER BY OCCURRENCES DESC, ARTIST;
```

# [2687. Bikes Last Time Used](https://leetcode.com/problems/bikes-last-time-used/)
```
Table: Bikes
+-------------+----------+ 
| Column Name | Type     | 
+-------------+----------+ 
| ride_id     | int      | 
| bike_number | int      | 
| start_time  | datetime |
| end_time    | datetime |
+-------------+----------+
ride_id column contains unique values.
Each row contains a ride information that includes ride_id, bike number, start and end time of the ride.
It is guaranteed that start_time and end_time are valid datetime values.

Write a solution to find the last time when each bike was used.

Return the result table ordered by the bikes that were most recently used. 

The result format is in the following example.

Example 1:

Input:
Bikes table:
+---------+-------------+---------------------+---------------------+ 
| ride_id | bike_number | start_time          | end_time            |  
+---------+-------------+---------------------+---------------------+
| 1       | W00576      | 2012-03-25 11:30:00 | 2012-03-25 12:40:00 |
| 2       | W00300      | 2012-03-25 10:30:00 | 2012-03-25 10:50:00 |
| 3       | W00455      | 2012-03-26 14:30:00 | 2012-03-26 17:40:00 |
| 4       | W00455      | 2012-03-25 12:30:00 | 2012-03-25 13:40:00 |
| 5       | W00576      | 2012-03-25 08:10:00 | 2012-03-25 09:10:00 |
| 6       | W00576      | 2012-03-28 02:30:00 | 2012-03-28 02:50:00 |
+---------+-------------+---------------------+---------------------+ 
Output:
+-------------+---------------------+ 
| bike_number | end_time            |  
+-------------+---------------------+
| W00576      | 2012-03-28 02:50:00 |
| W00455      | 2012-03-26 17:40:00 |
| W00300      | 2012-03-25 10:50:00 |
+-------------+---------------------+ 
Explanation: 
bike with number W00576 has three rides, out of that, most recent ride is with ride_id 6 which ended on 2012-03-28 02:50:00.
bike with number W00300 has only 1 ride so we will include end_time in output directly. 
bike with number W00455 has two rides, out of that, most recent ride is with ride_id 3 which ended on 2012-03-26 17:40:00. 
Returning output in order by the bike that were most recently used.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS BIKES;
GO
CREATE TABLE BIKES (
    RIDE_ID INT,
    BIKE_NUMBER VARCHAR(20),
    START_TIME DATETIME,
    END_TIME DATETIME
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO BIKES VALUES
(1, 'W00576', '2012-03-25 11:30:00', '2012-03-25 12:40:00'),
(2, 'W00300', '2012-03-25 10:30:00', '2012-03-25 10:50:00'),
(3, 'W00455', '2012-03-26 14:30:00', '2012-03-26 17:40:00'),
(4, 'W00455', '2012-03-25 12:30:00', '2012-03-25 13:40:00'),
(5, 'W00576', '2012-03-25 08:10:00', '2012-03-25 09:10:00'),
(6, 'W00576', '2012-03-28 02:30:00', '2012-03-28 02:50:00');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM BIKES ORDER BY RIDE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    BIKE_NUMBER,
    MAX(END_TIME) AS END_TIME
FROM BIKES
GROUP BY BIKE_NUMBER
ORDER BY END_TIME DESC;
```

# [2837. Total Traveled Distance](https://leetcode.com/problems/total-traveled-distance/)
```
Table: Users
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| user_id     | int     |
| name        | varchar |
+-------------+---------+
user_id is the column with unique values for this table.
Each row of this table contains user id and name.

Table: Rides
+--------------+------+
| Column Name  | Type |
+--------------+------+
| ride_id      | int  |
| user_id      | int  | 
| distance     | int  |
+--------------+------+
ride_id is the column of unique values for this table.
Each row of this table contains ride id, user id, and traveled distance.

Write a solution to calculate the distance traveled by each user. If there is a user who hasn't completed any rides, then their distance should be considered as 0. Output the user_id, name and total traveled distance.

Return the result table ordered by user_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Users table:
+---------+---------+
| user_id | name    |
+---------+---------+
| 17      | Addison |
| 14      | Ethan   |
| 4       | Michael |
| 2       | Avery   |
| 10      | Eleanor |
+---------+---------+
Rides table:
+---------+---------+----------+
| ride_id | user_id | distance |
+---------+---------+----------+
| 72      | 17      | 160      |
| 42      | 14      | 161      |
| 45      | 4       | 59       |
| 32      | 2       | 197      |
| 15      | 4       | 357      |
| 56      | 2       | 196      |
| 10      | 14      | 25       |
+---------+---------+----------+
Output: 
+---------+---------+-------------------+
| user_id | name    | traveled distance |
+---------+---------+-------------------+
| 2       | Avery   | 393               |
| 4       | Michael | 416               |
| 10      | Eleanor | 0                 |
| 14      | Ethan   | 186               |
| 17      | Addison | 160               |
+---------+---------+-------------------+
Explanation: 
-  User id 2 completed two journeys of 197 and 196, resulting in a combined travel distance of 393.
-  User id 4 completed two journeys of 59 and 357, resulting in a combined travel distance of 416.
-  User id 14 completed two journeys of 161 and 25, resulting in a combined travel distance of 186.
-  User id 16 completed only one journey of 160.
-  User id 10 did not complete any journeys, thus the total travel distance remains at 0.
Returning the table orderd by user_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS RIDES;
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    USER_ID INT,
    NAME VARCHAR(50)
);
GO
CREATE TABLE RIDES (
    RIDE_ID INT,
    USER_ID INT,
    DISTANCE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(17, 'Addison'),
(14, 'Ethan'),
(4, 'Michael'),
(2, 'Avery'),
(10, 'Eleanor');
GO
INSERT INTO RIDES VALUES
(72, 17, 160),
(42, 14, 161),
(45, 4, 59),
(32, 2, 197),
(15, 4, 357),
(56, 2, 196),
(10, 14, 25);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY USER_ID;
SELECT * FROM RIDES ORDER BY RIDE_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  U.USER_ID,
  U.NAME,
  SUM(ISNULL(R.DISTANCE, 0)) AS TOTAL_TRAVELED_DISTANCE
FROM
  USERS U
  LEFT JOIN RIDES R ON U.USER_ID = R.USER_ID
GROUP BY U.USER_ID,U.NAME
ORDER BY U.USER_ID;
```

# [2853. Highest Salaries Difference](https://leetcode.com/problems/highest-salaries-difference/)
```
Table: Salaries
+-------------+---------+ 
| Column Name | Type    | 
+-------------+---------+ 
| emp_name    | varchar | 
| department  | varchar | 
| salary      | int     |
+-------------+---------+
(emp_name, department) is the primary key for this table.
Each row of this table contains emp_name, department and salary. There will be at least one entry for the engineering and marketing departments.

Write an SQL query to calculate the difference between the highest salaries in the marketing and engineering department. Output the absolute difference in salaries.
Return the result table.

The query result format is in the following example.
Example 1:

Input: 
Salaries table:
+----------+-------------+--------+
| emp_name | department  | salary |
+----------+-------------+--------+
| Kathy    | Engineering | 50000  |
| Roy      | Marketing   | 30000  |
| Charles  | Engineering | 45000  |
| Jack     | Engineering | 85000  | 
| Benjamin | Marketing   | 34000  |
| Anthony  | Marketing   | 42000  |
| Edward   | Engineering | 102000 |
| Terry    | Engineering | 44000  |
| Evelyn   | Marketing   | 53000  |
| Arthur   | Engineering | 32000  |
+----------+-------------+--------+
Output: 
+-------------------+
| salary_difference | 
+-------------------+
| 49000             | 
+-------------------+
Explanation: 
- The Engineering and Marketing departments have the highest salaries of 102,000 and 53,000, respectively. Resulting in an absolute difference of 49,000.
Solutions
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SALARIES;
GO
CREATE TABLE SALARIES (
    EMP_NAME VARCHAR(50),
    DEPARTMENT VARCHAR(50),
    SALARY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALARIES VALUES
('Kathy', 'Engineering', 50000),
('Roy', 'Marketing', 30000),
('Charles', 'Engineering', 45000),
('Jack', 'Engineering', 85000),
('Benjamin', 'Marketing', 34000),
('Anthony', 'Marketing', 42000),
('Edward', 'Engineering', 102000),
('Terry', 'Engineering', 44000),
('Evelyn', 'Marketing', 53000),
('Arthur', 'Engineering', 32000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALARIES ORDER BY DEPARTMENT, EMP_NAME;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  MAX(CASE WHEN DEPARTMENT = 'Engineering' THEN SALARY ELSE 0 END) - 
  MAX(CASE WHEN DEPARTMENT = 'Marketing' THEN SALARY ELSE 0 END) AS SALARY_DIFFERENCE
FROM
  SALARIES;
```

# [2985. Calculate Compressed Mean](https://leetcode.com/problems/calculate-compressed-mean/)
```
Table: Orders
+-------------------+------+
| Column Name       | Type |
+-------------------+------+
| order_id          | int  |
| item_count        | int  |
| order_occurrences | int  |
+-------------------+------+
order_id is column of unique values for this table.
This table contains order_id, item_count, and order_occurrences.

Write a solution to calculate the average number of items per order, rounded to 2 decimal places.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Orders table:
+----------+------------+-------------------+
| order_id | item_count | order_occurrences | 
+----------+------------+-------------------+
| 10       | 1          | 500               | 
| 11       | 2          | 1000              |     
| 12       | 3          | 800               |  
| 13       | 4          | 1000              | 
+----------+------------+-------------------+
Output
+-------------------------+
| average_items_per_order | 
+-------------------------+
| 2.70                    |
+-------------------------+
Explanation
The calculation is as follows:
 - Total items: (1 * 500) + (2 * 1000) + (3 * 800) + (4 * 1000) = 8900 
 - Total orders: 500 + 1000 + 800 + 1000 = 3300 
 - Therefore, the average items per order is 8900 / 3300 = 2.70
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
GO
CREATE TABLE ORDERS (
    ORDER_ID INT,
    ITEM_COUNT INT,
    ORDER_OCCURRENCES INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ORDERS VALUES
(10, 1, 500),
(11, 2, 1000),
(12, 3, 800),
(13, 4, 1000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ORDERS ORDER BY ORDER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    ROUND(
        SUM(ITEM_COUNT * ORDER_OCCURRENCES * 1.0) / SUM(ORDER_OCCURRENCES),
        2
    ) AS AVERAGE_ITEMS_PER_ORDER
FROM ORDERS;
```

# [2987. Find Expensive Cities](https://leetcode.com/problems/find-expensive-cities/)
```
Table: Listings

+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| listing_id  | int     |
| city        | varchar |
| price       | int     |
+-------------+---------+
listing_id is column of unique values for this table.
This table contains listing_id, city, and price.

Write a solution to find cities where the average home prices exceed the national average home price.

Return the result table sorted by city in ascending order.

The result format is in the following example.

Example 1:

Input: 
Listings table:
+------------+--------------+---------+
| listing_id | city         | price   | 
+------------+--------------+---------+
| 113        | LosAngeles   | 7560386 | 
| 136        | SanFrancisco | 2380268 |     
| 92         | Chicago      | 9833209 | 
| 60         | Chicago      | 5147582 | 
| 8          | Chicago      | 5274441 |  
| 79         | SanFrancisco | 8372065 | 
| 37         | Chicago      | 7939595 | 
| 53         | LosAngeles   | 4965123 | 
| 178        | SanFrancisco | 999207  | 
| 51         | NewYork      | 5951718 | 
| 121        | NewYork      | 2893760 | 
+------------+--------------+---------+
Output
+------------+
| city       | 
+------------+
| Chicago    | 
| LosAngeles |  
+------------+
Explanation
The national average home price is $6,122,059.45. Among the cities listed:
- Chicago has an average price of $7,048,706.75
- Los Angeles has an average price of $6,277,754.5
- San Francisco has an average price of $3,900,513.33
- New York has an average price of $4,422,739
Only Chicago and Los Angeles have average home prices exceeding the national average. Therefore, these two cities are included in the output table. The output table is sorted in ascending order based on the city names.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS LISTINGS;
GO
CREATE TABLE LISTINGS (
    LISTING_ID INT,
    CITY VARCHAR(50),
    PRICE INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO LISTINGS VALUES
(113, 'LosAngeles', 7560386),
(136, 'SanFrancisco', 2380268),
(92, 'Chicago', 9833209),
(60, 'Chicago', 5147582),
(8, 'Chicago', 5274441),
(79, 'SanFrancisco', 8372065),
(37, 'Chicago', 7939595),
(53, 'LosAngeles', 4965123),
(178, 'SanFrancisco', 999207),
(51, 'NewYork', 5951718),
(121, 'NewYork', 2893760);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM LISTINGS ORDER BY LISTING_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT CITY
FROM LISTINGS
GROUP BY CITY
HAVING AVG(PRICE) > (SELECT AVG(PRICE) FROM LISTINGS)
ORDER BY 1
```

# [2990. Loan Types](https://leetcode.com/problems/loan-types/)
```
Table: Loans
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| loan_id     | int     |
| user_id     | int     |
| loan_type   | varchar |
+-------------+---------+
loan_id is column of unique values for this table.
This table contains loan_id, user_id, and loan_type.

Write a solution to find all distinct user_id's that have at least one Refinance loan type and at least one Mortgage loan type.

Return the result table ordered by user_id in ascending order.

The result format is in the following example.

Example 1:

Input:
Loans table:
+---------+---------+-----------+
| loan_id | user_id | loan_type |
+---------+---------+-----------+
| 683     | 101     | Mortgage  |
| 218     | 101     | AutoLoan  |
| 802     | 101     | Inschool  |
| 593     | 102     | Mortgage  |
| 138     | 102     | Refinance |
| 294     | 102     | Inschool  |
| 308     | 103     | Refinance |
| 389     | 104     | Mortgage  |
+---------+---------+-----------+
Output
+---------+
| user_id | 
+---------+
| 102     | 
+---------+
Explanation
- User_id 101 has three loan types, one of which is a Mortgage. However, this user does not have any loan type categorized as Refinance, so user_id 101 won't be considered.
- User_id 102 possesses three loan types: one for Mortgage and one for Refinance. Hence, user_id 102 will be included in the result.
- User_id 103 has a loan type of Refinance but lacks a Mortgage loan type, so user_id 103 won't be considered.
- User_id 104 has a Mortgage loan type but doesn't have a Refinance loan type, thus, user_id 104 won't be considered.
Output table is ordered by user_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS LOANS;
GO
CREATE TABLE LOANS (
    LOAN_ID INT,
    USER_ID INT,
    LOAN_TYPE VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO LOANS VALUES
(683, 101, 'Mortgage'),
(218, 101, 'AutoLoan'),
(802, 101, 'Inschool'),
(593, 102, 'Mortgage'),
(138, 102, 'Refinance'),
(294, 102, 'Inschool'),
(308, 103, 'Refinance'),
(389, 104, 'Mortgage');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM LOANS ORDER BY USER_ID, LOAN_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  USER_ID
FROM
  LOANS
GROUP BY
  USER_ID
HAVING
  SUM(CASE WHEN LOAN_TYPE = 'REFINANCE' THEN 1 ELSE 0 END) > 0
  AND SUM(CASE WHEN LOAN_TYPE = 'MORTGAGE' THEN 1 ELSE 0 END) > 0
ORDER BY
  USER_ID;
```

# [3051. Find Candidates for Data Scientist Position](https://leetcode.com/problems/find-candidates-for-data-scientist-position/)
```
Table: Candidates
+--------------+---------+ 
| Column Name  | Type    | 
+--------------+---------+ 
| candidate_id | int     | 
| skill        | varchar |
+--------------+---------+
(candidate_id, skill) is the primary key (columns with unique values) for this table.
Each row includes candidate_id and skill.

Write a query to find the candidates best suited for a Data Scientist position. The candidate must be proficient in Python, Tableau, and PostgreSQL.

Return the result table ordered by candidate_id in ascending order.

The result format is in the following example.

Example 1:

Input: 
Candidates table:
+---------------+--------------+
| candidate_id  | skill        | 
+---------------+--------------+
| 123           | Python       |
| 234           | R            | 
| 123           | Tableau      | 
| 123           | PostgreSQL   | 
| 234           | PowerBI      | 
| 234           | SQL Server   | 
| 147           | Python       | 
| 147           | Tableau      | 
| 147           | Java         |
| 147           | PostgreSQL   |
| 256           | Tableau      |
| 102           | DataAnalysis |
+---------------+--------------+
Output: 
+--------------+
| candidate_id |  
+--------------+
| 123          |  
| 147          | 
+--------------+
Explanation: 
- Candidates 123 and 147 possess the necessary skills in Python, Tableau, and PostgreSQL for the data scientist position.
- Candidates 234 and 102 do not possess any of the required skills for this position.
- Candidate 256 has proficiency in Tableau but is missing skills in Python and PostgreSQL.
The output table is sorted by candidate_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CANDIDATES;
GO
CREATE TABLE CANDIDATES (
    CANDIDATE_ID INT,
    SKILL VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CANDIDATES VALUES
(123, 'Python'),
(234, 'R'),
(123, 'Tableau'),
(123, 'PostgreSQL'),
(234, 'PowerBI'),
(234, 'SQL Server'),
(147, 'Python'),
(147, 'Tableau'),
(147, 'Java'),
(147, 'PostgreSQL'),
(256, 'Tableau'),
(102, 'DataAnalysis');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CANDIDATES ORDER BY CANDIDATE_ID, SKILL;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT CANDIDATE_ID
FROM CANDIDATES
WHERE SKILL IN ('Python', 'Tableau', 'PostgreSQL')
GROUP BY CANDIDATE_ID
HAVING COUNT(1) = 3
ORDER BY 1;
```

# [3053. Classifying Triangles by Lengths](https://leetcode.com/problems/classifying-triangles-by-lengths/)
```
Table: Triangles
+-------------+------+ 
| Column Name | Type | 
+-------------+------+ 
| A           | int  | 
| B           | int  |
| C           | int  |
+-------------+------+
(A, B, C) is the primary key for this table.
Each row include the lengths of each of a triangle's three sides.

Write a query to find the type of triangle. Output one of the following for each row:

- Equilateral: It's a triangle with 3 sides of equal length.
- Isosceles: It's a triangle with 2 sides of equal length.
- Scalene: It's a triangle with 3 sides of differing lengths.
- Not A Triangle: The given values of A, B, and C don't form a triangle.

Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Triangles table:
+----+----+----+
| A  | B  | C  |
+----+----+----+
| 20 | 20 | 23 |
| 20 | 20 | 20 |
| 20 | 21 | 22 |
| 13 | 14 | 30 |
+----+----+----+
Output: 
+----------------+
| triangle_type  | 
+----------------+
| Isosceles      | 
| Equilateral    |
| Scalene        |
| Not A Triangle |
+----------------+
Explanation: 
- Values in the first row from an Isosceles triangle, because A = B.
- Values in the second row from an Equilateral triangle, because A = B = C.
- Values in the third row from an Scalene triangle, because A != B != C.
- Values in the fourth row cannot form a triangle, because the combined value of sides A and B is not larger than that of side C.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TRIANGLES;
GO
CREATE TABLE TRIANGLES (
    A INT,
    B INT,
    C INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TRIANGLES VALUES
(20, 20, 23),
(20, 20, 20),
(20, 21, 22),
(13, 14, 30);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TRIANGLES;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  CASE
    WHEN A + B <= C OR A + C <= B OR B + C <= A THEN 'Not a Triangle'
    WHEN A = B AND B = C THEN 'Equilateral'
    WHEN A = B OR B = C OR A = C THEN 'Isosceles'
    ELSE 'Scalene'
  END AS TRIANGLE_TYPE
FROM
  TRIANGLES;
```

# [3059. Find All Unique Email Domains](https://leetcode.com/problems/find-all-unique-email-domains/)
```
Table: Emails
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| email       | varchar |
+-------------+---------+
id is the primary key (column with unique values) for this table.
Each row of this table contains an email. The emails will not contain uppercase letters.

Write a solution to find all unique email domains and count the number of individuals associated with each domain. Consider only those domains that end with .com.

Return the result table orderd by email domains in ascending order.
The result format is in the following example.
Example 1:

Input: 
Emails table:
+-----+-----------------------+
| id  | email                 |
+-----+-----------------------+
| 336 | hwkiy@test.edu        |
| 489 | adcmaf@outlook.com    |
| 449 | vrzmwyum@yahoo.com    |
| 95  | tof@test.edu          |
| 320 | jxhbagkpm@example.org |
| 411 | zxcf@outlook.com      |
+----+------------------------+
Output: 
+--------------+-------+
| email_domain | count |
+--------------+-------+
| outlook.com  | 2     |
| yahoo.com    | 1     |  
+--------------+-------+
Explanation: 
- The valid domains ending with ".com" are only "outlook.com" and "yahoo.com", with respective counts of 2 and 1.
Output table is ordered by email_domains in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS EMAILS;
GO
CREATE TABLE EMAILS (
    ID INT,
    EMAIL VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMAILS VALUES
(336, 'hwkiy@test.edu'),
(489, 'adcmaf@outlook.com'),
(449, 'vrzmwyum@yahoo.com'),
(95, 'tof@test.edu'),
(320, 'jxhbagkpm@example.org'),
(411, 'zxcf@outlook.com');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMAILS ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  SUBSTRING(EMAIL, CHARINDEX('@', EMAIL) + 1, LEN(EMAIL)) AS EMAIL_DOMAIN,
  COUNT(*) AS COUNT
FROM
  EMAILS
WHERE
  EMAIL LIKE '%.com'
GROUP BY
  SUBSTRING(EMAIL, CHARINDEX('@', EMAIL) + 1, LEN(EMAIL))
ORDER BY
  EMAIL_DOMAIN;
```

# [3150. Invalid Tweets II](https://leetcode.com/problems/invalid-tweets-ii/)
```
Table: Tweets
+----------------+---------+
| Column Name    | Type    |
|----------------|---------|
| tweet_id       | int     |
| content        | varchar |
+----------------+---------+
tweet_id is the primary key (column with unique values) for this table.
This table contains all the tweets in a social media app.

Write a solution to find invalid tweets. A tweet is considered invalid if it meets any of the following criteria:

- It exceeds 140 characters in length.
- It has more than 3 mentions.
- It includes more than 3 hashtags.

Return the result table ordered by tweet_id in ascending order.
The result format is in the following example.
Example:

Input:
Tweets table:
+----------+-----------------------------------------------------------------------------------+
| tweet_id | content                                                                           |
+----------+-----------------------------------------------------------------------------------+
| 1        | Traveling, exploring, and living my best life @JaneSmith @SaraJohnson @LisaTaylor |
|          | @MikeBrown #Foodie #Fitness #Learning                                             | 
| 2        | Just had the best dinner with friends! #Foodie #Friends #Fun                      |
| 4        | Working hard on my new project #Work #Goals #Productivity #Fun                    |
+----------+-----------------------------------------------------------------------------------+
  
Output:
+----+
| 1  |
| 4  |
+----+
 
Explanation:
- tweet_id 1 contains 4 mentions.
- tweet_id 4 contains 4 hashtags.
Output table is ordered by tweet_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TWEETS;
GO
CREATE TABLE TWEETS (
    TWEET_ID INT,
    CONTENT VARCHAR(1000)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TWEETS VALUES
(1, 'Traveling, exploring, and living my best life @JaneSmith @SaraJohnson @LisaTaylor @MikeBrown #Foodie #Fitness #Learning'),
(2, 'Just had the best dinner with friends! #Foodie #Friends #Fun'),
(4, 'Working hard on my new project #Work #Goals #Productivity #Fun');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TWEETS ORDER BY TWEET_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  TWEET_ID
FROM
  TWEETS
WHERE
  LEN(CONTENT) > 140
  OR (LEN(CONTENT) - LEN(REPLACE(CONTENT, '@', ''))) > 3
  OR (LEN(CONTENT) - LEN(REPLACE(CONTENT, '#', ''))) > 3
ORDER BY
  TWEET_ID;
```

# [3172. Second Day Verification](https://leetcode.com/problems/second-day-verification/)
```
Table: emails
+-------------+----------+
| Column Name | Type     | 
+-------------+----------+
| email_id    | int      |
| user_id     | int      |
| signup_date | datetime |
+-------------+----------+
(email_id, user_id) is the primary key (combination of columns with unique values) for this table.
Each row of this table contains the email ID, user ID, and signup date.

Table: texts
+---------------+----------+
| Column Name   | Type     | 
+---------------+----------+
| text_id       | int      |
| email_id      | int      |
| signup_action | enum     |
| action_date   | datetime |
+---------------+----------+
(text_id, email_id) is the primary key (combination of columns with unique values) for this table. 
signup_action is an enum type of ('Verified', 'Not Verified'). 
Each row of this table contains the text ID, email ID, signup action, and action date.

Write a Solution to find the user IDs of those who verified their sign-up on the second day.
Return the result table ordered by user_id in ascending order.
The result format is in the following example.

Example:

Input:

emails table:
+----------+---------+---------------------+
| email_id | user_id | signup_date         |
+----------+---------+---------------------+
| 125      | 7771    | 2022-06-14 09:30:00 |
| 433      | 1052    | 2022-07-09 08:15:00 |
| 234      | 7005    | 2022-08-20 10:00:00 |
+----------+---------+---------------------+
texts table:
+---------+----------+--------------+---------------------+
| text_id | email_id | signup_action| action_date         |
+---------+----------+--------------+---------------------+
| 1       | 125      | Verified     | 2022-06-15 08:30:00 |
| 2       | 433      | Not Verified | 2022-07-10 10:45:00 |
| 4       | 234      | Verified     | 2022-08-21 09:30:00 |
+---------+----------+--------------+---------------------+
    
Output:
+---------+
| user_id |
+---------+
| 7005    |
| 7771    |
+---------+
Explanation:

User with user_id 7005 and email_id 234 signed up on 2022-08-20 10:00:00 and verified on second day of the signup.
User with user_id 7771 and email_id 125 signed up on 2022-06-14 09:30:00 and verified on second day of the signup.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS TEXTS;
DROP TABLE IF EXISTS EMAILS;
GO
CREATE TABLE EMAILS (
    EMAIL_ID INT,
    USER_ID INT,
    SIGNUP_DATE DATETIME
);
GO
CREATE TABLE TEXTS (
    TEXT_ID INT,
    EMAIL_ID INT,
    SIGNUP_ACTION VARCHAR(20),
    ACTION_DATE DATETIME
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMAILS VALUES
(125, 7771, '2022-06-14 09:30:00'),
(433, 1052, '2022-07-09 08:15:00'),
(234, 7005, '2022-08-20 10:00:00');
GO
INSERT INTO TEXTS VALUES
(1, 125, 'Verified', '2022-06-15 08:30:00'),
(2, 433, 'Not Verified', '2022-07-10 10:45:00'),
(4, 234, 'Verified', '2022-08-21 09:30:00');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMAILS ORDER BY EMAIL_ID;
SELECT * FROM TEXTS ORDER BY TEXT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
  E.USER_ID
FROM
  EMAILS E
  INNER JOIN TEXTS T ON E.EMAIL_ID = T.EMAIL_ID
WHERE
  T.SIGNUP_ACTION = 'Verified'
  AND DATEDIFF(DAY, E.SIGNUP_DATE, T.ACTION_DATE) = 1
ORDER BY
  E.USER_ID;
```

# [3198. Find Cities in Each State](https://leetcode.com/problems/find-cities-in-each-state/)
```
Table: cities
+-------------+---------+
| Column Name | Type    | 
+-------------+---------+
| state       | varchar |
| city        | varchar |
+-------------+---------+
(state, city) is the primary key (combination of columns with unique values) for this table.
Each row of this table contains the state name and the city name within that state.

Write a solution to find all the cities in each state and combine them into a single comma-separated string.

Return the result table ordered by state and city in ascending order.

The result format is in the following example.

Example:

Input:

cities table:
+-------------+---------------+
| state       | city          |
+-------------+---------------+
| California  | Los Angeles   |
| California  | San Francisco |
| California  | San Diego     |
| Texas       | Houston       |
| Texas       | Austin        |
| Texas       | Dallas        |
| New York    | New York City |
| New York    | Buffalo       |
| New York    | Rochester     |
+-------------+---------------+
Output:
+-------------+---------------------------------------+
| state       | cities                                |
+-------------+---------------------------------------+
| California  | Los Angeles, San Diego, San Francisco |
| New York    | Buffalo, New York City, Rochester     |
| Texas       | Austin, Dallas, Houston               |
+-------------+---------------------------------------+
Explanation:

- California: All cities ("Los Angeles", "San Diego", "San Francisco") are listed in a comma-separated string.
- New York: All cities ("Buffalo", "New York City", "Rochester") are listed in a comma-separated string.
- Texas: All cities ("Austin", "Dallas", "Houston") are listed in a comma-separated string.

Note: The output table is ordered by the state name in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CITIES;
GO
CREATE TABLE CITIES (
    STATE VARCHAR(50),
    CITY VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CITIES VALUES
('California', 'Los Angeles'),
('California', 'San Francisco'),
('California', 'San Diego'),
('Texas', 'Houston'),
('Texas', 'Austin'),
('Texas', 'Dallas'),
('New York', 'New York City'),
('New York', 'Buffalo'),
('New York', 'Rochester');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CITIES ORDER BY STATE, CITY;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    STATE,
    STRING_AGG(CITY, ', ') WITHIN GROUP (ORDER BY CITY) AS CITIES
FROM CITIES
GROUP BY STATE
ORDER BY STATE;
```

# [3246. Premier League Table Ranking](https://leetcode.com/problems/premier-league-table-ranking/)
```
Table: TeamStats
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| team_id          | int     |
| team_name        | varchar |
| matches_played   | int     |
| wins             | int     |
| draws            | int     |
| losses           | int     |
+------------------+---------+
team_id is the unique key for this table.
This table contains team id, team name, matches_played, wins, draws, and losses.

Write a solution to calculate the points and rank for each team in the league. Points are calculated as follows:

- 3 points for a win
- 1 point for a draw
- 0 points for a loss

Note: Teams with the same points must be assigned the same rank.

Return the result table ordered by points in descending, and then by team_name in ascending order.
The query result format is in the following example.

Example:
Input:
TeamStats table:
+---------+-----------------+----------------+------+-------+--------+
| team_id | team_name       | matches_played | wins | draws | losses |
+---------+-----------------+----------------+------+-------+--------+
| 1       | Manchester City | 10             | 6    | 2     | 2      |
| 2       | Liverpool       | 10             | 6    | 2     | 2      |
| 3       | Chelsea         | 10             | 5    | 3     | 2      |
| 4       | Arsenal         | 10             | 4    | 4     | 2      |
| 5       | Tottenham       | 10             | 3    | 5     | 2      |
+---------+-----------------+----------------+------+-------+--------+
Output:
+---------+-----------------+--------+----------+
| team_id | team_name       | points | position |
+---------+-----------------+--------+----------+
| 2       | Liverpool       | 20     | 1        |
| 1       | Manchester City | 20     | 1        |
| 3       | Chelsea         | 18     | 3        |
| 4       | Arsenal         | 16     | 4        |
| 5       | Tottenham       | 14     | 5        |
+---------+-----------------+--------+----------+
Explanation:

- Manchester City and Liverpool both have 20 points (6 wins * 3 points + 2 draws * 1 point), so they share position 1.
- Chelsea has 18 points (5 wins * 3 points + 3 draws * 1 point) and is position 3rd.
- Arsenal has 16 points (4 wins * 3 points + 4 draws * 1 point) and is position 4th.
- Tottenham has 14 points (3 wins * 3 points + 5 draws * 1 point) and is position 5th.

The output table is ordered by points in descending order, then by team_name in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TEAMSTATS;
GO
CREATE TABLE TEAMSTATS (
    TEAM_ID INT,
    TEAM_NAME VARCHAR(100),
    MATCHES_PLAYED INT,
    WINS INT,
    DRAWS INT,
    LOSSES INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TEAMSTATS VALUES
(1, 'Manchester City', 10, 6, 2, 2),
(2, 'Liverpool', 10, 6, 2, 2),
(3, 'Chelsea', 10, 5, 3, 2),
(4, 'Arsenal', 10, 4, 4, 2),
(5, 'Tottenham', 10, 3, 5, 2);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TEAMSTATS ORDER BY TEAM_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    TEAM_ID,
    TEAM_NAME,
    WINS * 3 + DRAWS AS POINTS,
    RANK() OVER (ORDER BY (WINS * 3 + DRAWS) DESC) AS POSITION
FROM TEAMSTATS
ORDER BY POINTS DESC, TEAM_NAME;
```

# [3358. Books with NULL Ratings](https://leetcode.com/problems/books-with-null-ratings/)
```
Table: books
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| book_id        | int     |
| title          | varchar |
| author         | varchar |
| published_year | int     |
| rating         | decimal |
+----------------+---------+
book_id is the unique key for this table.
Each row of this table contains information about a book including its unique ID, title, author, publication year, and rating.
rating can be NULL, indicating that the book hasn't been rated yet.

Write a solution to find all books that have not been rated yet (i.e., have a NULL rating).

Return the result table ordered by book_id in ascending order.

The result format is in the following example.

Example:

Input:

books table:
+---------+------------------------+------------------+----------------+--------+
| book_id | title                  | author           | published_year | rating |
+---------+------------------------+------------------+----------------+--------+
| 1       | The Great Gatsby       | F. Scott         | 1925           | 4.5    |
| 2       | To Kill a Mockingbird  | Harper Lee       | 1960           | NULL   |
| 3       | Pride and Prejudice    | Jane Austen      | 1813           | 4.8    |
| 4       | The Catcher in the Rye | J.D. Salinger    | 1951           | NULL   |
| 5       | Animal Farm            | George Orwell    | 1945           | 4.2    |
| 6       | Lord of the Flies      | William Golding  | 1954           | NULL   |
+---------+------------------------+------------------+----------------+--------+
Output:
+---------+------------------------+------------------+----------------+
| book_id | title                  | author           | published_year |
+---------+------------------------+------------------+----------------+
| 2       | To Kill a Mockingbird  | Harper Lee       | 1960           |
| 4       | The Catcher in the Rye | J.D. Salinger    | 1951           |
| 6       | Lord of the Flies      | William Golding  | 1954           |
+---------+------------------------+------------------+----------------+
Explanation:

- The books with book_id 2, 4, and 6 have NULL ratings.
- These books are included in the result table.
- The other books (book_id 1, 3, and 5) have ratings and are not included.

The result is ordered by book_id in ascending order
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS BOOKS;
GO
CREATE TABLE BOOKS (
    BOOK_ID INT,
    TITLE VARCHAR(100),
    AUTHOR VARCHAR(100),
    PUBLISHED_YEAR INT,
    RATING DECIMAL(3,1) NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO BOOKS VALUES
(1, 'The Great Gatsby', 'F. Scott', 1925, 4.5),
(2, 'To Kill a Mockingbird', 'Harper Lee', 1960, NULL),
(3, 'Pride and Prejudice', 'Jane Austen', 1813, 4.8),
(4, 'The Catcher in the Rye', 'J.D. Salinger', 1951, NULL),
(5, 'Animal Farm', 'George Orwell', 1945, 4.2),
(6, 'Lord of the Flies', 'William Golding', 1954, NULL);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM BOOKS ORDER BY BOOK_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT BOOK_ID, TITLE, AUTHOR, PUBLISHED_YEAR
FROM BOOKS
WHERE RATING IS NULL
ORDER BY 1;
```

# [3415. Find Products with Three Consecutive Digits](https://leetcode.com/problems/find-products-with-three-consecutive-digits/)
```
Table: Products
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| name        | varchar |
+-------------+---------+
product_id is the unique key for this table.
Each row of this table contains the ID and name of a product.

Write a solution to find all products whose names contain a sequence of exactly three consecutive digits in a row. 

Return the result table ordered by product_id in ascending order.

The result format is in the following example.

Note that the name may contain multiple such sequences, but each should have length three.

Example:

Input:

products table:
+-------------+--------------------+
| product_id  | name               |
+-------------+--------------------+
| 1           | ABC123XYZ          |
| 2           | A12B34C            |
| 3           | Product56789       |
| 4           | NoDigitsHere       |
| 5           | 789Product         |
| 6           | Item003Description |
| 7           | Product12X34       |
+-------------+--------------------+
Output:
+-------------+--------------------+
| product_id  | name               |
+-------------+--------------------+
| 1           | ABC123XYZ          |
| 5           | 789Product         |
| 6           | Item003Description |
+-------------+--------------------+
Explanation:

- Product 1: ABC123XYZ contains the digits 123.
- Product 5: 789Product contains the digits 789.
- Product 6: Item003Description contains 003, which is exactly three digits.

Note:
Results are ordered by product_id in ascending order.
Only products with exactly three consecutive digits in their names are included in the result.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    NAME VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(1, 'ABC123XYZ'),
(2, 'A12B34C'),
(3, 'Product56789'),
(4, 'NoDigitsHere'),
(5, '789Product'),
(6, 'Item003Description'),
(7, 'Product12X34');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    PRODUCT_ID,
    NAME
FROM PRODUCTS
WHERE
    NAME LIKE '%[0-9][0-9][0-9]%'
    -- Product name contains at least one sequence of three consecutive digit
    AND NAME NOT LIKE '%[0-9][0-9][0-9][0-9]%'
    -- Product name does not contain a sequence of four consecutive digits
ORDER BY
    PRODUCT_ID;
----------------------------------------------------------------------------
SELECT
    PRODUCT_ID,
    NAME
FROM PRODUCTS
WHERE
    PATINDEX('%[0-9][0-9][0-9]%', NAME) > 0
    -- Product name contains at least one occurrence of three consecutive digit
    AND PATINDEX('%[0-9][0-9][0-9][0-9]%', NAME) = 0
    -- Product name does not contain four or more consecutive digits anywhere
ORDER BY
    PRODUCT_ID;
```

# [3436. Find Valid Emails](https://leetcode.com/problems/find-valid-emails/)
```
Table: Users
+-----------------+---------+
| Column Name     | Type    |
+-----------------+---------+
| user_id         | int     |
| email           | varchar |
+-----------------+---------+
(user_id) is the unique key for this table.
Each row contains a user's unique ID and email address.

Write a solution to find all the valid email addresses. A valid email address meets the following criteria:

- It contains exactly one @ symbol.
- It ends with .com.
- The part before the @ symbol contains only alphanumeric characters and underscores.
- The part after the @ symbol and before .com contains a domain name that contains only letters.

Return the result table ordered by user_id in ascending order.

Example:

Input:
Users table:
+---------+---------------------+
| user_id | email               |
+---------+---------------------+
| 1       | alice@example.com   |
| 2       | bob_at_example.com  |
| 3       | charlie@example.net |
| 4       | david@domain.com    |
| 5       | eve@invalid         |
+---------+---------------------+
Output:
+---------+-------------------+
| user_id | email             |
+---------+-------------------+
| 1       | alice@example.com |
| 4       | david@domain.com  |
+---------+-------------------+

Explanation:

- alice@example.com is valid because it contains one @, alice is alphanumeric, and example.com starts with a letter and ends with .com.
- bob_at_example.com is invalid because it contains an underscore instead of an @.
- charlie@example.net is invalid because the domain does not end with .com.
- david@domain.com is valid because it meets all criteria.
- eve@invalid is invalid because the domain does not end with .com.

Result table is ordered by user_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS USERS;
GO
CREATE TABLE USERS (
    USER_ID INT,
    EMAIL VARCHAR(100)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO USERS VALUES
(1, 'alice@example.com'),
(2, 'bob_at_example.com'),
(3, 'charlie@example.net'),
(4, 'david@domain.com'),
(5, 'eve@invalid');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM USERS ORDER BY USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
  * 
FROM 
  USERS 
WHERE 
  UPPER(EMAIL) LIKE '%@%.COM' 
  AND UPPER(EMAIL) NOT LIKE '%[^0-9A-Z_]%@%.COM' 
  AND UPPER(EMAIL) NOT LIKE '%@%[^A-Z]%.COM' 
  AND UPPER(EMAIL) LIKE '%_%@%_%.COM' 
ORDER BY 
  USER_ID;
```

# [3465. Find Products with Valid Serial Numbers](https://leetcode.com/problems/find-products-with-valid-serial-numbers/)
```
Table: products
+--------------+------------+
| Column Name  | Type       |
+--------------+------------+
| product_id   | int        |
| product_name | varchar    |
| description  | varchar    |
+--------------+------------+
(product_id) is the unique key for this table.
Each row in the table represents a product with its unique ID, name, and description.

Write a solution to find all products whose description contains a valid serial number pattern. A valid serial number follows these rules:

- It starts with the letters SN (case-sensitive).
- Followed by exactly 4 digits.
- It must have a hyphen (-) followed by exactly 4 digits.
- The serial number must be within the description (it may not necessarily start at the beginning).

Return the result table ordered by product_id in ascending order.

The result format is in the following example.

Example:

Input:

products table:
+------------+--------------+------------------------------------------------------+
| product_id | product_name | description                                          |
+------------+--------------+------------------------------------------------------+
| 1          | Widget A     | This is a sample product with SN1234-5678            |
| 2          | Widget B     | A product with serial SN9876-1234 in the description |
| 3          | Widget C     | Product SN1234-56789 is available now                |
| 4          | Widget D     | No serial number here                                |
| 5          | Widget E     | Check out SN4321-8765 in this description            |
+------------+--------------+------------------------------------------------------+
    
Output:
+------------+--------------+------------------------------------------------------+
| product_id | product_name | description                                          |
+------------+--------------+------------------------------------------------------+
| 1          | Widget A     | This is a sample product with SN1234-5678            |
| 2          | Widget B     | A product with serial SN9876-1234 in the description |
| 5          | Widget E     | Check out SN4321-8765 in this description            |
+------------+--------------+------------------------------------------------------+
    
Explanation:
Product 1: Valid serial number SN1234-5678
Product 2: Valid serial number SN9876-1234
Product 3: Invalid serial number SN1234-56789 (contains 5 digits after the hyphen)
Product 4: No serial number in the description
Product 5: Valid serial number SN4321-8765
The result table is ordered by product_id in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PRODUCTS;
GO
CREATE TABLE PRODUCTS (
    PRODUCT_ID INT,
    PRODUCT_NAME VARCHAR(50),
    DESCRIPTION VARCHAR(500)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PRODUCTS VALUES
(1, 'Widget A', 'This is a sample product with SN1234-5678'),
(2, 'Widget B', 'A product with serial SN9876-1234 in the description'),
(3, 'Widget C', 'Product SN1234-56789 is available now'),
(4, 'Widget D', 'No serial number here'),
(5, 'Widget E', 'Check out SN4321-8765 in this description');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PRODUCTS ORDER BY PRODUCT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT *
FROM PRODUCTS
WHERE
    DESCRIPTION LIKE 'SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9] %' COLLATE Latin1_General_BIN
    OR 
    DESCRIPTION LIKE '% SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9] %' COLLATE Latin1_General_BIN
    OR 
    DESCRIPTION LIKE '% SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]' COLLATE Latin1_General_BIN
    OR 
    DESCRIPTION LIKE 'SN[0-9][0-9][0-9][0-9]-[0-9][0-9][0-9][0-9]' COLLATE Latin1_General_BIN
ORDER BY 1 ASC;
```

# [3570. Find Books with No Available Copies](https://leetcode.com/problems/find-books-with-no-available-copies/)
```
Table: library_books
+------------------+---------+
| Column Name      | Type    |
+------------------+---------+
| book_id          | int     |
| title            | varchar |
| author           | varchar |
| genre            | varchar |
| publication_year | int     |
| total_copies     | int     |
+------------------+---------+
book_id is the unique identifier for this table.
Each row contains information about a book in the library, including the total number of copies owned by the library.
Table: borrowing_records

+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| record_id     | int     |
| book_id       | int     |
| borrower_name | varchar |
| borrow_date   | date    |
| return_date   | date    |
+---------------+---------+
record_id is the unique identifier for this table.
Each row represents a borrowing transaction and return_date is NULL if the book is currently borrowed and hasn't been returned yet.

Write a solution to find all books that are currently borrowed (not returned) and have zero copies available in the library.

A book is considered currently borrowed if there exists a borrowing record with a NULL return_date
Return the result table ordered by current borrowers in descending order, then by book title in ascending order.

The result format is in the following example.

Example:

Input:

library_books table:
+---------+------------------------+------------------+----------+------------------+--------------+
| book_id | title                  | author           | genre    | publication_year | total_copies |
+---------+------------------------+------------------+----------+------------------+--------------+
| 1       | The Great Gatsby       | F. Scott         | Fiction  | 1925             | 3            |
| 2       | To Kill a Mockingbird  | Harper Lee       | Fiction  | 1960             | 3            |
| 3       | 1984                   | George Orwell    | Dystopian| 1949             | 1            |
| 4       | Pride and Prejudice    | Jane Austen      | Romance  | 1813             | 2            |
| 5       | The Catcher in the Rye | J.D. Salinger    | Fiction  | 1951             | 1            |
| 6       | Brave New World        | Aldous Huxley    | Dystopian| 1932             | 4            |
+---------+------------------------+------------------+----------+------------------+--------------+
borrowing_records table:
+-----------+---------+---------------+-------------+-------------+
| record_id | book_id | borrower_name | borrow_date | return_date |
+-----------+---------+---------------+-------------+-------------+
| 1         | 1       | Alice Smith   | 2024-01-15  | NULL        |
| 2         | 1       | Bob Johnson   | 2024-01-20  | NULL        |
| 3         | 2       | Carol White   | 2024-01-10  | 2024-01-25  |
| 4         | 3       | David Brown   | 2024-02-01  | NULL        |
| 5         | 4       | Emma Wilson   | 2024-01-05  | NULL        |
| 6         | 5       | Frank Davis   | 2024-01-18  | 2024-02-10  |
| 7         | 1       | Grace Miller  | 2024-02-05  | NULL        |
| 8         | 6       | Henry Taylor  | 2024-01-12  | NULL        |
| 9         | 2       | Ivan Clark    | 2024-02-12  | NULL        |
| 10        | 2       | Jane Adams    | 2024-02-15  | NULL        |
+-----------+---------+---------------+-------------+-------------+
Output:
+---------+------------------+---------------+-----------+------------------+-------------------+
| book_id | title            | author        | genre     | publication_year | current_borrowers |
+---------+------------------+---------------+-----------+------------------+-------------------+
| 1       | The Great Gatsby | F. Scott      | Fiction   | 1925             | 3                 | 
| 3       | 1984             | George Orwell | Dystopian | 1949             | 1                 |
+---------+------------------+---------------+-----------+------------------+-------------------+
Explanation:

The Great Gatsby (book_id = 1):
- Total copies: 3
- Currently borrowed by Alice Smith, Bob Johnson, and Grace Miller (3 borrowers)
- Available copies: 3 - 3 = 0
- Included because available_copies = 0
1984 (book_id = 3):
- Total copies: 1
- Currently borrowed by David Brown (1 borrower)
- Available copies: 1 - 1 = 0
- Included because available_copies = 0
Books not included:
- To Kill a Mockingbird (book_id = 2): Total copies = 3, current borrowers = 2, available = 1
- Pride and Prejudice (book_id = 4): Total copies = 2, current borrowers = 1, available = 1
- The Catcher in the Rye (book_id = 5): Total copies = 1, current borrowers = 0, available = 1
- Brave New World (book_id = 6): Total copies = 4, current borrowers = 1, available = 3
Result ordering:
- The Great Gatsby appears first with 3 current borrowers
- 1984 appears second with 1 current borrower

Output table is ordered by current_borrowers in descending order, then by book_title in ascending order.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS BORROWING_RECORDS;
DROP TABLE IF EXISTS LIBRARY_BOOKS;
GO
CREATE TABLE LIBRARY_BOOKS (
    BOOK_ID INT,
    TITLE VARCHAR(100),
    AUTHOR VARCHAR(100),
    GENRE VARCHAR(50),
    PUBLICATION_YEAR INT,
    TOTAL_COPIES INT
);
GO
CREATE TABLE BORROWING_RECORDS (
    RECORD_ID INT,
    BOOK_ID INT,
    BORROWER_NAME VARCHAR(100),
    BORROW_DATE DATE,
    RETURN_DATE DATE NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO LIBRARY_BOOKS VALUES
(1, 'The Great Gatsby', 'F. Scott', 'Fiction', 1925, 3),
(2, 'To Kill a Mockingbird', 'Harper Lee', 'Fiction', 1960, 3),
(3, '1984', 'George Orwell', 'Dystopian', 1949, 1),
(4, 'Pride and Prejudice', 'Jane Austen', 'Romance', 1813, 2),
(5, 'The Catcher in the Rye', 'J.D. Salinger', 'Fiction', 1951, 1),
(6, 'Brave New World', 'Aldous Huxley', 'Dystopian', 1932, 4);
GO
INSERT INTO BORROWING_RECORDS VALUES
(1, 1, 'Alice Smith', '2024-01-15', NULL),
(2, 1, 'Bob Johnson', '2024-01-20', NULL),
(3, 2, 'Carol White', '2024-01-10', '2024-01-25'),
(4, 3, 'David Brown', '2024-02-01', NULL),
(5, 4, 'Emma Wilson', '2024-01-05', NULL),
(6, 5, 'Frank Davis', '2024-01-18', '2024-02-10'),
(7, 1, 'Grace Miller', '2024-02-05', NULL),
(8, 6, 'Henry Taylor', '2024-01-12', NULL),
(9, 2, 'Ivan Clark', '2024-02-12', NULL),
(10, 2, 'Jane Adams', '2024-02-15', NULL);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM LIBRARY_BOOKS ORDER BY BOOK_ID;
SELECT * FROM BORROWING_RECORDS ORDER BY RECORD_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH BORROWED_BOOK AS (
  SELECT 
    BOOK_ID, COUNT(*) AS CURRENT_BORROWERS 
  FROM 
    BORROWING_RECORDS 
  WHERE 
    RETURN_DATE IS NULL 
  GROUP BY 
    BOOK_ID
) 
SELECT 
  LB.BOOK_ID, TITLE, AUTHOR, GENRE, PUBLICATION_YEAR, CURRENT_BORROWERS 
FROM 
  LIBRARY_BOOKS LB 
  INNER JOIN BORROWED_BOOK BR ON LB.BOOK_ID = BR.BOOK_ID 
  AND (
    BR.CURRENT_BORROWERS - LB.TOTAL_COPIES
  ) = 0 
ORDER BY 
  6 DESC, 2 ASC
```
# [3793. Find Books with No Available Copies](https://leetcode.com/problems/find-books-with-no-available-copies/)
```
Table: prompts
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| user_id     | int     |
| prompt      | varchar |
| tokens      | int     |
+-------------+---------+
(user_id, prompt) is the primary key (unique value) for this table.
Each row represents a prompt submitted by a user to an AI system along with the number of tokens consumed.
Write a solution to analyze AI prompt usage patterns based on the following requirements:

- For each user, calculate the total number of prompts they have submitted.
- For each user, calculate the average tokens used per prompt (Rounded to 2 decimal places).
- Only include users who have submitted at least 3 prompts.
- Only include users who have submitted at least one prompt with tokens greater than their own average token usage.

Return the result table ordered by average tokens in descending order, and then by user_id in ascending order.

The result format is in the following example.

Example:

Input:

prompts table:
+---------+--------------------------+--------+
| user_id | prompt                   | tokens |
+---------+--------------------------+--------+
| 1       | Write a blog outline     | 120    |
| 1       | Generate SQL query       | 80     |
| 1       | Summarize an article     | 200    |
| 2       | Create resume bullet     | 60     |
| 2       | Improve LinkedIn bio     | 70     |
| 3       | Explain neural networks  | 300    |
| 3       | Generate interview Q&A   | 250    |
| 3       | Write cover letter       | 180    |
| 3       | Optimize Python code     | 220    |
+---------+--------------------------+--------+
Output:
+---------+---------------+------------+
| user_id | prompt_count  | avg_tokens |
+---------+---------------+------------+
| 3       | 4             | 237.5      |
| 1       | 3             | 133.33     |
+---------+---------------+------------+
Explanation:

User 1:
- Total prompts = 3
- Average tokens = (120 + 80 + 200) / 3 = 133.33
- Has a prompt with 200 tokens, which is greater than the average
- Included in the result
User 2:
- Total prompts = 2 (less than the required minimum)
- Excluded from the result
User 3:
- Total prompts = 4
- Average tokens = (300 + 250 + 180 + 220) / 4 = 237.5
- Has prompts with 300 and 250 tokens, both greater than the average
- Included in the result
The Results table is ordered by avg_tokens in descending order, then by user_id in ascending order
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS PROMPTS;
GO
CREATE TABLE PROMPTS (
    USER_ID INT,
    PROMPT VARCHAR(255),
    TOKENS INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO PROMPTS VALUES
(1, 'Write a blog outline', 120),
(1, 'Generate SQL query', 80),
(1, 'Summarize an article', 200),
(2, 'Create resume bullet', 60),
(2, 'Improve LinkedIn bio', 70),
(3, 'Explain neural networks', 300),
(3, 'Generate interview Q&A', 250),
(3, 'Write cover letter', 180),
(3, 'Optimize Python code', 220);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM PROMPTS ORDER BY USER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT 
    USER_ID,
    COUNT(*) AS PROMPT_COUNT, 
    ROUND(AVG(TOKENS*1.0),2) AS AVG_TOKENS FROM PROMPTS
GROUP BY USER_ID
HAVING COUNT(*) >= 3
AND MAX(TOKENS) > AVG(TOKENS)
ORDER BY 3 DESC, 1
```

# [511. Game Play Analysis I](https://leetcode.com/problems/game-play-analysis-i/)
```
Table: Activity
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| player_id    | int     |
| device_id    | int     |
| event_date   | date    |
| games_played | int     |
+--------------+---------+
(player_id, event_date) is the primary key (combination of columns with unique values) of this table.
This table shows the activity of players of some games.
Each row is a record of a player who logged in and played a number of games (possibly 0) before logging out on someday using some device.
 
Write a solution to find the first login date for each player.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Activity table:
+-----------+-----------+------------+--------------+
| player_id | device_id | event_date | games_played |
+-----------+-----------+------------+--------------+
| 1         | 2         | 2016-03-01 | 5            |
| 1         | 2         | 2016-05-02 | 6            |
| 2         | 3         | 2017-06-25 | 1            |
| 3         | 1         | 2016-03-02 | 0            |
| 3         | 4         | 2018-07-03 | 5            |
+-----------+-----------+------------+--------------+
Output: 
+-----------+-------------+
| player_id | first_login |
+-----------+-------------+
| 1         | 2016-03-01  |
| 2         | 2017-06-25  |
| 3         | 2016-03-02  |
+-----------+-------------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITY;
GO
CREATE TABLE ACTIVITY (
    PLAYER_ID INT,
    DEVICE_ID INT,
    EVENT_DATE DATE,
    GAMES_PLAYED INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITY VALUES
(1, 2, '2016-03-01', 5),
(1, 2, '2016-05-02', 6),
(2, 3, '2017-06-25', 1),
(3, 1, '2016-03-02', 0),
(3, 4, '2018-07-03', 5);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITY ORDER BY PLAYER_ID, EVENT_DATE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT PLAYER_ID,MIN(EVENT_DATE) AS FIRST_LOGIN 
FROM ACTIVITY 
GROUP BY PLAYER_ID
```

# [512. Game Play Analysis II](https://leetcode.com/problems/game-play-analysis-ii/)
```
Table: Activity
+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| player_id    | int     |
| device_id    | int     |
| event_date   | date    |
| games_played | int     |
+--------------+---------+
(player_id, event_date) is the primary key (combination of columns with unique values) of this table.
This table shows the activity of players of some games.
Each row is a record of a player who logged in and played a number of games (possibly 0) before logging out on someday using some device.

Write a solution to report the device that is first logged in for each player.

Return the result table in any order.

The result format is in the following example.

Example 1:

Input: 
Activity table:
+-----------+-----------+------------+--------------+
| player_id | device_id | event_date | games_played |
+-----------+-----------+------------+--------------+
| 1         | 2         | 2016-03-01 | 5            |
| 1         | 2         | 2016-05-02 | 6            |
| 2         | 3         | 2017-06-25 | 1            |
| 3         | 1         | 2016-03-02 | 0            |
| 3         | 4         | 2018-07-03 | 5            |
+-----------+-----------+------------+--------------+
Output: 
+-----------+-----------+
| player_id | device_id |
+-----------+-----------+
| 1         | 2         |
| 2         | 3         |
| 3         | 1         |
+-----------+-----------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ACTIVITY;
GO
CREATE TABLE ACTIVITY (
    PLAYER_ID INT,
    DEVICE_ID INT,
    EVENT_DATE DATE,
    GAMES_PLAYED INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ACTIVITY VALUES
(1, 2, '2016-03-01', 5),
(1, 2, '2016-05-02', 6),
(2, 3, '2017-06-25', 1),
(3, 1, '2016-03-02', 0),
(3, 4, '2018-07-03', 5);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ACTIVITY ORDER BY PLAYER_ID, EVENT_DATE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH 
  T AS (
    SELECT 
      *, 
      RANK() OVER (PARTITION BY PLAYER_ID ORDER BY EVENT_DATE) AS RK 
    FROM 
      ACTIVITY
  ) 
SELECT 
  PLAYER_ID, 
  DEVICE_ID 
FROM 
  T 
WHERE 
  RK = 1;
```

# [577. Employee Bonus](https://leetcode.com/problems/employee-bonus/)
```
Table: Employee
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| empId       | int     |
| name        | varchar |
| supervisor  | int     |
| salary      | int     |
+-------------+---------+
empId is the column with unique values for this table.
Each row of this table indicates the name and the ID of an employee in addition to their salary and the id of their manager.
 
Table: Bonus
+-------------+------+
| Column Name | Type |
+-------------+------+
| empId       | int  |
| bonus       | int  |
+-------------+------+
empId is the column of unique values for this table.
empId is a foreign key (reference column) to empId from the Employee table.
Each row of this table contains the id of an employee and their respective bonus.
 
Write a solution to report the name and bonus amount of each employee who satisfies either of the following:
The employee has a bonus less than 1000.
The employee did not get any bonus.
Return the result table in any order.

The result format is in the following example.
Example 1:

Input: 
Employee table:
+-------+--------+------------+--------+
| empId | name   | supervisor | salary |
+-------+--------+------------+--------+
| 3     | Brad   | null       | 4000   |
| 1     | John   | 3          | 1000   |
| 2     | Dan    | 3          | 2000   |
| 4     | Thomas | 3          | 4000   |
+-------+--------+------------+--------+
Bonus table:
+-------+-------+
| empId | bonus |
+-------+-------+
| 2     | 500   |
| 4     | 2000  |
+-------+-------+
Output: 
+------+-------+
| name | bonus |
+------+-------+
| Brad | null  |
| John | null  |
| Dan  | 500   |
+------+-------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS BONUS;
DROP TABLE IF EXISTS EMPLOYEE;
GO
CREATE TABLE EMPLOYEE (
    EMPID INT,
    NAME VARCHAR(50),
    SUPERVISOR INT NULL,
    SALARY INT
);
GO
CREATE TABLE BONUS (
    EMPID INT,
    BONUS INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO EMPLOYEE VALUES
(3, 'Brad', NULL, 4000),
(1, 'John', 3, 1000),
(2, 'Dan', 3, 2000),
(4, 'Thomas', 3, 4000);
GO
INSERT INTO BONUS VALUES
(2, 500),
(4, 2000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM EMPLOYEE ORDER BY EMPID;
SELECT * FROM BONUS ORDER BY EMPID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT NAME, BONUS 
FROM EMPLOYEE E 
LEFT JOIN BONUS B ON E.EMPID = B.EMPID 
WHERE B.BONUS < 1000 OR B.BONUS IS NULL
```

# [584. Find Customer Referee](https://leetcode.com/problems/find-customer-referee/)
```
Table: Customer
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| id          | int     |
| name        | varchar |
| referee_id  | int     |
+-------------+---------+
In SQL, id is the primary key column for this table.
Each row of this table indicates the id of a customer, their name, and the id of the customer who referred them.
 
Find the names of the customer that are either:
- referred by any customer with id != 2.
- not referred by any customer.
Return the result table in any order.
The result format is in the following example.
Example 1:

Input: 
Customer table:
+----+------+------------+
| id | name | referee_id |
+----+------+------------+
| 1  | Will | null       |
| 2  | Jane | null       |
| 3  | Alex | 2          |
| 4  | Bill | null       |
| 5  | Zack | 1          |
| 6  | Mark | 2          |
+----+------+------------+
Output: 
+------+
| name |
+------+
| Will |
| Jane |
| Bill |
| Zack |
+------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CUSTOMER;
GO
CREATE TABLE CUSTOMER (
    ID INT,
    NAME VARCHAR(50),
    REFEREE_ID INT NULL
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CUSTOMER VALUES
(1, 'Will', NULL),
(2, 'Jane', NULL),
(3, 'Alex', 2),
(4, 'Bill', NULL),
(5, 'Zack', 1),
(6, 'Mark', 2);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CUSTOMER ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT NAME FROM CUSTOMER WHERE REFEREE_ID <> '2' OR REFEREE_ID IS NULL
```

# [586. Customer Placing the Largest Number of Orders](https://leetcode.com/problems/customer-placing-the-largest-number-of-orders/)
```
Table: Orders
+-----------------+----------+
| Column Name     | Type     |
+-----------------+----------+
| order_number    | int      |
| customer_number | int      |
+-----------------+----------+
order_number is the primary key (column with unique values) for this table.
This table contains information about the order ID and the customer ID.
 
Write a solution to find the customer_number for the customer who has placed the largest number of orders.
The test cases are generated so that exactly one customer will have placed more orders than any other customer.
The result format is in the following example.

Example 1:

Input: 
Orders table:
+--------------+-----------------+
| order_number | customer_number |
+--------------+-----------------+
| 1            | 1               |
| 2            | 2               |
| 3            | 3               |
| 4            | 3               |
+--------------+-----------------+
Output: 
+-----------------+
| customer_number |
+-----------------+
| 3               |
+-----------------+
Explanation: 
The customer with number 3 has two orders, which is greater than either customer 1 or 2 because each of them only has one order. 
So the result is customer_number 3.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
GO
CREATE TABLE ORDERS (
    ORDER_NUMBER INT,
    CUSTOMER_NUMBER INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO ORDERS VALUES
(1, 1),
(2, 2),
(3, 3),
(4, 3);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM ORDERS ORDER BY ORDER_NUMBER;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH 
  RANKED_CUST AS (
    SELECT 
      CUSTOMER_NUMBER,
      COUNT(*) AS ORDER_COUNT,
      ROW_NUMBER() OVER (ORDER BY COUNT(*) DESC) AS RNK 
    FROM 
      ORDERS 
    GROUP BY 
      CUSTOMER_NUMBER
  ) 
SELECT 
  CUSTOMER_NUMBER 
FROM 
  RANKED_CUST 
WHERE 
  RNK = 1
```

# [595. Big Countries](https://leetcode.com/problems/big-countries/)
```
Table: World
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| name        | varchar |
| continent   | varchar |
| area        | int     |
| population  | int     |
| gdp         | bigint  |
+-------------+---------+
name is the primary key (column with unique values) for this table.
Each row of this table gives information about the name of a country, the continent to which it belongs, its area, the population, and its GDP value.
 

A country is big if:
- it has an area of at least three million (i.e., 3000000 km2), or
- it has a population of at least twenty-five million (i.e., 25000000).
Write a solution to find the name, population, and area of the big countries.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
World table:
+-------------+-----------+---------+------------+--------------+
| name        | continent | area    | population | gdp          |
+-------------+-----------+---------+------------+--------------+
| Afghanistan | Asia      | 652230  | 25500100   | 20343000000  |
| Albania     | Europe    | 28748   | 2831741    | 12960000000  |
| Algeria     | Africa    | 2381741 | 37100000   | 188681000000 |
| Andorra     | Europe    | 468     | 78115      | 3712000000   |
| Angola      | Africa    | 1246700 | 20609294   | 100990000000 |
+-------------+-----------+---------+------------+--------------+
Output: 
+-------------+------------+---------+
| name        | population | area    |
+-------------+------------+---------+
| Afghanistan | 25500100   | 652230  |
| Algeria     | 37100000   | 2381741 |
+-------------+------------+---------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS WORLD;
GO
CREATE TABLE WORLD (
    NAME VARCHAR(100),
    CONTINENT VARCHAR(50),
    AREA INT,
    POPULATION INT,
    GDP BIGINT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO WORLD VALUES
('Afghanistan', 'Asia', 652230, 25500100, 20343000000),
('Albania', 'Europe', 28748, 2831741, 12960000000),
('Algeria', 'Africa', 2381741, 37100000, 188681000000),
('Andorra', 'Europe', 468, 78115, 3712000000),
('Angola', 'Africa', 1246700, 20609294, 100990000000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM WORLD;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT NAME,POPULATION,AREA FROM WORLD WHERE POPULATION>=25000000 OR AREA>=3000000
```

# [596. Classes With at Least 5 Students](https://leetcode.com/problems/classes-with-at-least-5-students/)
```
Table: Courses
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| student     | varchar |
| class       | varchar |
+-------------+---------+
(student, class) is the primary key (combination of columns with unique values) for this table.
Each row of this table indicates the name of a student and the class in which they are enrolled.
 
Write a solution to find all the classes that have at least five students.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Courses table:
+---------+----------+
| student | class    |
+---------+----------+
| A       | Math     |
| B       | English  |
| C       | Math     |
| D       | Biology  |
| E       | Math     |
| F       | Computer |
| G       | Math     |
| H       | Math     |
| I       | Math     |
+---------+----------+
Output: 
+---------+
| class   |
+---------+
| Math    |
+---------+
Explanation: 
- Math has 6 students, so we include it.
- English has 1 student, so we do not include it.
- Biology has 1 student, so we do not include it.
- Computer has 1 student, so we do not include it.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS COURSES;
GO
CREATE TABLE COURSES (
    STUDENT CHAR(1),
    CLASS VARCHAR(50)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO COURSES VALUES
('A', 'Math'),
('B', 'English'),
('C', 'Math'),
('D', 'Biology'),
('E', 'Math'),
('F', 'Computer'),
('G', 'Math'),
('H', 'Math'),
('I', 'Math');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM COURSES;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT CLASS
FROM COURSES
GROUP BY CLASS
HAVING COUNT(STUDENT) >= 5;
```

# [597. Friend Requests I: Overall Acceptance Rate](https://leetcode.com/problems/friend-requests-i-overall-acceptance-rate/)
```
Table: FriendRequest
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| sender_id      | int     |
| send_to_id     | int     |
| request_date   | date    |
+----------------+---------+
This table may contain duplicates (In other words, there is no primary key for this table in SQL).
This table contains the ID of the user who sent the request, the ID of the user who received the request, and the date of the request.

Table: RequestAccepted
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| requester_id   | int     |
| accepter_id    | int     |
| accept_date    | date    |
+----------------+---------+
This table may contain duplicates (In other words, there is no primary key for this table in SQL).
This table contains the ID of the user who sent the request, the ID of the user who received the request, and the date when  
the request was accepted.

Find the overall acceptance rate of requests, which is the number of acceptance divided by the number of requests. Return  
the answer rounded to 2 decimals places.

Note that:

- The accepted requests are not necessarily from the table friend_request. In this case, Count the total accepted requests (no matter whether they are in the original requests), and divide it by the number of requests to get the acceptance rate.
- It is possible that a sender sends multiple requests to the same receiver, and a request could be accepted more than once. In this case, the ‘duplicated’ requests or acceptances are only counted once.
- If there are no requests at all, you should return 0.00 as the accept_rate.
The result format is in the following example.

Example 1:

Input: 
FriendRequest table:
+-----------+------------+--------------+
| sender_id | send_to_id | request_date |
+-----------+------------+--------------+
| 1         | 2          | 2016/06/01   |
| 1         | 3          | 2016/06/01   |
| 1         | 4          | 2016/06/01   |
| 2         | 3          | 2016/06/02   |
| 3         | 4          | 2016/06/09   |
+-----------+------------+--------------+
RequestAccepted table:
+--------------+-------------+-------------+
| requester_id | accepter_id | accept_date |
+--------------+-------------+-------------+
| 1            | 2           | 2016/06/03  |
| 1            | 3           | 2016/06/08  |
| 2            | 3           | 2016/06/08  |
| 3            | 4           | 2016/06/09  |
| 3            | 4           | 2016/06/10  |
+--------------+-------------+-------------+
Output: 
+-------------+
| accept_rate |
+-------------+
| 0.8         |
+-------------+
Explanation: 
There are 4 unique accepted requests, and there are 5 requests in total. So the rate is 0.80.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS REQUESTACCEPTED;
DROP TABLE IF EXISTS FRIENDREQUEST;
GO
CREATE TABLE FRIENDREQUEST (
    SENDER_ID INT,
    SEND_TO_ID INT,
    REQUEST_DATE DATE
);
GO
CREATE TABLE REQUESTACCEPTED (
    REQUESTER_ID INT,
    ACCEPTER_ID INT,
    ACCEPT_DATE DATE
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO FRIENDREQUEST VALUES
(1, 2, '2016-06-01'),
(1, 3, '2016-06-01'),
(1, 4, '2016-06-01'),
(2, 3, '2016-06-02'),
(3, 4, '2016-06-09');
GO
INSERT INTO REQUESTACCEPTED VALUES
(1, 2, '2016-06-03'),
(1, 3, '2016-06-08'),
(2, 3, '2016-06-08'),
(3, 4, '2016-06-09'),
(3, 4, '2016-06-10');
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM FRIENDREQUEST;
SELECT * FROM REQUESTACCEPTED;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    ROUND(
        ISNULL(
            (SELECT COUNT(*) FROM (SELECT DISTINCT ACCEPTER_ID, REQUESTER_ID FROM REQUESTACCEPTED) AS T1)
            * 1.0 / NULLIF((SELECT COUNT(*) FROM (SELECT DISTINCT SEND_TO_ID, SENDER_ID FROM FRIENDREQUEST) AS T2), 0),
            0
        ),
        2
    ) AS ACCEPT_RATE;
```

# [603. Consecutive Available Seats](https://leetcode.com/problems/consecutive-available-seats/)
```
Table: Cinema
+-------------+------+
| Column Name | Type |
+-------------+------+
| seat_id     | int  |
| free        | bool |
+-------------+------+
seat_id is an auto-increment column for this table.
Each row of this table indicates whether the ith seat is free or not. 1 means free while 0 means occupied.

Find all the consecutive available seats in the cinema.

Return the result table ordered by seat_id in ascending order.
The test cases are generated so that more than two seats are consecutively available.
The result format is in the following example.

Example 1:

Input: 
Cinema table:
+---------+------+
| seat_id | free |
+---------+------+
| 1       | 1    |
| 2       | 0    |
| 3       | 1    |
| 4       | 1    |
| 5       | 1    |
+---------+------+
Output: 
+---------+
| seat_id |
+---------+
| 3       |
| 4       |
| 5       |
+---------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CINEMA;
GO
CREATE TABLE CINEMA (
    SEAT_ID INT,
    FREE BIT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CINEMA VALUES
(1, 1),
(2, 0),
(3, 1),
(4, 1),
(5, 1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CINEMA ORDER BY SEAT_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH CINEMANEIGHBORS AS (
  SELECT
    *,
    LAG(FREE) OVER(ORDER BY SEAT_ID) AS PREV_FREE,
    LEAD(FREE) OVER(ORDER BY SEAT_ID) AS NEXT_FREE
  FROM CINEMA
)
SELECT SEAT_ID
FROM CINEMANEIGHBORS
WHERE FREE = 1
  AND (PREV_FREE = 1 OR NEXT_FREE = 1)
ORDER BY 1;
-----------------
WITH FREESEATSWITHGAP AS (
  SELECT
    SEAT_ID,
    SEAT_ID - ROW_NUMBER() OVER (ORDER BY SEAT_ID) AS GAP_KEY
  FROM CINEMA
  WHERE FREE = 1
)
, FREESEATCOUNTS AS (
  SELECT
    SEAT_ID,
    COUNT(*) OVER (PARTITION BY GAP_KEY) AS GROUP_COUNT
  FROM FREESEATSWITHGAP
)
SELECT
  SEAT_ID
FROM FREESEATCOUNTS
WHERE GROUP_COUNT >= 2
ORDER BY SEAT_ID;
```

# [607. Sales Person](https://leetcode.com/problems/sales-person/)
```
Table: SalesPerson
+-----------------+---------+
| Column Name     | Type    |
+-----------------+---------+
| sales_id        | int     |
| name            | varchar |
| salary          | int     |
| commission_rate | int     |
| hire_date       | date    |
+-----------------+---------+
sales_id is the primary key (column with unique values) for this table.
Each row of this table indicates the name and the ID of a salesperson alongside their salary, commission rate, and hire date.
 
Table: Company
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| com_id      | int     |
| name        | varchar |
| city        | varchar |
+-------------+---------+
com_id is the primary key (column with unique values) for this table.
Each row of this table indicates the name and the ID of a company and the city in which the company is located.
 
Table: Orders
+-------------+------+
| Column Name | Type |
+-------------+------+
| order_id    | int  |
| order_date  | date |
| com_id      | int  |
| sales_id    | int  |
| amount      | int  |
+-------------+------+
order_id is the primary key (column with unique values) for this table.
com_id is a foreign key (reference column) to com_id from the Company table.
sales_id is a foreign key (reference column) to sales_id from the SalesPerson table.
Each row of this table contains information about one order. This includes the ID of the company, the ID of the salesperson, the date of the order, and the amount paid.
 
Write a solution to find the names of all the salespersons who did not have any orders related to the company with the name "RED".
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
SalesPerson table:
+----------+------+--------+-----------------+------------+
| sales_id | name | salary | commission_rate | hire_date  |
+----------+------+--------+-----------------+------------+
| 1        | John | 100000 | 6               | 4/1/2006   |
| 2        | Amy  | 12000  | 5               | 5/1/2010   |
| 3        | Mark | 65000  | 12              | 12/25/2008 |
| 4        | Pam  | 25000  | 25              | 1/1/2005   |
| 5        | Alex | 5000   | 10              | 2/3/2007   |
+----------+------+--------+-----------------+------------+
Company table:
+--------+--------+----------+
| com_id | name   | city     |
+--------+--------+----------+
| 1      | RED    | Boston   |
| 2      | ORANGE | New York |
| 3      | YELLOW | Boston   |
| 4      | GREEN  | Austin   |
+--------+--------+----------+
Orders table:
+----------+------------+--------+----------+--------+
| order_id | order_date | com_id | sales_id | amount |
+----------+------------+--------+----------+--------+
| 1        | 1/1/2014   | 3      | 4        | 10000  |
| 2        | 2/1/2014   | 4      | 5        | 5000   |
| 3        | 3/1/2014   | 1      | 1        | 50000  |
| 4        | 4/1/2014   | 1      | 4        | 25000  |
+----------+------------+--------+----------+--------+
Output: 
+------+
| name |
+------+
| Amy  |
| Mark |
| Alex |
+------+
Explanation: 
According to orders 3 and 4 in the Orders table, it is easy to tell that only salesperson John and Pam have sales to company RED, so we report all the other names in the table salesperson.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLES
*******************************************************************************/
DROP TABLE IF EXISTS ORDERS;
DROP TABLE IF EXISTS COMPANY;
DROP TABLE IF EXISTS SALESPERSON;
GO
CREATE TABLE SALESPERSON (
    SALES_ID INT,
    NAME VARCHAR(50),
    SALARY INT,
    COMMISSION_RATE INT,
    HIRE_DATE DATE
);
GO
CREATE TABLE COMPANY (
    COM_ID INT,
    NAME VARCHAR(50),
    CITY VARCHAR(50)
);
GO
CREATE TABLE ORDERS (
    ORDER_ID INT,
    ORDER_DATE DATE,
    COM_ID INT,
    SALES_ID INT,
    AMOUNT INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALESPERSON VALUES
(1, 'John', 100000, 6, '2006-04-01'),
(2, 'Amy', 12000, 5, '2010-05-01'),
(3, 'Mark', 65000, 12, '2008-12-25'),
(4, 'Pam', 25000, 25, '2005-01-01'),
(5, 'Alex', 5000, 10, '2007-02-03');
GO
INSERT INTO COMPANY VALUES
(1, 'RED', 'Boston'),
(2, 'ORANGE', 'New York'),
(3, 'YELLOW', 'Boston'),
(4, 'GREEN', 'Austin');
GO
INSERT INTO ORDERS VALUES
(1, '2014-01-01', 3, 4, 10000),
(2, '2014-02-01', 4, 5, 5000),
(3, '2014-03-01', 1, 1, 50000),
(4, '2014-04-01', 1, 4, 25000);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALESPERSON ORDER BY SALES_ID;
SELECT * FROM COMPANY ORDER BY COM_ID;
SELECT * FROM ORDERS ORDER BY ORDER_ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT S.NAME
FROM ORDERS O
INNER JOIN COMPANY C
  ON (O.COM_ID = C.COM_ID AND C.NAME = 'RED')
RIGHT JOIN SALESPERSON S
  ON S.SALES_ID = O.SALES_ID
WHERE O.SALES_ID IS NULL;
```

# [610. Triangle Judgement](https://leetcode.com/problems/triangle-judgement/)
```
Table: Triangle
+-------------+------+
| Column Name | Type |
+-------------+------+
| x           | int  |
| y           | int  |
| z           | int  |
+-------------+------+
In SQL, (x, y, z) is the primary key column for this table.
Each row of this table contains the lengths of three line segments.
 
Report for every three line segments whether they can form a triangle.
Return the result table in any order.
The result format is in the following example.

Example 1:

Input: 
Triangle table:
+----+----+----+
| x  | y  | z  |
+----+----+----+
| 13 | 15 | 30 |
| 10 | 20 | 15 |
+----+----+----+
Output: 
+----+----+----+----------+
| x  | y  | z  | triangle |
+----+----+----+----------+
| 13 | 15 | 30 | No       |
| 10 | 20 | 15 | Yes      |
+----+----+----+----------+
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS TRIANGLE;
GO
CREATE TABLE TRIANGLE (
    X INT,
    Y INT,
    Z INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO TRIANGLE VALUES
(13, 15, 30),
(10, 20, 15);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM TRIANGLE;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT
    *,
    CASE
        WHEN X + Y > Z AND X + Z > Y AND Y + Z > X THEN 'Yes'
        ELSE 'No'
    END AS TRIANGLE
FROM
    TRIANGLE;
```

# [613. Shortest Distance in a Line](https://leetcode.com/problems/shortest-distance-in-a-line/)
```
Table: Point
+-------------+------+
| Column Name | Type |
+-------------+------+
| x           | int  |
+-------------+------+
In SQL, x is the primary key column for this table.
Each row of this table indicates the position of a point on the X-axis.

Find the shortest distance between any two points from the Point table.

It is guaranteed that the Point table contains at least two rows.

The result format is in the following example.

Example 1:

Input: 
Point table:
+----+
| x  |
+----+
| -1 |
| 0  |
| 2  |
+----+
Output: 
+----------+
| shortest |
+----------+
| 1        |
+----------+
Explanation: The shortest distance is between points -1 and 0 which is |(-1) - 0| = 1.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS POINT;
GO
CREATE TABLE POINT (
    X INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO POINT VALUES
(-1),
(0),
(2);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM POINT ORDER BY X;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT MIN(P2.X - P1.X) AS SHORTEST
FROM 
POINT AS P1
INNER JOIN POINT AS P2 ON P1.X < P2.X
```

# [619. Biggest Single Number](https://leetcode.com/problems/biggest-single-number/)
```
Table: MyNumbers
+-------------+------+
| Column Name | Type |
+-------------+------+
| num         | int  |
+-------------+------+
This table may contain duplicates (In other words, there is no primary key for this table in SQL).
Each row of this table contains an integer.

A single number is a number that appeared only once in the MyNumbers table.
Find the largest single number. If there is no single number, report null.
The result format is in the following example.

Example 1:

Input: 
MyNumbers table:
+-----+
| num |
+-----+
| 8   |
| 8   |
| 3   |
| 3   |
| 1   |
| 4   |
| 5   |
| 6   |
+-----+
Output: 
+-----+
| num |
+-----+
| 6   |
+-----+
Explanation: The single numbers are 1, 4, 5, and 6.
Since 6 is the largest single number, we return it.
Example 2:

Input: 
MyNumbers table:
+-----+
| num |
+-----+
| 8   |
| 8   |
| 7   |
| 7   |
| 3   |
| 3   |
| 3   |
+-----+
Output: 
+------+
| num  |
+------+
| null |
+------+
Explanation: There are no single numbers in the input table so we return null.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS MYNUMBERS;
GO
CREATE TABLE MYNUMBERS (
    NUM INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO MYNUMBERS VALUES
(8),
(8),
(3),
(3),
(1),
(4),
(5),
(6);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM MYNUMBERS;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
WITH CTE AS (
  SELECT 
    NUM,COUNT(NUM) COUNTED 
  FROM MYNUMBERS 
  GROUP BY NUM 
  HAVING COUNT(NUM) = 1
) 
SELECT 
  ISNULL(MAX(NUM), NULL) NUM 
FROM CTE
```

# [620. Not Boring Movies](https://leetcode.com/problems/not-boring-movies/)
```
Table: Cinema

+----------------+----------+
| Column Name    | Type     |
+----------------+----------+
| id             | int      |
| movie          | varchar  |
| description    | varchar  |
| rating         | float    |
+----------------+----------+
id is the primary key (column with unique values) for this table.
Each row contains information about the name of a movie, its genre, and its rating.
rating is a 2 decimal places float in the range [0, 10]
 
Write a solution to report the movies with an odd-numbered ID and a description that is not "boring".
Return the result table ordered by rating in descending order.
The result format is in the following example.

Example 1:

Input: 
Cinema table:
+----+------------+-------------+--------+
| id | movie      | description | rating |
+----+------------+-------------+--------+
| 1  | War        | great 3D    | 8.9    |
| 2  | Science    | fiction     | 8.5    |
| 3  | irish      | boring      | 6.2    |
| 4  | Ice song   | Fantacy     | 8.6    |
| 5  | House card | Interesting | 9.1    |
+----+------------+-------------+--------+
Output: 
+----+------------+-------------+--------+
| id | movie      | description | rating |
+----+------------+-------------+--------+
| 5  | House card | Interesting | 9.1    |
| 1  | War        | great 3D    | 8.9    |
+----+------------+-------------+--------+
Explanation: 
We have three movies with odd-numbered IDs: 1, 3, and 5. The movie with ID = 3 is boring so we do not include it in the answer.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS CINEMA;
GO
CREATE TABLE CINEMA (
    ID INT,
    MOVIE VARCHAR(100),
    DESCRIPTION VARCHAR(100),
    RATING DECIMAL(3,1)
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO CINEMA VALUES
(1, 'War', 'great 3D', 8.9),
(2, 'Science', 'fiction', 8.5),
(3, 'irish', 'boring', 6.2),
(4, 'Ice song', 'Fantacy', 8.6),
(5, 'House card', 'Interesting', 9.1);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM CINEMA ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
SELECT ID, MOVIE, DESCRIPTION, RATING 
FROM CINEMA 
WHERE DESCRIPTION <> 'boring' AND ID % 2 = 1 
ORDER BY RATING DESC
```

# [627. Swap Sex of Employees](https://leetcode.com/problems/swap-sex-of-employees/)
```
Table: Salary
+-------------+----------+
| Column Name | Type     |
+-------------+----------+
| id          | int      |
| name        | varchar  |
| sex         | ENUM     |
| salary      | int      |
+-------------+----------+
id is the primary key (column with unique values) for this table.
The sex column is ENUM (category) value of type ('m', 'f').
The table contains information about an employee.

Write a solution to swap all 'f' and 'm' values (i.e., change all 'f' values to 'm' and vice versa) with a single update statement and no intermediate temporary tables.

Note that you must write a single update statement, do not write any select statement for this problem.

The result format is in the following example.

Example 1:

Input: 
Salary table:
+----+------+-----+--------+
| id | name | sex | salary |
+----+------+-----+--------+
| 1  | A    | m   | 2500   |
| 2  | B    | f   | 1500   |
| 3  | C    | m   | 5500   |
| 4  | D    | f   | 500    |
+----+------+-----+--------+
Output: 
+----+------+-----+--------+
| id | name | sex | salary |
+----+------+-----+--------+
| 1  | A    | f   | 2500   |
| 2  | B    | m   | 1500   |
| 3  | C    | f   | 5500   |
| 4  | D    | m   | 500    |
+----+------+-----+--------+
Explanation: 
(1, A) and (3, C) were changed from 'm' to 'f'.
(2, B) and (4, D) were changed from 'f' to 'm'.
```
```sql
/*******************************************************************************
1. SETUP: CLEAN UP AND RECREATE TABLE
*******************************************************************************/
DROP TABLE IF EXISTS SALARY;
GO
CREATE TABLE SALARY (
    ID INT,
    NAME VARCHAR(50),
    SEX CHAR(1),
    SALARY INT
);
GO
/*******************************************************************************
2. DATA ENTRY: INSERT SAMPLE DATA
*******************************************************************************/
INSERT INTO SALARY VALUES
(1, 'A', 'm', 2500),
(2, 'B', 'f', 1500),
(3, 'C', 'm', 5500),
(4, 'D', 'f', 500);
GO
/*******************************************************************************
3. DISPLAY INPUT DATA
*******************************************************************************/
SELECT * FROM SALARY ORDER BY ID;
GO
/*******************************************************************************
4. Solution
*******************************************************************************/
UPDATE SALARY SET SEX = CASE WHEN SEX = 'm' THEN 'f' ELSE 'm' END;
```