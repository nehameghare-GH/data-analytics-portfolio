**Que 1 (a):-** 


mysql> Select employeenumber, firstname ,lastname from employees where jobtitle = "Sales Rep" and reportsTo = 1102;

+----------------+-----------+-----------+

| employeenumber | firstname | lastname  |

+----------------+-----------+-----------+

|           1337 | Loui      | Bondur    |

|           1370 | Gerard    | Hernandez |

|           1401 | Pamela    | Castillo  |

|           1501 | Larry     | Bott      |

|           1504 | Barry     | Jones     |

|           1702 | Martin    | Gerard    |

+----------------+-----------+-----------+

6 rows in set (0.00 sec)



mysql>


**Que 1 (b) :-**



mysql> use classicmodels;

Database changed

mysql> show tables;

+-------------------------+

| Tables\_in\_classicmodels |

+-------------------------+

| customers               |

| employees               |

| offices                 |

| orderdetails            |

| orders                  |

| payments                |

| productlines            |

| products                |

+-------------------------+

8 rows in set (0.00 sec)



mysql> select distinct productline from products where productline like "%cars";

+--------------+

| productline  |

+--------------+

| Classic Cars |

| Vintage Cars |

+--------------+

2 rows in set (0.03 sec)



**Que 2 :-**


mysql> SELECT

 ->     customerNumber,

->     customerName,

 ->     CASE

 ->         WHEN country IN ('USA', 'Canada') THEN 'North America'

->         WHEN country IN ('UK', 'France', 'Germany') THEN 'Europe'

 ->         ELSE 'Other'

->     END AS CustomerSegment

 -> FROM customers;

+----------------+------------------------------------+-----------------+

| customerNumber | customerName                       | CustomerSegment |

+----------------+------------------------------------+-----------------+

|            103 | Atelier graphique                  | Europe          |

|            112 | Signal Gift Stores                 | North America   |

|            114 | Australian Collectors, Co.         | Other           |

|            119 | La Rochelle Gifts                  | Europe          |

|            121 | Baane Mini Imports                 | Other           |

|            124 | Mini Gifts Distributors Ltd.       | North America   |

|            125 | Havel \& Zbyszek Co                 | Other           |

|            128 | Blauer See Auto, Co.               | Europe          |

|            129 | Mini Wheels Co.                    | North America   |

|            131 | Land of Toys Inc.                  | North America   |

|            141 | Euro+ Shopping Channel             | Other           |

|            144 | Volvo Model Replicas, Co           | Other           |

|            145 | Danish Wholesale Imports           | Other           |

|            146 | Saveley \& Henriot, Co.             | Europe          |

|            148 | Dragon Souveniers, Ltd.            | Other           |

|            151 | Muscle Machine Inc                 | North America   |

|            157 | Diecast Classics Inc.              | North America   |

|            161 | Technics Stores Inc.               | North America   |

|            166 | Handji Gifts\& Co                   | Other           |

|            167 | Herkku Gifts                       | Other           |

|            168 | American Souvenirs Inc             | North America   |

|            169 | Porto Imports Co.                  | Other           |

|            171 | Daedalus Designs Imports           | Europe          |

|            172 | La Corne D'abondance, Co.          | Europe          |

|            173 | Cambridge Collectables Co.         | North America   |

|            175 | Gift Depot Inc.                    | North America   |

|            177 | Osaka Souveniers Co.               | Other           |

|            181 | Vitachrome Inc.                    | North America   |

|            186 | Toys of Finland, Co.               | Other           |

|            187 | AV Stores, Co.                     | Europe          |

|            189 | Clover Collections, Co.            | Other           |

|            198 | Auto-Moto Classics Inc.            | North America   |

|            201 | UK Collectables, Ltd.              | Europe          |

|            202 | Canadian Gift Exchange Network     | North America   |

|            204 | Online Mini Collectables           | North America   |

|            205 | Toys4GrownUps.com                  | North America   |

|            206 | Asian Shopping Network, Co         | Other           |

|            209 | Mini Caravy                        | Europe          |

|            211 | King Kong Collectables, Co.        | Other           |

|            216 | Enaco Distributors                 | Other           |

|            219 | Boards \& Toys Co.                  | North America   |

|            223 | Natürlich Autos                    | Europe          |

|            227 | Heintze Collectables               | Other           |

|            233 | Québec Home Shopping Network       | North America   |

|            237 | ANG Resellers                      | Other           |

|            239 | Collectable Mini Designs Co.       | North America   |

|            240 | giftsbymail.co.uk                  | Europe          |

|            242 | Alpha Cognac                       | Europe          |

|            247 | Messner Shopping Network           | Europe          |

|            249 | Amica Models \& Co.                 | Other           |

|            250 | Lyon Souveniers                    | Europe          |

|            256 | Auto Associés \& Cie.               | Europe          |

|            259 | Toms Spezialitäten, Ltd            | Europe          |

|            260 | Royal Canadian Collectables, Ltd.  | North America   |

|            273 | Franken Gifts, Co                  | Europe          |

|            276 | Anna's Decorations, Ltd            | Other           |

|            278 | Rovelli Gifts                      | Other           |

|            282 | Souveniers And Things Co.          | Other           |

|            286 | Marta's Replicas Co.               | North America   |

|            293 | BG\&E Collectables                  | Other           |

|            298 | Vida Sport, Ltd                    | Other           |

|            299 | Norway Gifts By Mail, Co.          | Other           |

|            303 | Schuyler Imports                   | Other           |

|            307 | Der Hund Imports                   | Europe          |

|            311 | Oulu Toy Supplies, Inc.            | Other           |

|            314 | Petit Auto                         | Other           |

|            319 | Mini Classics                      | North America   |

|            320 | Mini Creations Ltd.                | North America   |

|            321 | Corporate Gift Ideas Co.           | North America   |

|            323 | Down Under Souveniers, Inc         | Other           |

|            324 | Stylish Desk Decors, Co.           | Europe          |

|            328 | Tekni Collectables Inc.            | North America   |

|            333 | Australian Gift Network, Co        | Other           |

|            334 | Suominen Souveniers                | Other           |

|            335 | Cramer Spezialitäten, Ltd          | Europe          |

|            339 | Classic Gift Ideas, Inc            | North America   |

|            344 | CAF Imports                        | Other           |

|            347 | Men 'R' US Retailers, Ltd.         | North America   |

|            348 | Asian Treasures, Inc.              | Other           |

|            350 | Marseille Mini Autos               | Europe          |

|            353 | Reims Collectables                 | Europe          |

|            356 | SAR Distributors, Co               | Other           |

|            357 | GiftsForHim.com                    | Other           |

|            361 | Kommission Auto                    | Europe          |

|            362 | Gifts4AllAges.com                  | North America   |

|            363 | Online Diecast Creations Co.       | North America   |

|            369 | Lisboa Souveniers, Inc             | Other           |

|            376 | Precious Collectables              | Other           |

|            379 | Collectables For Less Inc.         | North America   |

|            381 | Royale Belge                       | Other           |

|            382 | Salzburg Collectables              | Other           |

|            385 | Cruz \& Sons Co.                    | Other           |

|            386 | L'ordine Souveniers                | Other           |

|            398 | Tokyo Collectables, Ltd            | Other           |

|            406 | Auto Canal+ Petit                  | Europe          |

|            409 | Stuttgart Collectable Exchange     | Europe          |

|            412 | Extreme Desk Decorations, Ltd      | Other           |

|            415 | Bavarian Collectables Imports, Co. | Europe          |

|            424 | Classic Legends Inc.               | North America   |

|            443 | Feuer Online Stores, Inc           | Europe          |

|            447 | Gift Ideas Corp.                   | North America   |

|            448 | Scandinavian Gift Ideas            | Other           |

|            450 | The Sharp Gifts Warehouse          | North America   |

|            452 | Mini Auto Werke                    | Other           |

|            455 | Super Scale Inc.                   | North America   |

|            456 | Microscale Inc.                    | North America   |

|            458 | Corrida Auto Replicas, Ltd         | Other           |

|            459 | Warburg Exchange                   | Europe          |

|            462 | FunGiftIdeas.com                   | North America   |

|            465 | Anton Designs, Ltd.                | Other           |

|            471 | Australian Collectables, Ltd       | Other           |

|            473 | Frau da Collezione                 | Other           |

|            475 | West Coast Collectables Co.        | North America   |

|            477 | Mit Vergnügen \& Co.                | Europe          |

|            480 | Kremlin Collectables, Co.          | Other           |

|            481 | Raanan Stores, Inc                 | Other           |

|            484 | Iberia Gift Imports, Corp.         | Other           |

|            486 | Motor Mint Distributors Inc.       | North America   |

|            487 | Signal Collectibles Ltd.           | North America   |

|            489 | Double Decker Gift Stores, Ltd     | Europe          |

|            495 | Diecast Collectables               | North America   |

|            496 | Kelly's Gift Shop                  | Other           |

+----------------+------------------------------------+-----------------+

122 rows in set (0.00 sec)



**Que 3 a)**



mysql> Select productcode,SUM(quantityOrdered) as totalOrderQuantity from orderdetails Group by productCode ORDER BY totalOrderQuantity DESC LIMIT 10;

+-------------+--------------------+

| productcode | totalOrderQuantity |

+-------------+--------------------+

| S18\_3232    |               1808 |

| S18\_1342    |               1111 |

| S700\_4002   |               1085 |

| S18\_3856    |               1076 |

| S50\_1341    |               1074 |

| S18\_4600    |               1061 |

| S10\_1678    |               1057 |

| S12\_4473    |               1056 |

| S18\_2319    |               1053 |

| S24\_3856    |               1052 |

+-------------+--------------------+

10 rows in set (0.02 sec)



mysql>





**Que3 b)**



mysql> SELECT

&#x20;   ->     MONTHNAME(paymentDate) AS payment\_month,

&#x20;   ->     COUNT(\*) AS num\_payments

&#x20;   -> FROM payments

&#x20;   -> GROUP BY MONTH(paymentDate), MONTHNAME(paymentDate)

&#x20;   -> HAVING COUNT(\*) > 20

&#x20;   -> ORDER BY num\_payments DESC;

+---------------+-------------+

| payment\_month | num\_payment |

+---------------+-------------+

| December      |          43 |

| November      |          42 |

| March         |          24 |

| May           |          23 |

| April         |          22 |

+---------------+-------------+

5 rows in set (0.01 sec)

&#x09;

mysql>



**Que 4** 





create database `Customers\_Orders`;



use `Customers\_Orders`;



create table Customers (

&#x20;   customer\_id INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   first\_name VARCHAR(50),

&#x20;   last\_name VARCHAR(50),

&#x20;   email VARCHAR(255) UNIQUE,

&#x20;   phone\_number VARCHAR(20)

);



mysql> insert into customers values (1,"Steven","King","SKING", 10101);

Query OK, 1 row affected (0.04 sec)



mysql> insert into customers values (2,"Neena","Kochhar","NKOCHHAR",10102);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (3,"Lex","De Haan","LDEHAAN",10103);

Query OK, 1 row affected (0.03 sec)



mysql> insert into customers values (4,"Alexander","Hunold","AHUNOLD",10104);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (5,"Bruce","Ernst","BERNST",10105);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (6,"David","Austin","DAUSTIN",10106);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (7,"Valli"," Pataballa","DAUSTIN",10107);

ERROR 1062 (23000): Duplicate entry 'DAUSTIN' for key 'customers.email'

mysql> insert into customers values (7,"Valli"," Pataballa","VPATABAL",10107);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (7,"Valli","^C"DLORENTZ",10108);

mysql> insert into customers values (8,"Diana","Lorentz","DLORENTZ",10108);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (9,"Nancy","Greenberg","NGREENBE",10109);

Query OK, 1 row affected (0.01 sec)



mysql> insert into customers values (10,"Daniel","Faviet","DFAVIET",101010);

Query OK, 1 row affected (0.01 sec)



mysql> select \* from customers;

+-------------+------------+------------+----------+--------------+

| customer\_id | first\_name | last\_name  | email    | phone\_number |

+-------------+------------+------------+----------+--------------+

|           1 | Steven     | King       | SKING    | 10101        |

|           2 | Neena      | Kochhar    | NKOCHHAR | 10102        |

|           3 | Lex        | De Haan    | LDEHAAN  | 10103        |

|           4 | Alexander  | Hunold     | AHUNOLD  | 10104        |

|           5 | Bruce      | Ernst      | BERNST   | 10105        |

|           6 | David      | Austin     | DAUSTIN  | 10106        |

|           7 | Valli      |  Pataballa | VPATABAL | 10107        |

|           8 | Diana      | Lorentz    | DLORENTZ | 10108        |

|           9 | Nancy      | Greenberg  | NGREENBE | 10109        |

|          10 | Daniel     | Faviet     | DFAVIET  | 101010       |

+-------------+------------+------------+----------+--------------+

10 rows in set (0.00 sec)



mysql> CREATE TABLE Orders (

&#x20;   ->     order\_id INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   ->     customer\_id INT,

&#x20;   ->     order\_date DATE,

&#x20;   ->     total\_amount DECIMAL(10,2) CHECK (total\_amount > 0),

&#x20;   ->     FOREIGN KEY (customer\_id) REFERENCES Customers(customer\_id)

&#x20;   -> );

mysql> insert into Orders values (101, 2, 2026-06-17, 2000.54);

ERROR 1292 (22007): Incorrect date value: '2003' for column 'order\_date' at row 1

mysql> insert into Orders values (101, 2, "2026-06-17", 2000.54);

Query OK, 1 row affected (0.03 sec)



mysql> insert into Orders values (102, 1, "2026-06-01", 2000);

Query OK, 1 row affected (0.03 sec)



mysql> insert into Orders values (103, 3, "2025-11-01", 2500);

Query OK, 1 row affected (0.03 sec)



mysql> insert into Orders values (104, 4, "2025-11-30", 2501.75);

Query OK, 1 row affected (0.01 sec)



mysql> insert into Orders values (105, 5, "2026-03-30", 4000);

Query OK, 1 row affected (0.01 sec)



mysql> insert into Orders values (105, 5, "2025-12-31", 4500);

ERROR 1062 (23000): Duplicate entry '105' for key 'orders.PRIMARY'

mysql> insert into Orders values (106, 6, "2025-12-31", 4500);

Query OK, 1 row affected (0.03 sec)



mysql> insert into Orders values (107, 7, "2026-01-31", 4800.8);

Query OK, 1 row affected (0.01 sec)



mysql> select\* from orders;

+----------+-------------+------------+--------------+

| order\_id | customer\_id | order\_date | total\_amount |

+----------+-------------+------------+--------------+

|      101 |           2 | 2026-06-17 |      2000.54 |

|      102 |           1 | 2026-06-01 |      2000.00 |

|      103 |           3 | 2025-11-01 |      2500.00 |

|      104 |           4 | 2025-11-30 |      2501.75 |

|      105 |           5 | 2026-03-30 |      4000.00 |

|      106 |           6 | 2025-12-31 |      4500.00 |

|      107 |           7 | 2026-01-31 |      4800.80 |

+----------+-------------+------------+--------------+

7 rows in set (0.00 sec)



**Que 5 :-**



mysql> SELECT

&#x20;   ->     c.country,

&#x20;   ->     COUNT(o.orderNumber) AS OrderCount

&#x20;   -> FROM customers c

&#x20;   -> INNER JOIN orders o

&#x20;   ->     ON c.customerNumber = o.customerNumber

&#x20;   -> GROUP BY c.country

&#x20;   -> ORDER BY OrderCount DESC

&#x20;   -> LIMIT 5;

+-------------+------------+

| country     | OrderCount |

+-------------+------------+

| USA         |        112 |

| France      |         37 |

| Spain       |         36 |

| Australia   |         19 |

| New Zealand |         15 |

+-------------+------------+

5 rows in set (0.03 sec)



mysql>

&#x09;











**Que 6** 



mysql>



mysql> CREATE TABLE Project (

&#x20;   ->     EmployeeID INT AUTO\_INCREMENT PRIMARY KEY,

&#x20;   ->     FullName VARCHAR(50) NOT NULL,

&#x20;   ->     Gender VARCHAR(10) CHECK (Gender IN ('Male', 'Female')),

&#x20;   ->     ManagerID INT

&#x20;   -> );

Query OK, 0 rows affected (0.11 sec)



mysql> insert into project values (1,"Pranaya","Male",3);

Query OK, 1 row affected (0.04 sec)



mysql> insert into project values (2,"Priyanka","Female",1);

Query OK, 1 row affected (0.02 sec)



mysql> insert into project values (3,"Preety","Female",Null);

Query OK, 1 row affected (0.01 sec)



mysql> insert into project values (4,"Anurag","Male",1);

Query OK, 1 row affected (0.02 sec)



mysql> insert into project values (5,"Sambit","Male",1);

Query OK, 1 row affected (0.01 sec)



mysql> insert into project values (6,"Rajesh","Male",3);

Query OK, 1 row affected (0.03 sec)



mysql> insert into project values (7,"Heena","Female",3);

Query OK, 1 row affected (0.03 sec)



mysql> select \* from project;

+------------+----------+--------+-----------+

| EmployeeID | FullName | Gender | ManagerID |

+------------+----------+--------+-----------+

|          1 | Pranaya  | Male   |         3 |

|          2 | Priyanka | Female |         1 |

|          3 | Preety   | Female |      NULL |

|          4 | Anurag   | Male   |         1 |

|          5 | Sambit   | Male   |         1 |

|          6 | Rajesh   | Male   |         3 |

|          7 | Heena    | Female |         3 |

+------------+----------+--------+-----------+

7 rows in set (0.01 sec)



mysql> select emp.employeeid , emp.fullname as employee\_Name ,mgr.fullname as Manager\_Name from project as emp inner join  project as mgr on emp.ManagerID = mgr.EmployeeID;

+------------+---------------+--------------+

| employeeid | employee\_Name | Manager\_Name |

+------------+---------------+--------------+

|          1 | Pranaya       | Preety       |

|          2 | Priyanka      | Pranaya      |

|          4 | Anurag        | Pranaya      |

|          5 | Sambit        | Pranaya      |

|          6 | Rajesh        | Preety       |

|          7 | Heena         | Preety       |

+------------+---------------+--------------+

6 rows in set (0.00 sec)



**Que 7 :-**







mysql> Create table Facility (Facility\_id INT, Name Varchar(100), State varchar(100), Country Varchar(100));

Query OK, 0 rows affected (0.07 sec)



mysql> desc facility;

+-------------+--------------+------+-----+---------+-------+

| Field       | Type         | Null | Key | Default | Extra |

+-------------+--------------+------+-----+---------+-------+

| Facility\_id | int          | YES  |     | NULL    |       |

| Name        | varchar(100) | YES  |     | NULL    |       |

| State       | varchar(100) | YES  |     | NULL    |       |

| Country     | varchar(100) | YES  |     | NULL    |       |

+-------------+--------------+------+-----+---------+-------+

4 rows in set (0.05 sec)



mysql> ALTER TABLE Facility

&#x20;   -> MODIFY Facility\_ID INT NOT NULL AUTO\_INCREMENT,

&#x20;   -> ADD PRIMARY KEY (Facility\_ID);

Query OK, 0 rows affected (0.11 sec)

Records: 0  Duplicates: 0  Warnings: 0



mysql> Desc facility;

+-------------+--------------+------+-----+---------+----------------+

| Field       | Type         | Null | Key | Default | Extra          |

+-------------+--------------+------+-----+---------+----------------+

| Facility\_ID | int          | NO   | PRI | NULL    | auto\_increment |

| Name        | varchar(100) | YES  |     | NULL    |                |

| State       | varchar(100) | YES  |     | NULL    |                |

| Country     | varchar(100) | YES  |     | NULL    |                |

+-------------+--------------+------+-----+---------+----------------+

4 rows in set (0.01 sec)



mysql> ALTER TABLE Facility

&#x20;   -> ADD COLUMN City VARCHAR(100) NOT NULL AFTER Name;

Query OK, 0 rows affected (0.07 sec)

Records: 0  Duplicates: 0  Warnings: 0



mysql> desc facility;

+-------------+--------------+------+-----+---------+----------------+

| Field       | Type         | Null | Key | Default | Extra          |

+-------------+--------------+------+-----+---------+----------------+

| Facility\_ID | int          | NO   | PRI | NULL    | auto\_increment |

| Name        | varchar(100) | YES  |     | NULL    |                |

| City        | varchar(100) | NO   |     | NULL    |                |

| State       | varchar(100) | YES  |     | NULL    |                |

| Country     | varchar(100) | YES  |     | NULL    |                |

+-------------+--------------+------+-----+---------+----------------+

5 rows in set (0.00 sec)



mysql>

**Que 8 ***

mysql> CREATE VIEW product_category_sales AS
    -> SELECT
    ->     pl.productLine,
    ->     SUM(od.quantityOrdered * od.priceEach) AS total_sales,
    ->     COUNT(DISTINCT od.orderNumber) AS number_of_orders
    -> FROM ProductLines pl
    -> JOIN Products p
    ->     ON pl.productLine = p.productLine
    -> JOIN OrderDetails od
    ->     ON p.productCode = od.productCode
    -> GROUP BY pl.productLine;
Query OK, 0 rows affected (0.09 sec)

mysql> SELECT *
    -> FROM product_category_sales;
+------------------+-------------+------------------+
| productLine      | total_sales | number_of_orders |
+------------------+-------------+------------------+
| Classic Cars     |  3853922.49 |              209 |
| Motorcycles      |  1121426.12 |               79 |
| Planes           |   954637.54 |               66 |
| Ships            |   663998.34 |               68 |
| Trains           |   188532.92 |               47 |
| Trucks and Buses |  1024113.57 |               75 |
| Vintage Cars     |  1797559.63 |              187 |
+------------------+-------------+------------------+
7 rows in set (0.04 sec)

**Que 9**  (Query is written in MySQL workbench and output is from command prompt

CREATE DEFINER=`root`@`localhost` PROCEDURE `Get_country_payments`(
    IN p_year INT, 
    IN p_country VARCHAR(50)
)
BEGIN
 SELECT
        YEAR(p.paymentDate) AS payment_year,
        c.country,
        CONCAT(ROUND(SUM(p.amount)/1000,0), ' K') AS total_amount
    FROM Customers c
    JOIN Payments p
        ON c.customerNumber = p.customerNumber
    WHERE YEAR(p.paymentDate) = p_year
      AND c.country = p_country
    GROUP BY YEAR(p.paymentDate), c.country;
    END


mysql> call Get_country_payments (2003,"France");
+--------------+---------+--------------+
| payment_year | country | total_amount |
+--------------+---------+--------------+
|         2003 | France  | 283 K        |
+--------------+---------+--------------+
1 row in set (0.04 sec)

Query OK, 0 rows affected (0.05 sec)

mysql>


**Que 10 a **

mysql> SELECT
    ->     customerNumber,
    ->     customerName,
    ->     order_count,
    ->     RANK() OVER (ORDER BY order_count DESC) AS customer_rank
    -> FROM
    -> (
    ->     SELECT
    ->         c.customerNumber,
    ->         c.customerName,
    ->         COUNT(o.orderNumber) AS order_count
    ->     FROM Customers c
    ->     JOIN Orders o
    ->         ON c.customerNumber = o.customerNumber
    ->     GROUP BY c.customerNumber, c.customerName
    -> ) AS customer_orders;
+----------------+------------------------------------+-------------+---------------+
| customerNumber | customerName                       | order_count | customer_rank |
+----------------+------------------------------------+-------------+---------------+
|            141 | Euro+ Shopping Channel             |          26 |             1 |
|            124 | Mini Gifts Distributors Ltd.       |          17 |             2 |
|            114 | Australian Collectors, Co.         |           5 |             3 |
|            353 | Reims Collectables                 |           5 |             3 |
|            145 | Danish Wholesale Imports           |           5 |             3 |
|            148 | Dragon Souveniers, Ltd.            |           5 |             3 |
|            323 | Down Under Souveniers, Inc         |           5 |             3 |
|            381 | Royale Belge                       |           4 |             8 |
|            276 | Anna's Decorations, Ltd            |           4 |             8 |
|            119 | La Rochelle Gifts                  |           4 |             8 |
|            121 | Baane Mini Imports                 |           4 |             8 |
|            128 | Blauer See Auto, Co.               |           4 |             8 |
|            131 | Land of Toys Inc.                  |           4 |             8 |
|            144 | Volvo Model Replicas, Co           |           4 |             8 |
|            496 | Kelly's Gift Shop                  |           4 |             8 |
|            151 | Muscle Machine Inc                 |           4 |             8 |
|            157 | Diecast Classics Inc.              |           4 |             8 |
|            161 | Technics Stores Inc.               |           4 |             8 |
|            166 | Handji Gifts& Co                   |           4 |             8 |
|            450 | The Sharp Gifts Warehouse          |           4 |             8 |
|            282 | Souveniers And Things Co.          |           4 |             8 |
|            398 | Tokyo Collectables, Ltd            |           4 |             8 |
|            382 | Salzburg Collectables              |           4 |             8 |
|            321 | Corporate Gift Ideas Co.           |           4 |             8 |
|            103 | Atelier graphique                  |           3 |            25 |
|            112 | Signal Gift Stores                 |           3 |            25 |
|            129 | Mini Wheels Co.                    |           3 |            25 |
|            167 | Herkku Gifts                       |           3 |            25 |
|            448 | Scandinavian Gift Ideas            |           3 |            25 |
|            172 | La Corne D'abondance, Co.          |           3 |            25 |
|            452 | Mini Auto Werke                    |           3 |            25 |
|            175 | Gift Depot Inc.                    |           3 |            25 |
|            333 | Australian Gift Network, Co        |           3 |            25 |
|            181 | Vitachrome Inc.                    |           3 |            25 |
|            186 | Toys of Finland, Co.               |           3 |            25 |
|            187 | AV Stores, Co.                     |           3 |            25 |
|            458 | Corrida Auto Replicas, Ltd         |           3 |            25 |
|            198 | Auto-Moto Classics Inc.            |           3 |            25 |
|            201 | UK Collectables, Ltd.              |           3 |            25 |
|            462 | FunGiftIdeas.com                   |           3 |            25 |
|            471 | Australian Collectables, Ltd       |           3 |            25 |
|            205 | Toys4GrownUps.com                  |           3 |            25 |
|            209 | Mini Caravy                        |           3 |            25 |
|            486 | Motor Mint Distributors Inc.       |           3 |            25 |
|            216 | Enaco Distributors                 |           3 |            25 |
|            233 | Québec Home Shopping Network       |           3 |            25 |
|            242 | Alpha Cognac                       |           3 |            25 |
|            250 | Lyon Souveniers                    |           3 |            25 |
|            278 | Rovelli Gifts                      |           3 |            25 |
|            146 | Saveley & Henriot, Co.             |           3 |            25 |
|            311 | Oulu Toy Supplies, Inc.            |           3 |            25 |
|            314 | Petit Auto                         |           3 |            25 |
|            320 | Mini Creations Ltd.                |           3 |            25 |
|            324 | Stylish Desk Decors, Co.           |           3 |            25 |
|            328 | Tekni Collectables Inc.            |           3 |            25 |
|            334 | Suominen Souveniers                |           3 |            25 |
|            350 | Marseille Mini Autos               |           3 |            25 |
|            357 | GiftsForHim.com                    |           3 |            25 |
|            362 | Gifts4AllAges.com                  |           3 |            25 |
|            363 | Online Diecast Creations Co.       |           3 |            25 |
|            379 | Collectables For Less Inc.         |           3 |            25 |
|            385 | Cruz & Sons Co.                    |           3 |            25 |
|            386 | L'ordine Souveniers                |           3 |            25 |
|            406 | Auto Canal+ Petit                  |           3 |            25 |
|            412 | Extreme Desk Decorations, Ltd      |           3 |            25 |
|            424 | Classic Legends Inc.               |           3 |            25 |
|            447 | Gift Ideas Corp.                   |           3 |            25 |
|            171 | Daedalus Designs Imports           |           2 |            68 |
|            173 | Cambridge Collectables Co.         |           2 |            68 |
|            177 | Osaka Souveniers Co.               |           2 |            68 |
|            189 | Clover Collections, Co.            |           2 |            68 |
|            202 | Canadian Gift Exchange Network     |           2 |            68 |
|            204 | Online Mini Collectables           |           2 |            68 |
|            211 | King Kong Collectables, Co.        |           2 |            68 |
|            227 | Heintze Collectables               |           2 |            68 |
|            319 | Mini Classics                      |           2 |            68 |
|            239 | Collectable Mini Designs Co.       |           2 |            68 |
|            339 | Classic Gift Ideas, Inc            |           2 |            68 |
|            344 | CAF Imports                        |           2 |            68 |
|            347 | Men 'R' US Retailers, Ltd.         |           2 |            68 |
|            299 | Norway Gifts By Mail, Co.          |           2 |            68 |
|            256 | Auto Associés & Cie.               |           2 |            68 |
|            219 | Boards & Toys Co.                  |           2 |            68 |
|            260 | Royal Canadian Collectables, Ltd.  |           2 |            68 |
|            259 | Toms Spezialitäten, Ltd            |           2 |            68 |
|            456 | Microscale Inc.                    |           2 |            68 |
|            286 | Marta's Replicas Co.               |           2 |            68 |
|            298 | Vida Sport, Ltd                    |           2 |            68 |
|            249 | Amica Models & Co.                 |           2 |            68 |
|            473 | Frau da Collezione                 |           2 |            68 |
|            475 | West Coast Collectables Co.        |           2 |            68 |
|            484 | Iberia Gift Imports, Corp.         |           2 |            68 |
|            240 | giftsbymail.co.uk                  |           2 |            68 |
|            487 | Signal Collectibles Ltd.           |           2 |            68 |
|            489 | Double Decker Gift Stores, Ltd     |           2 |            68 |
|            495 | Diecast Collectables               |           2 |            68 |
|            455 | Super Scale Inc.                   |           2 |            68 |
|            415 | Bavarian Collectables Imports, Co. |           1 |            98 |
+----------------+------------------------------------+-------------+---------------+
98 rows in set (0.03 sec)

***Que 10b ***


mysql> WITH monthly_orders AS
    -> (
    ->     SELECT
    ->         YEAR(orderDate) AS order_year,
    ->         MONTH(orderDate) AS month_no,
    ->         MONTHNAME(orderDate) AS month_name,
    ->         COUNT(orderNumber) AS order_count
    ->     FROM orders
    ->     GROUP BY
    ->         YEAR(orderDate),
    ->         MONTH(orderDate),
    ->         MONTHNAME(orderDate)
    -> )
    ->
    -> SELECT
    ->     order_year,
    ->     month_name,
    ->     order_count,
    ->     CONCAT(
    ->         ROUND(
    ->             (
    ->                 (order_count - LAG(order_count) OVER (PARTITION BY month_no ORDER BY order_year))
    ->                 /
    ->                 LAG(order_count) OVER (PARTITION BY month_no ORDER BY order_year)
    ->             ) * 100,
    ->             0
    ->         ),
    ->         '%'
    ->     ) AS YoY_Percentage
    -> FROM monthly_orders
    -> ORDER BY order_year, month_no;
+------------+------------+-------------+----------------+
| order_year | month_name | order_count | YoY_Percentage |
+------------+------------+-------------+----------------+
|       2003 | January    |           5 | NULL           |
|       2003 | February   |           3 | NULL           |
|       2003 | March      |           6 | NULL           |
|       2003 | April      |           7 | NULL           |
|       2003 | May        |           6 | NULL           |
|       2003 | June       |           7 | NULL           |
|       2003 | July       |           7 | NULL           |
|       2003 | August     |           5 | NULL           |
|       2003 | September  |           8 | NULL           |
|       2003 | October    |          18 | NULL           |
|       2003 | November   |          30 | NULL           |
|       2003 | December   |           9 | NULL           |
|       2004 | January    |           8 | 60%            |
|       2004 | February   |          11 | 267%           |
|       2004 | March      |           8 | 33%            |
|       2004 | April      |          10 | 43%            |
|       2004 | May        |           8 | 33%            |
|       2004 | June       |          12 | 71%            |
|       2004 | July       |          11 | 57%            |
|       2004 | August     |          12 | 140%           |
|       2004 | September  |          12 | 50%            |
|       2004 | October    |          13 | -28%           |
|       2004 | November   |          33 | 10%            |
|       2004 | December   |          13 | 44%            |
|       2005 | January    |          12 | 50%            |
|       2005 | February   |          12 | 9%             |
|       2005 | March      |          13 | 63%            |
|       2005 | April      |          12 | 20%            |
|       2005 | May        |          15 | 88%            |
+------------+------------+-------------+----------------+

****Que 11***

mysql> SELECT
    ->     productLine,
    ->     COUNT(*) AS product_count
    -> FROM Products
    -> WHERE buyPrice > (
    ->     SELECT AVG(buyPrice)
    ->     FROM Products
    -> )
    -> GROUP BY productLine;
+------------------+---------------+
| productLine      | product_count |
+------------------+---------------+
| Classic Cars     |            24 |
| Motorcycles      |             6 |
| Planes           |             5 |
| Ships            |             1 |
| Trains           |             1 |
| Trucks and Buses |             7 |
| Vintage Cars     |            10 |
+------------------+---------------+

** Que12***  

mysql> CREATE TABLE Emp_EH (
    ->     EmpID INT PRIMARY KEY,
    ->     EmpName VARCHAR(100),
    ->     EmailAddress VARCHAR(100)
    -> );
Query OK, 0 rows affected (0.08 sec)



***Procedure is created in MySQL workbench****

CREATE DEFINER=`root`@`localhost` PROCEDURE `Insert_Emp_EH`(
    IN p_EmpID INT,
    IN p_EmpName VARCHAR(100),
    IN p_EmailAddress VARCHAR(100))
BEGIN
 DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        SELECT 'Error occurred' AS Message;
    END;

    INSERT INTO Emp_EH(EmpID, EmpName, EmailAddress)
    VALUES (p_EmpID, p_EmpName, p_EmailAddress);

    SELECT 'Record Inserted Successfully' AS Message;

END

***Outcome in command prompt***** 

mysql> call Insert_Emp_EH(101, 'Alex', 'Alex@gmail');
+------------------------------+
| Message                      |
+------------------------------+
| Record Inserted Successfully |
+------------------------------+
1 row in set (0.04 sec)

Query OK, 0 rows affected (0.04 sec)

mysql> CALL Insert_Emp_EH(101, 'Peter', 'Peter@gmail');
+----------------+
| Message        |
+----------------+
| Error occurred |
+----------------+
1 row in set (0.04 sec)

Query OK, 0 rows affected (0.04 sec)

**Que13*** 
*Create table in command prompt*

mysql> CREATE TABLE Emp_BIT (
    ->     Name VARCHAR(50),
    ->     Occupation VARCHAR(50),
    ->     Working_date DATE,
    ->     Working_hours INT
    -> );
Query OK, 0 rows affected (0.06 sec)

mysql> desc emp_bit;
+---------------+-------------+------+-----+---------+-------+
| Field         | Type        | Null | Key | Default | Extra |
+---------------+-------------+------+-----+---------+-------+
| Name          | varchar(50) | YES  |     | NULL    |       |
| Occupation    | varchar(50) | YES  |     | NULL    |       |
| Working_date  | date        | YES  |     | NULL    |       |
| Working_hours | int         | YES  |     | NULL    |       |
+---------------+-------------+------+-----+---------+-------+
4 rows in set (0.03 sec)

*Create trigger in workbench *

CREATE DEFINER=`root`@`localhost` TRIGGER `emp_bit_BEFORE_INSERT` BEFORE INSERT ON `emp_bit` FOR EACH ROW BEGIN
 IF NEW.Working_hours < 0 THEN
        SET NEW.Working_hours = ABS(NEW.Working_hours);
    END IF;
END

*Query for trigger to insert values in table Emp_BIT*

mysql> INSERT INTO Emp_BIT VALUES
    -> ('Alex', 'Scientist', '2025-10-04', 12), ('Peter', 'Engineer', '2022-10-04', 10), ('Nia', 'Actor', '2024-10-04', 13);
Query OK, 3 rows affected (0.01 sec)
Records: 3  Duplicates: 0  Warnings: 0

mysql> select * from Emp_BIT;
+-------+------------+--------------+---------------+
| Name  | Occupation | Working_date | Working_hours |
+-------+------------+--------------+---------------+
| Alex  | Scientist  | 2025-10-04   |            12 |
| Peter | Engineer   | 2022-10-04   |            10 |
| Nia   | Actor      | 2024-10-04   |            13 |
+-------+------------+--------------+---------------+
3 rows in set (0.00 sec)

mysql> INSERT INTO Emp_BIT
    -> VALUES ('Alexander', 'Manager', '2020-11-05', -7);
Query OK, 1 row affected (0.00 sec)

mysql> select * from Emp_BIT;
+-----------+------------+--------------+---------------+
| Name      | Occupation | Working_date | Working_hours |
+-----------+------------+--------------+---------------+
| Alex      | Scientist  | 2025-10-04   |            12 |
| Peter     | Engineer   | 2022-10-04   |            10 |
| Nia       | Actor      | 2024-10-04   |            13 |
| Alexander | Manager    | 2020-11-05   |             7 |
+-----------+------------+--------------+---------------+
4 rows in set (0.00 sec)

