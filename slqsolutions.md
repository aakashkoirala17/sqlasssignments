Solved Tasks:

mysql> SELECT customerName, creditLimit
    -> FROM customers
    -> WHERE creditLimit > 20000;
+------------------------------------+-------------+
| customerName                       | creditLimit |
+------------------------------------+-------------+
| Atelier graphique                  |    21000.00 |
| Signal Gift Stores                 |    71800.00 |
| Australian Collectors, Co.         |   117300.00 |
| La Rochelle Gifts                  |   118200.00 |
| Baane Mini Imports                 |    81700.00 |
| Mini Gifts Distributors Ltd.       |   210500.00 |
| Blauer See Auto, Co.               |    59700.00 |
| Mini Wheels Co.                    |    64600.00 |
| Land of Toys Inc.                  |   114900.00 |
| Euro+ Shopping Channel             |   227600.00 |
| Volvo Model Replicas, Co           |    53100.00 |
| Danish Wholesale Imports           |    83400.00 |
| Saveley & Henriot, Co.             |   123900.00 |
| Dragon Souveniers, Ltd.            |   103800.00 |
| Muscle Machine Inc                 |   138500.00 |
| Diecast Classics Inc.              |   100600.00 |
| Technics Stores Inc.               |    84600.00 |
| Handji Gifts& Co                   |    97900.00 |
| Herkku Gifts                       |    96800.00 |
| Daedalus Designs Imports           |    82900.00 |
| La Corne D'abondance, Co.          |    84300.00 |
| Cambridge Collectables Co.         |    43400.00 |
| Gift Depot Inc.                    |    84300.00 |
| Osaka Souveniers Co.               |    81200.00 |
| Vitachrome Inc.                    |    76400.00 |
| Toys of Finland, Co.               |    96500.00 |
| AV Stores, Co.                     |   136800.00 |
| Clover Collections, Co.            |    69400.00 |
| Auto-Moto Classics Inc.            |    23000.00 |
| UK Collectables, Ltd.              |    92700.00 |
| Canadian Gift Exchange Network     |    90300.00 |
| Online Mini Collectables           |    68700.00 |
| Toys4GrownUps.com                  |    90700.00 |
| Mini Caravy                        |    53800.00 |
| King Kong Collectables, Co.        |    58600.00 |
| Enaco Distributors                 |    60300.00 |
| Heintze Collectables               |   120800.00 |
| Québec Home Shopping Network       |    48700.00 |
| Collectable Mini Designs Co.       |   105000.00 |
| giftsbymail.co.uk                  |    93900.00 |
| Alpha Cognac                       |    61100.00 |
| Amica Models & Co.                 |   113000.00 |
| Lyon Souveniers                    |    68100.00 |
| Auto Associés & Cie.               |    77900.00 |
| Toms Spezialitäten, Ltd            |   120400.00 |
| Royal Canadian Collectables, Ltd.  |    89600.00 |
| Anna's Decorations, Ltd            |   107800.00 |
| Rovelli Gifts                      |   119600.00 |
| Souveniers And Things Co.          |    93300.00 |
| Marta's Replicas Co.               |   123700.00 |
| Vida Sport, Ltd                    |   141300.00 |
| Norway Gifts By Mail, Co.          |    95100.00 |
| Oulu Toy Supplies, Inc.            |    90500.00 |
| Petit Auto                         |    79900.00 |
| Mini Classics                      |   102700.00 |
| Mini Creations Ltd.                |    94500.00 |
| Corporate Gift Ideas Co.           |   105000.00 |
| Down Under Souveniers, Inc         |    88000.00 |
| Stylish Desk Decors, Co.           |    77000.00 |
| Tekni Collectables Inc.            |    43000.00 |
| Australian Gift Network, Co        |    51600.00 |
| Suominen Souveniers                |    98800.00 |
| Classic Gift Ideas, Inc            |    81100.00 |
| CAF Imports                        |    59600.00 |
| Men 'R' US Retailers, Ltd.         |    57700.00 |
| Marseille Mini Autos               |    65000.00 |
| Reims Collectables                 |    81100.00 |
| GiftsForHim.com                    |    77700.00 |
| Gifts4AllAges.com                  |    41900.00 |
| Online Diecast Creations Co.       |   114200.00 |
| Collectables For Less Inc.         |    70700.00 |
| Royale Belge                       |    23500.00 |
| Salzburg Collectables              |    71700.00 |
| Cruz & Sons Co.                    |    81500.00 |
| L'ordine Souveniers                |   121400.00 |
| Tokyo Collectables, Ltd            |    94400.00 |
| Auto Canal+ Petit                  |    95000.00 |
| Extreme Desk Decorations, Ltd      |    86800.00 |
| Bavarian Collectables Imports, Co. |    77000.00 |
| Classic Legends Inc.               |    67500.00 |
| Gift Ideas Corp.                   |    49700.00 |
| Scandinavian Gift Ideas            |   116400.00 |
| The Sharp Gifts Warehouse          |    77600.00 |
| Mini Auto Werke                    |    45300.00 |
| Super Scale Inc.                   |    95400.00 |
| Microscale Inc.                    |    39800.00 |
| Corrida Auto Replicas, Ltd         |   104600.00 |
| FunGiftIdeas.com                   |    85800.00 |
| Australian Collectables, Ltd       |    60300.00 |
| Frau da Collezione                 |    34800.00 |
| West Coast Collectables Co.        |    55400.00 |
| Iberia Gift Imports, Corp.         |    65700.00 |
| Motor Mint Distributors Inc.       |    72600.00 |
| Signal Collectibles Ltd.           |    60300.00 |
| Double Decker Gift Stores, Ltd     |    43300.00 |
| Diecast Collectables               |    85100.00 |
| Kelly's Gift Shop                  |   110000.00 |
+------------------------------------+-------------+
97 rows in set (0.002 sec)

mysql> SELECT e.firstName, e.lastName
    -> FROM employees e
    -> JOIN employees m ON e.reportsTo = m.employeeNumber
    -> WHERE m.jobTitle = 'VP Sales';
+-----------+-----------+
| firstName | lastName  |
+-----------+-----------+
| William   | Patterson |
| Gerard    | Bondur    |
| Anthony   | Bow       |
| Mami      | Nishi     |
+-----------+-----------+
4 rows in set (0.001 sec)

mysql> SELECT customerName, state, country, creditLimit
    -> FROM customers
    -> WHERE country = 'USA'
    -> AND state IS NOT NULL
    -> AND creditLimit BETWEEN 100000 AND 200000;
+------------------------------+-------+---------+-------------+
| customerName                 | state | country | creditLimit |
+------------------------------+-------+---------+-------------+
| Land of Toys Inc.            | NY    | USA     |   114900.00 |
| Muscle Machine Inc           | NY    | USA     |   138500.00 |
| Diecast Classics Inc.        | PA    | USA     |   100600.00 |
| Collectable Mini Designs Co. | CA    | USA     |   105000.00 |
| Marta's Replicas Co.         | MA    | USA     |   123700.00 |
| Mini Classics                | NY    | USA     |   102700.00 |
| Corporate Gift Ideas Co.     | CA    | USA     |   105000.00 |
| Online Diecast Creations Co. | NH    | USA     |   114200.00 |
+------------------------------+-------+---------+-------------+
8 rows in set (0.001 sec)

mysql> SELECT e.firstName, e.lastName
    -> FROM employees e
    -> JOIN employees m ON e.reportsTo = m.employeeNumber
    -> WHERE m.jobTitle LIKE '%Sales Manager%';
+-----------+-----------+
| firstName | lastName  |
+-----------+-----------+
| Andy      | Fixter    |
| Peter     | Marsh     |
| Tom       | King      |
| Leslie    | Jennings  |
| Leslie    | Thompson  |
| Julie     | Firrelli  |
| Steve     | Patterson |
| Foon Yue  | Tseng     |
| George    | Vanauf    |
+-----------+-----------+
9 rows in set (0.001 sec)

mysql> SELECT country, AVG(creditLimit) AS avg_credit
    -> FROM customers
    -> GROUP BY country;
+--------------+---------------+
| country      | avg_credit    |
+--------------+---------------+
| France       |  77691.666667 |
| USA          |  78102.777778 |
| Australia    |  86060.000000 |
| Norway       |  81700.000000 |
| Poland       |      0.000000 |
| Germany      |  19776.923077 |
| Spain        |  73971.428571 |
| Sweden       |  84750.000000 |
| Denmark      | 102100.000000 |
| Singapore    |  67233.333333 |
| Norway       |  95950.000000 |
| Portugal     |      0.000000 |
| Japan        |  87800.000000 |
| Finland      |  95266.666667 |
| UK           |  88740.000000 |
| Ireland      |  34700.000000 |
| Canada       |  76200.000000 |
| Hong Kong    |  58600.000000 |
| Italy        |  97200.000000 |
| Switzerland  |  47100.000000 |
| Netherlands  |      0.000000 |
| Belgium      |  51700.000000 |
| New Zealand  |  90625.000000 |
| South Africa |      0.000000 |
| Austria      |  58500.000000 |
| Philippines  |  81500.000000 |
| Russia       |      0.000000 |
| Israel       |      0.000000 |
+--------------+---------------+
28 rows in set (0.003 sec)

mysql> SELECT orderDate, customerNumber, COUNT(*) AS total_orders
    -> FROM orders
    -> GROUP BY orderDate, customerNumber
    -> HAVING COUNT(*) > 10;
Empty set (0.001 sec)

mysql> SELECT 
    ->     firstName,
    ->     jobTitle,
    ->     (SELECT COUNT(*) 
    ->      FROM employees e2 
    ->      WHERE e2.reportsTo = e1.employeeNumber) AS total_supervisee
    -> FROM employees e1;
+-----------+----------------------+------------------+
| firstName | jobTitle             | total_supervisee |
+-----------+----------------------+------------------+
| Diane     | President            |                2 |
| Mary      | VP Sales             |                4 |
| Jeff      | VP Marketing         |                0 |
| William   | Sales Manager (APAC) |                3 |
| Gerard    | Sale Manager (EMEA)  |                6 |
| Anthony   | Sales Manager (NA)   |                6 |
| Leslie    | Sales Rep            |                0 |
| Leslie    | Sales Rep            |                0 |
| Julie     | Sales Rep            |                0 |
| Steve     | Sales Rep            |                0 |
| Foon Yue  | Sales Rep            |                0 |
| George    | Sales Rep            |                0 |
| Loui      | Sales Rep            |                0 |
| Gerard    | Sales Rep            |                0 |
| Pamela    | Sales Rep            |                0 |
| Larry     | Sales Rep            |                0 |
| Barry     | Sales Rep            |                0 |
| Andy      | Sales Rep            |                0 |
| Peter     | Sales Rep            |                0 |
| Tom       | Sales Rep            |                0 |
| Mami      | Sales Rep            |                1 |
| Yoshimi   | Sales Rep            |                0 |
| Martin    | Sales Rep            |                0 |
+-----------+----------------------+------------------+
23 rows in set (0.002 sec)

mysql> SELECT orderDate, customerNumber, COUNT(*) AS total_orders
    -> FROM orders
    -> GROUP BY orderDate, customerNumber
    -> HAVING COUNT(*) > 10;
Empty set (0.001 sec)

mysql> SELECT 
    ->     m.firstName AS supervisor_name,
    ->     m.jobTitle,
    ->     COUNT(e.employeeNumber) AS total_supervisee
    -> FROM employees m
    -> LEFT JOIN employees e ON e.reportsTo = m.employeeNumber
    -> GROUP BY m.employeeNumber;
+-----------------+----------------------+------------------+
| supervisor_name | jobTitle             | total_supervisee |
+-----------------+----------------------+------------------+
| Diane           | President            |                2 |
| Mary            | VP Sales             |                4 |
| Jeff            | VP Marketing         |                0 |
| William         | Sales Manager (APAC) |                3 |
| Gerard          | Sale Manager (EMEA)  |                6 |
| Anthony         | Sales Manager (NA)   |                6 |
| Leslie          | Sales Rep            |                0 |
| Leslie          | Sales Rep            |                0 |
| Julie           | Sales Rep            |                0 |
| Steve           | Sales Rep            |                0 |
| Foon Yue        | Sales Rep            |                0 |
| George          | Sales Rep            |                0 |
| Loui            | Sales Rep            |                0 |
| Gerard          | Sales Rep            |                0 |
| Pamela          | Sales Rep            |                0 |
| Larry           | Sales Rep            |                0 |
| Barry           | Sales Rep            |                0 |
| Andy            | Sales Rep            |                0 |
| Peter           | Sales Rep            |                0 |
| Tom             | Sales Rep            |                0 |
| Mami            | Sales Rep            |                1 |
| Yoshimi         | Sales Rep            |                0 |
| Martin          | Sales Rep            |                0 |
+-----------------+----------------------+------------------+
23 rows in set (0.001 sec)

mysql> WITH avg_credit AS (
    ->     SELECT AVG(creditLimit) AS avg_val FROM customers
    -> )
    -> SELECT customerName, creditLimit
    -> FROM customers, avg_credit
    -> WHERE creditLimit > avg_val;
+------------------------------------+-------------+
| customerName                       | creditLimit |
+------------------------------------+-------------+
| Signal Gift Stores                 |    71800.00 |
| Australian Collectors, Co.         |   117300.00 |
| La Rochelle Gifts                  |   118200.00 |
| Baane Mini Imports                 |    81700.00 |
| Mini Gifts Distributors Ltd.       |   210500.00 |
| Land of Toys Inc.                  |   114900.00 |
| Euro+ Shopping Channel             |   227600.00 |
| Danish Wholesale Imports           |    83400.00 |
| Saveley & Henriot, Co.             |   123900.00 |
| Dragon Souveniers, Ltd.            |   103800.00 |
| Muscle Machine Inc                 |   138500.00 |
| Diecast Classics Inc.              |   100600.00 |
| Technics Stores Inc.               |    84600.00 |
| Handji Gifts& Co                   |    97900.00 |
| Herkku Gifts                       |    96800.00 |
| Daedalus Designs Imports           |    82900.00 |
| La Corne D'abondance, Co.          |    84300.00 |
| Gift Depot Inc.                    |    84300.00 |
| Osaka Souveniers Co.               |    81200.00 |
| Vitachrome Inc.                    |    76400.00 |
| Toys of Finland, Co.               |    96500.00 |
| AV Stores, Co.                     |   136800.00 |
| Clover Collections, Co.            |    69400.00 |
| UK Collectables, Ltd.              |    92700.00 |
| Canadian Gift Exchange Network     |    90300.00 |
| Online Mini Collectables           |    68700.00 |
| Toys4GrownUps.com                  |    90700.00 |
| Heintze Collectables               |   120800.00 |
| Collectable Mini Designs Co.       |   105000.00 |
| giftsbymail.co.uk                  |    93900.00 |
| Amica Models & Co.                 |   113000.00 |
| Lyon Souveniers                    |    68100.00 |
| Auto Associés & Cie.               |    77900.00 |
| Toms Spezialitäten, Ltd            |   120400.00 |
| Royal Canadian Collectables, Ltd.  |    89600.00 |
| Anna's Decorations, Ltd            |   107800.00 |
| Rovelli Gifts                      |   119600.00 |
| Souveniers And Things Co.          |    93300.00 |
| Marta's Replicas Co.               |   123700.00 |
| Vida Sport, Ltd                    |   141300.00 |
| Norway Gifts By Mail, Co.          |    95100.00 |
| Oulu Toy Supplies, Inc.            |    90500.00 |
| Petit Auto                         |    79900.00 |
| Mini Classics                      |   102700.00 |
| Mini Creations Ltd.                |    94500.00 |
| Corporate Gift Ideas Co.           |   105000.00 |
| Down Under Souveniers, Inc         |    88000.00 |
| Stylish Desk Decors, Co.           |    77000.00 |
| Suominen Souveniers                |    98800.00 |
| Classic Gift Ideas, Inc            |    81100.00 |
| Reims Collectables                 |    81100.00 |
| GiftsForHim.com                    |    77700.00 |
| Online Diecast Creations Co.       |   114200.00 |
| Collectables For Less Inc.         |    70700.00 |
| Salzburg Collectables              |    71700.00 |
| Cruz & Sons Co.                    |    81500.00 |
| L'ordine Souveniers                |   121400.00 |
| Tokyo Collectables, Ltd            |    94400.00 |
| Auto Canal+ Petit                  |    95000.00 |
| Extreme Desk Decorations, Ltd      |    86800.00 |
| Bavarian Collectables Imports, Co. |    77000.00 |
| Scandinavian Gift Ideas            |   116400.00 |
| The Sharp Gifts Warehouse          |    77600.00 |
| Super Scale Inc.                   |    95400.00 |
| Corrida Auto Replicas, Ltd         |   104600.00 |
| FunGiftIdeas.com                   |    85800.00 |
| Motor Mint Distributors Inc.       |    72600.00 |
| Diecast Collectables               |    85100.00 |
| Kelly's Gift Shop                  |   110000.00 |
+------------------------------------+-------------+
69 rows in set (0.001 sec)

mysql> SELECT customerName, creditLimit,
    -> RANK() OVER (ORDER BY creditLimit DESC) AS rank_no
    -> FROM customers;
+------------------------------------+-------------+---------+
| customerName                       | creditLimit | rank_no |
+------------------------------------+-------------+---------+
| Euro+ Shopping Channel             |   227600.00 |       1 |
| Mini Gifts Distributors Ltd.       |   210500.00 |       2 |
| Vida Sport, Ltd                    |   141300.00 |       3 |
| Muscle Machine Inc                 |   138500.00 |       4 |
| AV Stores, Co.                     |   136800.00 |       5 |
| Saveley & Henriot, Co.             |   123900.00 |       6 |
| Marta's Replicas Co.               |   123700.00 |       7 |
| L'ordine Souveniers                |   121400.00 |       8 |
| Heintze Collectables               |   120800.00 |       9 |
| Toms Spezialitäten, Ltd            |   120400.00 |      10 |
| Rovelli Gifts                      |   119600.00 |      11 |
| La Rochelle Gifts                  |   118200.00 |      12 |
| Australian Collectors, Co.         |   117300.00 |      13 |
| Scandinavian Gift Ideas            |   116400.00 |      14 |
| Land of Toys Inc.                  |   114900.00 |      15 |
| Online Diecast Creations Co.       |   114200.00 |      16 |
| Amica Models & Co.                 |   113000.00 |      17 |
| Kelly's Gift Shop                  |   110000.00 |      18 |
| Anna's Decorations, Ltd            |   107800.00 |      19 |
| Collectable Mini Designs Co.       |   105000.00 |      20 |
| Corporate Gift Ideas Co.           |   105000.00 |      20 |
| Corrida Auto Replicas, Ltd         |   104600.00 |      22 |
| Dragon Souveniers, Ltd.            |   103800.00 |      23 |
| Mini Classics                      |   102700.00 |      24 |
| Diecast Classics Inc.              |   100600.00 |      25 |
| Suominen Souveniers                |    98800.00 |      26 |
| Handji Gifts& Co                   |    97900.00 |      27 |
| Herkku Gifts                       |    96800.00 |      28 |
| Toys of Finland, Co.               |    96500.00 |      29 |
| Super Scale Inc.                   |    95400.00 |      30 |
| Norway Gifts By Mail, Co.          |    95100.00 |      31 |
| Auto Canal+ Petit                  |    95000.00 |      32 |
| Mini Creations Ltd.                |    94500.00 |      33 |
| Tokyo Collectables, Ltd            |    94400.00 |      34 |
| giftsbymail.co.uk                  |    93900.00 |      35 |
| Souveniers And Things Co.          |    93300.00 |      36 |
| UK Collectables, Ltd.              |    92700.00 |      37 |
| Toys4GrownUps.com                  |    90700.00 |      38 |
| Oulu Toy Supplies, Inc.            |    90500.00 |      39 |
| Canadian Gift Exchange Network     |    90300.00 |      40 |
| Royal Canadian Collectables, Ltd.  |    89600.00 |      41 |
| Down Under Souveniers, Inc         |    88000.00 |      42 |
| Extreme Desk Decorations, Ltd      |    86800.00 |      43 |
| FunGiftIdeas.com                   |    85800.00 |      44 |
| Diecast Collectables               |    85100.00 |      45 |
| Technics Stores Inc.               |    84600.00 |      46 |
| La Corne D'abondance, Co.          |    84300.00 |      47 |
| Gift Depot Inc.                    |    84300.00 |      47 |
| Danish Wholesale Imports           |    83400.00 |      49 |
| Daedalus Designs Imports           |    82900.00 |      50 |
| Baane Mini Imports                 |    81700.00 |      51 |
| Cruz & Sons Co.                    |    81500.00 |      52 |
| Osaka Souveniers Co.               |    81200.00 |      53 |
| Classic Gift Ideas, Inc            |    81100.00 |      54 |
| Reims Collectables                 |    81100.00 |      54 |
| Petit Auto                         |    79900.00 |      56 |
| Auto Associés & Cie.               |    77900.00 |      57 |
| GiftsForHim.com                    |    77700.00 |      58 |
| The Sharp Gifts Warehouse          |    77600.00 |      59 |
| Stylish Desk Decors, Co.           |    77000.00 |      60 |
| Bavarian Collectables Imports, Co. |    77000.00 |      60 |
| Vitachrome Inc.                    |    76400.00 |      62 |
| Motor Mint Distributors Inc.       |    72600.00 |      63 |
| Signal Gift Stores                 |    71800.00 |      64 |
| Salzburg Collectables              |    71700.00 |      65 |
| Collectables For Less Inc.         |    70700.00 |      66 |
| Clover Collections, Co.            |    69400.00 |      67 |
| Online Mini Collectables           |    68700.00 |      68 |
| Lyon Souveniers                    |    68100.00 |      69 |
| Classic Legends Inc.               |    67500.00 |      70 |
| Iberia Gift Imports, Corp.         |    65700.00 |      71 |
| Marseille Mini Autos               |    65000.00 |      72 |
| Mini Wheels Co.                    |    64600.00 |      73 |
| Alpha Cognac                       |    61100.00 |      74 |
| Enaco Distributors                 |    60300.00 |      75 |
| Australian Collectables, Ltd       |    60300.00 |      75 |
| Signal Collectibles Ltd.           |    60300.00 |      75 |
| Blauer See Auto, Co.               |    59700.00 |      78 |
| CAF Imports                        |    59600.00 |      79 |
| King Kong Collectables, Co.        |    58600.00 |      80 |
| Men 'R' US Retailers, Ltd.         |    57700.00 |      81 |
| West Coast Collectables Co.        |    55400.00 |      82 |
| Mini Caravy                        |    53800.00 |      83 |
| Volvo Model Replicas, Co           |    53100.00 |      84 |
| Australian Gift Network, Co        |    51600.00 |      85 |
| Gift Ideas Corp.                   |    49700.00 |      86 |
| Québec Home Shopping Network       |    48700.00 |      87 |
| Mini Auto Werke                    |    45300.00 |      88 |
| Cambridge Collectables Co.         |    43400.00 |      89 |
| Double Decker Gift Stores, Ltd     |    43300.00 |      90 |
| Tekni Collectables Inc.            |    43000.00 |      91 |
| Gifts4AllAges.com                  |    41900.00 |      92 |
| Microscale Inc.                    |    39800.00 |      93 |
| Frau da Collezione                 |    34800.00 |      94 |
| Royale Belge                       |    23500.00 |      95 |
| Auto-Moto Classics Inc.            |    23000.00 |      96 |
| Atelier graphique                  |    21000.00 |      97 |
| Boards & Toys Co.                  |    11000.00 |      98 |
| Havel & Zbyszek Co                 |        0.00 |      99 |
| American Souvenirs Inc             |        0.00 |      99 |
| Porto Imports Co.                  |        0.00 |      99 |
| Asian Shopping Network, Co         |        0.00 |      99 |
| Natürlich Autos                    |        0.00 |      99 |
| ANG Resellers                      |        0.00 |      99 |
| Messner Shopping Network           |        0.00 |      99 |
| Franken Gifts, Co                  |        0.00 |      99 |
| BG&E Collectables                  |        0.00 |      99 |
| Schuyler Imports                   |        0.00 |      99 |
| Der Hund Imports                   |        0.00 |      99 |
| Cramer Spezialitäten, Ltd          |        0.00 |      99 |
| Asian Treasures, Inc.              |        0.00 |      99 |
| SAR Distributors, Co               |        0.00 |      99 |
| Kommission Auto                    |        0.00 |      99 |
| Lisboa Souveniers, Inc             |        0.00 |      99 |
| Precious Collectables              |        0.00 |      99 |
| Stuttgart Collectable Exchange     |        0.00 |      99 |
| Feuer Online Stores, Inc           |        0.00 |      99 |
| Warburg Exchange                   |        0.00 |      99 |
| Anton Designs, Ltd.                |        0.00 |      99 |
| Mit Vergnügen & Co.                |        0.00 |      99 |
| Kremlin Collectables, Co.          |        0.00 |      99 |
| Raanan Stores, Inc                 |        0.00 |      99 |
+------------------------------------+-------------+---------+
122 rows in set (0.002 sec)

mysql> SELECT customerName, creditLimit
    -> FROM (
    ->     SELECT customerName, creditLimit,
    ->     RANK() OVER (ORDER BY creditLimit DESC) AS rank_no
    ->     FROM customers
    -> ) t
    -> WHERE rank_no = 3;
+-----------------+-------------+
| customerName    | creditLimit |
+-----------------+-------------+
| Vida Sport, Ltd |   141300.00 |
+-----------------+-------------+
1 row in set (0.002 sec)

mysql> SELECT officeCode, COUNT(*) AS total_employees
    -> FROM employees
    -> GROUP BY officeCode;
+------------+-----------------+
| officeCode | total_employees |
+------------+-----------------+
| 1          |               6 |
| 2          |               2 |
| 3          |               2 |
| 4          |               5 |
| 5          |               2 |
| 6          |               4 |
| 7          |               2 |
+------------+-----------------+
7 rows in set (0.001 sec)

mysql> SELECT o.officeCode, COUNT(c.customerNumber) AS total_customers
    -> FROM offices o
    -> JOIN employees e ON o.officeCode = e.officeCode
    -> JOIN customers c ON e.employeeNumber = c.salesRepEmployeeNumber
    -> GROUP BY o.officeCode;
+------------+-----------------+
| officeCode | total_customers |
+------------+-----------------+
| 1          |              12 |
| 2          |              12 |
| 3          |              15 |
| 4          |              29 |
| 5          |               5 |
| 6          |              10 |
| 7          |              17 |
+------------+-----------------+
7 rows in set (0.001 sec)

mysql> SELECT o.city, o.state, o.country,
    -> SUM(p.amount) AS total_payment
    -> FROM offices o
    -> JOIN employees e ON o.officeCode = e.officeCode
    -> JOIN customers c ON e.employeeNumber = c.salesRepEmployeeNumber
    -> JOIN payments p ON c.customerNumber = p.customerNumber
    -> GROUP BY o.officeCode;
+---------------+------------+-----------+---------------+
| city          | state      | country   | total_payment |
+---------------+------------+-----------+---------------+
| San Francisco | CA         | USA       |    1337439.58 |
| Boston        | MA         | USA       |     835882.33 |
| NYC           | NY         | USA       |    1072619.47 |
| Paris         | NULL       | France    |    2819168.90 |
| London        | NULL       | UK        |    1324325.90 |
| Sydney        | NULL       | Australia |    1007292.98 |
| Tokyo         | Chiyoda-Ku | Japan     |     457110.07 |
+---------------+------------+-----------+---------------+
7 rows in set (0.001 sec)

mysql> SELECT o.city,
    -> SUM(od.quantityOrdered * od.priceEach) AS total_sales
    -> FROM offices o
    -> JOIN employees e ON o.officeCode = e.officeCode
    -> JOIN customers c ON e.employeeNumber = c.salesRepEmployeeNumber
    -> JOIN orders o2 ON c.customerNumber = o2.customerNumber
    -> JOIN orderdetails od ON o2.orderNumber = od.orderNumber
    -> GROUP BY o.officeCode;
+---------------+-------------+
| city          | total_sales |
+---------------+-------------+
| Paris         |  3083761.58 |
| San Francisco |  1429063.57 |
| Sydney        |  1147176.35 |
| London        |  1436950.70 |
| NYC           |  1157589.72 |
| Tokyo         |   457110.07 |
| Boston        |   892538.62 |
+---------------+-------------+
7 rows in set (0.009 sec)

mysql> SELECT o.city,
    -> SUM(c.creditLimit) - IFNULL(SUM(p.amount),0) AS pending_payment
    -> FROM offices o
    -> JOIN employees e ON o.officeCode = e.officeCode
    -> JOIN customers c ON e.employeeNumber = c.salesRepEmployeeNumber
    -> LEFT JOIN payments p ON c.customerNumber = p.customerNumber
    -> GROUP BY o.officeCode;
+---------------+-----------------+
| city          | pending_payment |
+---------------+-----------------+
| Paris         |      5961931.10 |
| San Francisco |      2338160.42 |
| Sydney        |      1753107.02 |
| London        |      2379274.10 |
| NYC           |      1945280.53 |
| Tokyo         |       801189.93 |
| Boston        |      1417717.67 |
+---------------+-----------------+
7 rows in set (0.002 sec)

mysql> SELECT 
    ->     customerName,
    ->     country,
    ->     creditLimit,
    ->     creditLimit / SUM(creditLimit) OVER (PARTITION BY country) AS proportion
    -> FROM customers;
+------------------------------------+--------------+-------------+------------+
| customerName                       | country      | creditLimit | proportion |
+------------------------------------+--------------+-------------+------------+
| Australian Gift Network, Co        | Australia    |    51600.00 |   0.119916 |
| Australian Collectors, Co.         | Australia    |   117300.00 |   0.272601 |
| Australian Collectables, Ltd       | Australia    |    60300.00 |   0.140135 |
| Anna's Decorations, Ltd            | Australia    |   107800.00 |   0.250523 |
| Souveniers And Things Co.          | Australia    |    93300.00 |   0.216825 |
| Salzburg Collectables              | Austria      |    71700.00 |   0.612821 |
| Mini Auto Werke                    | Austria      |    45300.00 |   0.387179 |
| Petit Auto                         | Belgium      |    79900.00 |   0.772727 |
| Royale Belge                       | Belgium      |    23500.00 |   0.227273 |
| Royal Canadian Collectables, Ltd.  | Canada       |    89600.00 |   0.391951 |
| Canadian Gift Exchange Network     | Canada       |    90300.00 |   0.395013 |
| Québec Home Shopping Network       | Canada       |    48700.00 |   0.213036 |
| Heintze Collectables               | Denmark      |   120800.00 |   0.591577 |
| Danish Wholesale Imports           | Denmark      |    83400.00 |   0.408423 |
| Toys of Finland, Co.               | Finland      |    96500.00 |   0.337649 |
| Oulu Toy Supplies, Inc.            | Finland      |    90500.00 |   0.316655 |
| Suominen Souveniers                | Finland      |    98800.00 |   0.345696 |
| Auto Canal+ Petit                  | France       |    95000.00 |   0.101899 |
| Mini Caravy                        | France       |    53800.00 |   0.057707 |
| Saveley & Henriot, Co.             | France       |   123900.00 |   0.132897 |
| Alpha Cognac                       | France       |    61100.00 |   0.065537 |
| Reims Collectables                 | France       |    81100.00 |   0.086989 |
| Daedalus Designs Imports           | France       |    82900.00 |   0.088920 |
| La Corne D'abondance, Co.          | France       |    84300.00 |   0.090422 |
| Marseille Mini Autos               | France       |    65000.00 |   0.069720 |
| Lyon Souveniers                    | France       |    68100.00 |   0.073045 |
| La Rochelle Gifts                  | France       |   118200.00 |   0.126783 |
| Auto Associés & Cie.               | France       |    77900.00 |   0.083557 |
| Atelier graphique                  | France       |    21000.00 |   0.022525 |
| Toms Spezialitäten, Ltd            | Germany      |   120400.00 |   0.468300 |
| Cramer Spezialitäten, Ltd          | Germany      |        0.00 |   0.000000 |
| Kommission Auto                    | Germany      |        0.00 |   0.000000 |
| Der Hund Imports                   | Germany      |        0.00 |   0.000000 |
| Stuttgart Collectable Exchange     | Germany      |        0.00 |   0.000000 |
| Bavarian Collectables Imports, Co. | Germany      |    77000.00 |   0.299494 |
| Natürlich Autos                    | Germany      |        0.00 |   0.000000 |
| Feuer Online Stores, Inc           | Germany      |        0.00 |   0.000000 |
| Warburg Exchange                   | Germany      |        0.00 |   0.000000 |
| Blauer See Auto, Co.               | Germany      |    59700.00 |   0.232205 |
| Franken Gifts, Co                  | Germany      |        0.00 |   0.000000 |
| Messner Shopping Network           | Germany      |        0.00 |   0.000000 |
| Mit Vergnügen & Co.                | Germany      |        0.00 |   0.000000 |
| King Kong Collectables, Co.        | Hong Kong    |    58600.00 |   1.000000 |
| Clover Collections, Co.            | Ireland      |    69400.00 |   1.000000 |
| Asian Treasures, Inc.              | Ireland      |        0.00 |   0.000000 |
| Raanan Stores, Inc                 | Israel       |        0.00 |       NULL |
| L'ordine Souveniers                | Italy        |   121400.00 |   0.312243 |
| Rovelli Gifts                      | Italy        |   119600.00 |   0.307613 |
| Frau da Collezione                 | Italy        |    34800.00 |   0.089506 |
| Amica Models & Co.                 | Italy        |   113000.00 |   0.290638 |
| Tokyo Collectables, Ltd            | Japan        |    94400.00 |   0.537585 |
| Osaka Souveniers Co.               | Japan        |    81200.00 |   0.462415 |
| Schuyler Imports                   | Netherlands  |        0.00 |       NULL |
| Kelly's Gift Shop                  | New Zealand  |   110000.00 |   0.303448 |
| Down Under Souveniers, Inc         | New Zealand  |    88000.00 |   0.242759 |
| GiftsForHim.com                    | New Zealand  |    77700.00 |   0.214345 |
| Extreme Desk Decorations, Ltd      | New Zealand  |    86800.00 |   0.239448 |
| Baane Mini Imports                 | Norway       |    81700.00 |   1.000000 |
| Norway Gifts By Mail, Co.          | Norway       |    95100.00 |   0.495571 |
| Herkku Gifts                       | Norway       |    96800.00 |   0.504429 |
| Cruz & Sons Co.                    | Philippines  |    81500.00 |   1.000000 |
| Havel & Zbyszek Co                 | Poland       |        0.00 |       NULL |
| Lisboa Souveniers, Inc             | Portugal     |        0.00 |       NULL |
| Porto Imports Co.                  | Portugal     |        0.00 |       NULL |
| Kremlin Collectables, Co.          | Russia       |        0.00 |       NULL |
| Handji Gifts& Co                   | Singapore    |    97900.00 |   0.485374 |
| Asian Shopping Network, Co         | Singapore    |        0.00 |   0.000000 |
| Dragon Souveniers, Ltd.            | Singapore    |   103800.00 |   0.514626 |
| SAR Distributors, Co               | South Africa |        0.00 |       NULL |
| Corrida Auto Replicas, Ltd         | Spain        |   104600.00 |   0.202008 |
| Anton Designs, Ltd.                | Spain        |        0.00 |   0.000000 |
| Enaco Distributors                 | Spain        |    60300.00 |   0.116454 |
| CAF Imports                        | Spain        |    59600.00 |   0.115102 |
| ANG Resellers                      | Spain        |        0.00 |   0.000000 |
| Iberia Gift Imports, Corp.         | Spain        |    65700.00 |   0.126883 |
| Euro+ Shopping Channel             | Spain        |   227600.00 |   0.439552 |
| Volvo Model Replicas, Co           | Sweden       |    53100.00 |   0.313274 |
| Scandinavian Gift Ideas            | Sweden       |   116400.00 |   0.686726 |
| Vida Sport, Ltd                    | Switzerland  |   141300.00 |   1.000000 |
| BG&E Collectables                  | Switzerland  |        0.00 |   0.000000 |
| Precious Collectables              | Switzerland  |        0.00 |   0.000000 |
| giftsbymail.co.uk                  | UK           |    93900.00 |   0.211629 |
| AV Stores, Co.                     | UK           |   136800.00 |   0.308316 |
| Double Decker Gift Stores, Ltd     | UK           |    43300.00 |   0.097588 |
| UK Collectables, Ltd.              | UK           |    92700.00 |   0.208925 |
| Stylish Desk Decors, Co.           | UK           |    77000.00 |   0.173541 |
| Cambridge Collectables Co.         | USA          |    43400.00 |   0.015436 |
| Collectables For Less Inc.         | USA          |    70700.00 |   0.025145 |
| Classic Gift Ideas, Inc            | USA          |    81100.00 |   0.028844 |
| Vitachrome Inc.                    | USA          |    76400.00 |   0.027172 |
| Gift Depot Inc.                    | USA          |    84300.00 |   0.029982 |
| Auto-Moto Classics Inc.            | USA          |    23000.00 |   0.008180 |
| Technics Stores Inc.               | USA          |    84600.00 |   0.030089 |
| Diecast Classics Inc.              | USA          |   100600.00 |   0.035779 |
| Muscle Machine Inc                 | USA          |   138500.00 |   0.049258 |
| Tekni Collectables Inc.            | USA          |    43000.00 |   0.015293 |
| Online Diecast Creations Co.       | USA          |   114200.00 |   0.040616 |
| Corporate Gift Ideas Co.           | USA          |   105000.00 |   0.037344 |
| Classic Legends Inc.               | USA          |    67500.00 |   0.024007 |
| Mini Creations Ltd.                | USA          |    94500.00 |   0.033610 |
| Gift Ideas Corp.                   | USA          |    49700.00 |   0.017676 |
| Mini Classics                      | USA          |   102700.00 |   0.036526 |
| The Sharp Gifts Warehouse          | USA          |    77600.00 |   0.027599 |
| Land of Toys Inc.                  | USA          |   114900.00 |   0.040865 |
| Super Scale Inc.                   | USA          |    95400.00 |   0.033930 |
| Microscale Inc.                    | USA          |    39800.00 |   0.014155 |
| Gifts4AllAges.com                  | USA          |    41900.00 |   0.014902 |
| Mini Wheels Co.                    | USA          |    64600.00 |   0.022975 |
| FunGiftIdeas.com                   | USA          |    85800.00 |   0.030515 |
| Online Mini Collectables           | USA          |    68700.00 |   0.024434 |
| Toys4GrownUps.com                  | USA          |    90700.00 |   0.032258 |
| Mini Gifts Distributors Ltd.       | USA          |   210500.00 |   0.074866 |
| West Coast Collectables Co.        | USA          |    55400.00 |   0.019703 |
| Marta's Replicas Co.               | USA          |   123700.00 |   0.043995 |
| Boards & Toys Co.                  | USA          |    11000.00 |   0.003912 |
| Signal Gift Stores                 | USA          |    71800.00 |   0.025536 |
| Collectable Mini Designs Co.       | USA          |   105000.00 |   0.037344 |
| Motor Mint Distributors Inc.       | USA          |    72600.00 |   0.025821 |
| Signal Collectibles Ltd.           | USA          |    60300.00 |   0.021446 |
| American Souvenirs Inc             | USA          |        0.00 |   0.000000 |
| Diecast Collectables               | USA          |    85100.00 |   0.030266 |
| Men 'R' US Retailers, Ltd.         | USA          |    57700.00 |   0.020521 |
+------------------------------------+--------------+-------------+------------+
122 rows in set, 7 warnings (0.002 sec)

mysql> CREATE VIEW customer_order_summary AS
    -> SELECT 
    ->     c.customerName,
    ->     CONCAT(c.addressLine1, ', ', c.city, ', ', c.country) AS address,
    ->     COUNT(o.orderNumber) AS total_orders
    -> FROM customers c
    -> LEFT JOIN orders o ON c.customerNumber = o.customerNumber
    -> GROUP BY c.customerNumber;
Query OK, 0 rows affected (0.005 sec)

mysql> UPDATE customers
    -> SET country = 'Nepal'
    -> WHERE customerNumber = 103;
Query OK, 1 row affected (0.002 sec)
Rows matched: 1  Changed: 1  Warnings: 0

mysql> DELETE FROM payments
    -> WHERE amount < 20000;
Query OK, 78 rows affected (0.002 sec)

mysql> INSERT INTO payments (customerNumber, checkNumber, paymentDate, amount)
    -> VALUES (103, 'CHK99999', CURDATE(), 50000);
Query OK, 1 row affected (0.002 sec)

mysql> 
