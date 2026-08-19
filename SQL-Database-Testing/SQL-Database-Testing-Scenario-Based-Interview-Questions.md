# SQL & Database Testing – Scenario-Based Interview Questions

## 1. What is Database Testing?

Database testing is the process of validating data stored in a database for:

* Accuracy
* Completeness
* Consistency
* Integrity
* Uniqueness
* Reliability
* Security
* Correct business rules
* Correct relationships between tables

### Real-Time Scenario

A user creates a new vehicle through a mobile application.

You need to verify:

1. Vehicle is displayed in the application.
2. Vehicle record is created in the database.
3. Correct VIN is stored.
4. Correct customer ID is associated.
5. Region is correct.
6. Vehicle status is correct.
7. No duplicate vehicle record is created.

Example:

```sql
SELECT *
FROM vehicles
WHERE vin = 'JT123456789';
```

---

# 2. What do you validate during Database Testing?

Common validations include:

* Table structure
* Column names
* Data types
* Primary keys
* Foreign keys
* Unique constraints
* NOT NULL constraints
* Default values
* Data accuracy
* Data completeness
* Data relationships
* Duplicate records
* Referential integrity
* Stored procedures
* Views
* Triggers
* Transactions
* Indexes
* Data migration
* Data transformation

---

# 3. How do you verify that a UI record was successfully inserted into the database?

### Scenario

A customer registers a vehicle from the UI.

After successful registration, verify the database.

```sql
SELECT *
FROM vehicles
WHERE vin = 'JT123456789';
```

Validate:

```text
VIN
Customer ID
Vehicle Model
Model Year
Region
Status
Created Date
```

### Interview Answer

I capture a unique business identifier such as VIN, customer ID, order ID, or transaction ID from the UI and use it to query the database. Then I validate that the stored values match the data submitted through the UI.

---

# 4. How do you validate UI data against database data?

### Scenario

UI displays:

```text
VIN: JT123456789
Model: RAV4
Region: US
Status: ACTIVE
```

Query:

```sql
SELECT vin,
       model,
       region,
       status
FROM vehicles
WHERE vin = 'JT123456789';
```

Expected:

```text
UI Value = Database Value
```

### Key Point

Do not validate only whether the record exists. Validate the important business fields as well.

---

# 5. How do you find duplicate records?

Use `GROUP BY` with `HAVING`.

```sql
SELECT vin, COUNT(*) AS record_count
FROM vehicles
GROUP BY vin
HAVING COUNT(*) > 1;
```

If this query returns records, duplicate VINs exist.

### Scenario

A vehicle should have only one active record.

```sql
SELECT vin, COUNT(*)
FROM vehicles
WHERE status = 'ACTIVE'
GROUP BY vin
HAVING COUNT(*) > 1;
```

---

# 6. How do you find duplicate customer records?

```sql
SELECT email, COUNT(*) AS record_count
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;
```

If email must be unique, this indicates a data integrity issue.

---

# 7. How do you find NULL values?

```sql
SELECT *
FROM customers
WHERE email IS NULL;
```

For multiple columns:

```sql
SELECT *
FROM customers
WHERE first_name IS NULL
   OR last_name IS NULL
   OR email IS NULL;
```

### Important

Do not use:

```sql
WHERE email = NULL
```

Use:

```sql
WHERE email IS NULL
```

---

# 8. How do you find records that are NOT NULL?

```sql
SELECT *
FROM customers
WHERE email IS NOT NULL;
```

---

# 9. What is a Primary Key?

A primary key uniquely identifies each record in a table.

Example:

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(200)
);
```

A primary key:

* Must be unique.
* Cannot contain NULL.
* Identifies a row uniquely.

---

# 10. What is a Foreign Key?

A foreign key establishes a relationship between two tables.

Example:

```sql
CREATE TABLE vehicles (
    vehicle_id INT PRIMARY KEY,
    customer_id INT,
    vin VARCHAR(50),
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);
```

Here:

```text
customers.customer_id
        ↓
vehicles.customer_id
```

---

# 11. How do you test Referential Integrity?

### Scenario

Every vehicle must belong to an existing customer.

Find orphan vehicle records:

```sql
SELECT v.*
FROM vehicles v
LEFT JOIN customers c
    ON v.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

If records are returned, vehicles exist without valid customers.

---

# 12. Explain INNER JOIN with a real-time example.

Suppose:

### customers

```text
customer_id | name
------------|------
101         | John
102         | David
```

### vehicles

```text
vehicle_id | customer_id | vin
-----------|-------------|------
1          | 101         | VIN001
2          | 102         | VIN002
```

Query:

```sql
SELECT c.name,
       v.vin
FROM customers c
INNER JOIN vehicles v
    ON c.customer_id = v.customer_id;
```

Only matching records are returned.

---

# 13. Explain LEFT JOIN with a testing scenario.

```sql
SELECT c.customer_id,
       c.name,
       v.vin
FROM customers c
LEFT JOIN vehicles v
    ON c.customer_id = v.customer_id;
```

This returns all customers, including customers who do not have vehicles.

### Testing Use Case

Find customers without vehicles:

```sql
SELECT c.*
FROM customers c
LEFT JOIN vehicles v
    ON c.customer_id = v.customer_id
WHERE v.vehicle_id IS NULL;
```

---

# 14. How do you find records existing in Table A but not Table B?

Using `LEFT JOIN`:

```sql
SELECT a.*
FROM table_a a
LEFT JOIN table_b b
    ON a.id = b.id
WHERE b.id IS NULL;
```

Another approach:

```sql
SELECT id
FROM table_a

EXCEPT

SELECT id
FROM table_b;
```

Availability of `EXCEPT` depends on the database.

---

# 15. What is the difference between WHERE and HAVING?

`WHERE` filters rows before grouping.

`HAVING` filters grouped results.

Example:

```sql
SELECT customer_id,
       COUNT(*) AS vehicle_count
FROM vehicles
WHERE status = 'ACTIVE'
GROUP BY customer_id
HAVING COUNT(*) > 2;
```

Meaning:

1. Select active vehicles.
2. Group by customer.
3. Return customers having more than two active vehicles.

---

# 16. How do you find customers having more than one vehicle?

```sql
SELECT customer_id,
       COUNT(*) AS vehicle_count
FROM vehicles
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

---

# 17. How do you get the second-highest salary?

One approach:

```sql
SELECT MAX(salary)
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

Another approach:

```sql
SELECT salary
FROM employees
ORDER BY salary DESC
OFFSET 1 ROW
FETCH NEXT 1 ROW ONLY;
```

Syntax varies by database.

---

# 18. How do you find the highest salary for each department?

```sql
SELECT department_id,
       MAX(salary) AS highest_salary
FROM employees
GROUP BY department_id;
```

---

# 19. How do you find employees earning more than the department average?

```sql
SELECT e.*
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department_id = e.department_id
);
```

---

# 20. How do you count records in a table?

```sql
SELECT COUNT(*)
FROM vehicles;
```

For active vehicles:

```sql
SELECT COUNT(*)
FROM vehicles
WHERE status = 'ACTIVE';
```

---

# 21. What is the difference between COUNT(*) and COUNT(column)?

```sql
COUNT(*)
```

counts rows.

```sql
COUNT(email)
```

counts non-NULL values in the email column.

Example:

```text
email
-----
a@test.com
NULL
b@test.com
```

```sql
COUNT(*)      = 3
COUNT(email) = 2
```

---

# 22. How do you find records created today?

The exact syntax depends on the database.

For SQL Server:

```sql
SELECT *
FROM vehicles
WHERE CAST(created_date AS DATE) = CAST(GETDATE() AS DATE);
```

For PostgreSQL:

```sql
SELECT *
FROM vehicles
WHERE created_date::date = CURRENT_DATE;
```

---

# 23. How do you validate records created in the last 24 hours?

SQL Server:

```sql
SELECT *
FROM vehicles
WHERE created_date >= DATEADD(HOUR, -24, GETDATE());
```

---

# 24. How do you find records created within a date range?

```sql
SELECT *
FROM vehicles
WHERE created_date >= '2026-08-01'
  AND created_date < '2026-09-01';
```

Using a half-open range avoids common timestamp boundary problems.

---

# 25. How do you find records with invalid status values?

Suppose valid statuses are:

```text
ACTIVE
INACTIVE
PENDING
```

Query:

```sql
SELECT *
FROM vehicles
WHERE status NOT IN (
    'ACTIVE',
    'INACTIVE',
    'PENDING'
);
```

---

# 26. How do you validate a column containing only allowed values?

```sql
SELECT DISTINCT status
FROM vehicles;
```

Then compare the returned values against the business requirement.

---

# 27. How do you test a NOT NULL constraint?

Attempt to insert NULL:

```sql
INSERT INTO customers (
    customer_id,
    name,
    email
)
VALUES (
    1001,
    'John',
    NULL
);
```

If email is defined as `NOT NULL`, the database should reject the insert.

---

# 28. How do you test a UNIQUE constraint?

Attempt to insert a duplicate value:

```sql
INSERT INTO customers (
    customer_id,
    email
)
VALUES (
    1002,
    'john@test.com'
);
```

If the email must be unique and already exists, the database should reject the insert.

---

# 29. What is CRUD testing?

CRUD means:

```text
C - Create
R - Read
U - Update
D - Delete
```

### Example

Create:

```sql
INSERT INTO customers (
    customer_id,
    name,
    email
)
VALUES (
    101,
    'John',
    'john@test.com'
);
```

Read:

```sql
SELECT *
FROM customers
WHERE customer_id = 101;
```

Update:

```sql
UPDATE customers
SET name = 'John Smith'
WHERE customer_id = 101;
```

Delete:

```sql
DELETE FROM customers
WHERE customer_id = 101;
```

---

# 30. How do you test UPDATE functionality?

### Scenario

User changes their email address.

Execute:

```sql
UPDATE customers
SET email = 'newemail@test.com'
WHERE customer_id = 101;
```

Validate:

```sql
SELECT email
FROM customers
WHERE customer_id = 101;
```

Also verify:

* Only intended record changed.
* No other records changed.
* Audit information is correct.
* Updated timestamp changed if applicable.

---

# 31. How do you verify that DELETE removed the correct record?

```sql
DELETE FROM vehicles
WHERE vehicle_id = 1001;
```

Then:

```sql
SELECT *
FROM vehicles
WHERE vehicle_id = 1001;
```

Expected:

```text
0 records
```

For soft delete systems, verify the status instead:

```sql
SELECT *
FROM vehicles
WHERE vehicle_id = 1001;
```

Expected:

```text
is_deleted = TRUE
```

---

# 32. What is Soft Delete?

Instead of physically deleting a record, the system marks it as deleted.

Example:

```text
vehicle_id | vin       | is_deleted
-----------|-----------|-----------
1001       | VIN001    | TRUE
```

Query active records:

```sql
SELECT *
FROM vehicles
WHERE is_deleted = FALSE;
```

---

# 33. How do you test transaction handling?

### Scenario

Creating an order involves:

1. Insert order.
2. Insert order items.
3. Update inventory.

All operations should succeed together.

Example:

```sql
BEGIN TRANSACTION;

INSERT INTO orders (...);

INSERT INTO order_items (...);

UPDATE inventory
SET quantity = quantity - 1
WHERE product_id = 100;

COMMIT;
```

If something fails:

```sql
ROLLBACK;
```

### Interview Answer

I verify atomicity. If one critical operation fails, related database changes should not remain partially committed.

---

# 34. What is COMMIT?

`COMMIT` permanently saves the transaction changes.

```sql
COMMIT;
```

---

# 35. What is ROLLBACK?

`ROLLBACK` reverses uncommitted transaction changes.

```sql
ROLLBACK;
```

---

# 36. What is a database transaction?

A transaction is a logical unit of work consisting of one or more database operations.

Example:

```text
Create Order
   ↓
Create Order Items
   ↓
Update Inventory
   ↓
Commit
```

If any critical step fails:

```text
Rollback
```

---

# 37. Explain ACID properties.

### Atomicity

All operations succeed or all fail.

### Consistency

Database moves from one valid state to another.

### Isolation

Concurrent transactions should not improperly interfere with each other.

### Durability

Committed data remains persisted even after failures.

---

# 38. What is a Stored Procedure?

A stored procedure is a precompiled database program containing SQL statements and business logic.

Example:

```sql
CREATE PROCEDURE GetVehicle
    @VIN VARCHAR(50)
AS
BEGIN
    SELECT *
    FROM vehicles
    WHERE vin = @VIN;
END;
```

Execute:

```sql
EXEC GetVehicle 'VIN001';
```

### QA Validation

Validate:

* Input parameters
* Output data
* Business logic
* Error handling
* Boundary conditions
* Performance
* Data modifications

---

# 39. How do you test a Stored Procedure?

Test:

### Positive input

```text
Valid VIN
```

### Invalid input

```text
Invalid VIN
```

### NULL input

```text
NULL
```

### Boundary input

```text
Maximum allowed length
```

Also validate:

* Result set
* Database changes
* Error messages
* Transaction behavior
* Execution time

---

# 40. What is a View?

A view is a virtual table based on a query.

Example:

```sql
CREATE VIEW active_vehicles AS
SELECT vehicle_id,
       vin,
       customer_id
FROM vehicles
WHERE status = 'ACTIVE';
```

Query:

```sql
SELECT *
FROM active_vehicles;
```

---

# 41. How do you test a View?

Validate:

* Correct columns
* Correct joins
* Correct filters
* Duplicate handling
* NULL handling
* Business rules
* Data consistency with source tables

Example:

```sql
SELECT *
FROM active_vehicles;
```

Compare against:

```sql
SELECT *
FROM vehicles
WHERE status = 'ACTIVE';
```

---

# 42. What is an Index?

An index helps the database find records faster.

Example:

```sql
CREATE INDEX idx_vehicle_vin
ON vehicles(vin);
```

### QA Perspective

Indexes can improve query performance but may add overhead to:

* INSERT
* UPDATE
* DELETE

---

# 43. How do you test database performance?

Measure:

* Query execution time
* CPU usage
* Memory
* Disk I/O
* Locking
* Blocking
* Number of rows scanned
* Execution plan

Example:

```sql
SELECT *
FROM vehicles
WHERE vin = 'VIN001';
```

Compare execution performance before and after indexing.

---

# 44. What is an Execution Plan?

An execution plan shows how the database intends to execute a query.

It can help identify:

* Table scans
* Index scans
* Index seeks
* Expensive joins
* Sorting
* Missing indexes
* High-cost operations

### Interview Scenario

A query takes 20 seconds in production.

I would inspect the execution plan to determine whether the problem is caused by full table scans, inefficient joins, missing indexes, stale statistics, or another database bottleneck.

---

# 45. What is a Table Scan?

A table scan reads many or all rows in a table to find matching records.

Example:

```sql
SELECT *
FROM vehicles
WHERE vin = 'VIN001';
```

If `vin` is not indexed and the table is very large, the database may scan the table.

---

# 46. What is Data Integrity?

Data integrity means data remains accurate, consistent, valid, and reliable.

Types include:

* Entity integrity
* Referential integrity
* Domain integrity
* User-defined/business integrity

---

# 47. How do you test Referential Integrity?

Suppose:

```text
Customer
   ↓
Vehicle
```

Every vehicle must reference a valid customer.

Query:

```sql
SELECT v.*
FROM vehicles v
LEFT JOIN customers c
    ON v.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

Expected:

```text
No records
```

---

# 48. How do you find orphan records?

```sql
SELECT child.*
FROM child_table child
LEFT JOIN parent_table parent
    ON child.parent_id = parent.id
WHERE parent.id IS NULL;
```

If results exist, they are potential orphan records.

---

# 49. How do you validate data migration?

### Scenario

Data is migrated from:

```text
Legacy Database
        ↓
New Database
```

Validate:

1. Record count.
2. Primary keys.
3. Mandatory fields.
4. Data types.
5. Data transformation.
6. NULL values.
7. Duplicate records.
8. Relationships.
9. Business rules.
10. Random sample records.

Example:

```sql
SELECT COUNT(*)
FROM source_customers;
```

Compare with:

```sql
SELECT COUNT(*)
FROM target_customers;
```

---

# 50. How do you compare source and target databases?

Basic count validation:

```sql
SELECT COUNT(*)
FROM source_table;
```

```sql
SELECT COUNT(*)
FROM target_table;
```

Then compare important fields using joins.

```sql
SELECT s.customer_id,
       s.name AS source_name,
       t.name AS target_name
FROM source_customers s
JOIN target_customers t
    ON s.customer_id = t.customer_id
WHERE s.name <> t.name;
```

---

# 51. How do you identify missing migrated records?

```sql
SELECT s.customer_id
FROM source_customers s
LEFT JOIN target_customers t
    ON s.customer_id = t.customer_id
WHERE t.customer_id IS NULL;
```

Returned records exist in the source but not in the target.

---

# 52. How do you validate API response against the database?

### Scenario

API:

```text
GET /vehicles/VIN001
```

Response:

```json
{
  "vin": "VIN001",
  "status": "ACTIVE",
  "region": "US"
}
```

Database:

```sql
SELECT vin,
       status,
       region
FROM vehicles
WHERE vin = 'VIN001';
```

Compare:

```text
API VIN     = DB VIN
API status  = DB status
API region  = DB region
```

### Senior QA Approach

I validate both directions when applicable:

```text
UI → API → Database
Database → API → UI
```

---

# 53. How do you validate database changes after an API POST?

### Scenario

POST request creates a customer.

After receiving HTTP 201:

```sql
SELECT *
FROM customers
WHERE customer_id = 1001;
```

Validate:

* Record exists.
* Correct values are stored.
* Generated ID is correct.
* Timestamp is correct.
* No duplicate record exists.
* Related records are created if required.

---

# 54. What if the API returns success but the database record is missing?

I would investigate:

1. API response status.
2. Application logs.
3. Transaction behavior.
4. Database connection.
5. Async processing.
6. Queue/event processing.
7. Replication delay.
8. Wrong database/environment.
9. Incorrect query/filter.
10. Failed downstream operation.

I would not immediately classify it as a database defect without checking whether the system uses asynchronous processing or eventual consistency.

---

# 55. What is Eventual Consistency?

In distributed systems, a database or replica may not immediately reflect a change made elsewhere.

Example:

```text
API
 ↓
Primary DB
 ↓
Replication
 ↓
Read Replica
```

The API may return success before the read replica receives the change.

### QA Approach

Use an appropriate polling/wait strategy instead of assuming the record must appear instantly.

---

# 56. How do you test NULL vs empty string?

These are different in many database systems.

NULL:

```sql
SELECT *
FROM customers
WHERE email IS NULL;
```

Empty string:

```sql
SELECT *
FROM customers
WHERE email = '';
```

Test both if the application requirement distinguishes them.

---

# 57. How do you find whitespace problems?

Example:

```sql
SELECT *
FROM customers
WHERE email <> TRIM(email);
```

Depending on the database, use the appropriate trim function.

---

# 58. How do you find leading or trailing spaces?

```sql
SELECT *
FROM customers
WHERE email <> TRIM(email);
```

This is useful during data-quality testing.

---

# 59. How do you validate case sensitivity?

Example:

```sql
SELECT *
FROM customers
WHERE email = 'JOHN@TEST.COM';
```

Database behavior depends on collation/configuration.

QA should verify the actual business requirement rather than assuming that SQL comparisons are always case-sensitive or case-insensitive.

---

# 60. How do you test boundary values in database columns?

Suppose:

```text
VIN VARCHAR(17)
```

Test:

```text
0 characters
1 character
16 characters
17 characters
18 characters
NULL
Special characters
```

For numeric fields:

```text
Minimum
Minimum - 1
Maximum
Maximum + 1
NULL
Decimal values
Negative values
```

---

# 61. How do you validate numeric precision?

Suppose:

```sql
amount DECIMAL(10,2)
```

Test:

```text
100.00
100.01
99999999.99
999999999.99
```

Verify the application handles precision and rounding according to business requirements.

---

# 62. How do you validate date and timestamp fields?

Check:

* Correct timezone
* Correct date
* Correct timestamp
* Created timestamp
* Updated timestamp
* Daylight-saving behavior where applicable
* UTC/local conversion
* Null handling

Example:

```sql
SELECT created_date,
       updated_date
FROM vehicles
WHERE vin = 'VIN001';
```

---

# 63. How do you test timezone issues?

### Scenario

Application runs in multiple regions.

Verify:

```text
UI timezone
API timestamp
Database timestamp
Reporting timestamp
```

Example:

```text
UI: 10:00 AM CST
API: UTC timestamp
DB: UTC timestamp
```

Validate that conversion is correct.

---

# 64. How do you find records where updated_date is earlier than created_date?

```sql
SELECT *
FROM vehicles
WHERE updated_date < created_date;
```

Expected:

```text
No records
```

unless the business rule explicitly allows it.

---

# 65. How do you find invalid future dates?

```sql
SELECT *
FROM customers
WHERE date_of_birth > CURRENT_DATE;
```

Returned records are potential data-quality issues.

---

# 66. How do you validate data uniqueness?

Example:

```sql
SELECT vin,
       COUNT(*)
FROM vehicles
GROUP BY vin
HAVING COUNT(*) > 1;
```

For composite uniqueness:

```sql
SELECT customer_id,
       vehicle_id,
       COUNT(*)
FROM customer_vehicles
GROUP BY customer_id,
         vehicle_id
HAVING COUNT(*) > 1;
```

---

# 67. What is a Composite Key?

A composite key uses multiple columns to uniquely identify a record.

Example:

```text
customer_id + vehicle_id
```

Example:

```sql
PRIMARY KEY (
    customer_id,
    vehicle_id
)
```

---

# 68. How do you test composite-key uniqueness?

```sql
SELECT customer_id,
       vehicle_id,
       COUNT(*)
FROM customer_vehicles
GROUP BY customer_id,
         vehicle_id
HAVING COUNT(*) > 1;
```

Expected:

```text
No duplicate combinations
```

---

# 69. How do you find the latest record for each customer?

Using a window function:

```sql
SELECT *
FROM (
    SELECT c.*,
           ROW_NUMBER() OVER (
               PARTITION BY customer_id
               ORDER BY created_date DESC
           ) AS rn
    FROM customer_transactions c
) x
WHERE rn = 1;
```

This is a common senior-level SQL interview scenario.

---

# 70. How do you find duplicate records but keep the latest one?

```sql
SELECT *
FROM (
    SELECT v.*,
           ROW_NUMBER() OVER (
               PARTITION BY vin
               ORDER BY created_date DESC
           ) AS rn
    FROM vehicles v
) x
WHERE rn > 1;
```

These are duplicate records after keeping the newest record as the primary one.

---

# 71. What is ROW_NUMBER()?

`ROW_NUMBER()` assigns a sequential number to rows.

Example:

```sql
SELECT customer_id,
       transaction_id,
       ROW_NUMBER() OVER (
           PARTITION BY customer_id
           ORDER BY transaction_date DESC
       ) AS rn
FROM transactions;
```

For each customer:

```text
rn = 1 → latest transaction
rn = 2 → second latest
```

---

# 72. What is RANK()?

```sql
RANK() OVER (
    ORDER BY salary DESC
)
```

If two employees have the same salary, they receive the same rank and the next rank is skipped.

Example:

```text
Salary  Rank
100000   1
100000   1
90000    3
```

---

# 73. What is DENSE_RANK()?

```sql
DENSE_RANK() OVER (
    ORDER BY salary DESC
)
```

Example:

```text
Salary  Dense Rank
100000      1
100000      1
90000       2
```

Unlike `RANK()`, there is no skipped rank.

---

# 74. How do you find the third-highest salary?

```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (
               ORDER BY salary DESC
           ) AS rnk
    FROM employees
) x
WHERE rnk = 3;
```

---

# 75. How do you identify records changed today?

```sql
SELECT *
FROM vehicles
WHERE CAST(updated_date AS DATE) = CURRENT_DATE;
```

The exact syntax depends on the database.

---

# 76. How do you validate audit columns?

Typical audit fields:

```text
created_by
created_date
updated_by
updated_date
```

After an update:

```sql
SELECT created_by,
       created_date,
       updated_by,
       updated_date
FROM vehicles
WHERE vin = 'VIN001';
```

Validate:

* Created values remain unchanged.
* Updated values change appropriately.
* User information is correct.
* Timestamp is correct.

---

# 77. How do you test cascading updates/deletes?

Suppose:

```text
Customer
   ↓
Vehicles
```

If cascade delete is configured, deleting the customer may delete associated vehicles.

QA should verify the exact business requirement before testing destructive operations.

Example:

```sql
DELETE FROM customers
WHERE customer_id = 101;
```

Then validate related records according to the expected cascade behavior.

---

# 78. What is a Trigger?

A trigger automatically executes when certain database events occur.

Examples:

```text
INSERT
UPDATE
DELETE
```

### Testing Scenario

When an order is inserted, an audit table should automatically receive a record.

Validate:

```sql
SELECT *
FROM audit_log
WHERE transaction_id = 1001;
```

---

# 79. How do you test a Trigger?

Validate:

1. Trigger fires for expected operation.
2. Trigger does not fire for unrelated operations.
3. Correct data is inserted/updated.
4. Multiple-row operations work correctly.
5. Error handling works.
6. Transaction rollback works correctly.

---

# 80. How do you validate business rules in the database?

### Scenario

A vehicle cannot be marked `ACTIVE` if it has no valid customer.

Find violations:

```sql
SELECT v.*
FROM vehicles v
LEFT JOIN customers c
    ON v.customer_id = c.customer_id
WHERE v.status = 'ACTIVE'
  AND c.customer_id IS NULL;
```

Expected:

```text
No records
```

---

# 81. How do you test negative database scenarios?

Examples:

* Insert duplicate primary key.
* Insert duplicate unique value.
* Insert NULL into mandatory column.
* Insert invalid foreign key.
* Insert invalid enum/status.
* Update non-existing record.
* Delete referenced parent record.
* Exceed column length.
* Insert invalid data type.
* Commit partial transaction.

---

# 82. What happens if you insert a duplicate Primary Key?

Example:

```sql
INSERT INTO customers (
    customer_id,
    name
)
VALUES (
    101,
    'John'
);
```

If `101` already exists, the database should reject the operation.

QA validates:

* Correct error.
* Existing data remains unchanged.
* No partial transaction occurs.

---

# 83. What happens if a Foreign Key value does not exist?

Example:

```sql
INSERT INTO vehicles (
    vehicle_id,
    customer_id
)
VALUES (
    1001,
    999999
);
```

If customer `999999` does not exist and the foreign key is enforced, the insert should fail.

---

# 84. How do you test database security?

Validate:

* User permissions
* Role-based access
* Read/write privileges
* Sensitive data access
* Encryption where applicable
* SQL injection protections
* Audit logging
* Least-privilege access

Example:

A read-only application user should not be able to execute:

```sql
DELETE FROM customers;
```

---

# 85. What is SQL Injection?

SQL injection occurs when untrusted input is improperly incorporated into SQL commands.

Unsafe example:

```text
SELECT * FROM users
WHERE username = '<user_input>';
```

QA should verify that application input is safely parameterized and cannot alter the intended SQL behavior.

---

# 86. How do you test SQL Injection from a QA perspective?

Use authorized security test cases against non-production environments.

Test inputs such as:

```text
'
"
OR 1=1
```

Then verify:

* Application does not execute unintended SQL.
* No unauthorized records are returned.
* Appropriate validation occurs.
* Errors do not expose sensitive database details.

---

# 87. What is the difference between DELETE, TRUNCATE, and DROP?

### DELETE

```sql
DELETE FROM vehicles;
```

Removes rows and can usually be filtered with `WHERE`.

### TRUNCATE

```sql
TRUNCATE TABLE vehicles;
```

Removes all rows and is generally faster for clearing a table.

### DROP

```sql
DROP TABLE vehicles;
```

Removes the table structure itself.

---

# 88. How do you validate database cleanup after a test?

After test execution:

```sql
SELECT COUNT(*)
FROM test_transactions
WHERE test_run_id = 'RUN001';
```

Expected:

```text
0
```

if the test requires cleanup.

For automated tests, cleanup should be deterministic and should not delete unrelated data.

---

# 89. How do you validate a batch job?

### Scenario

A nightly batch updates vehicle statuses.

Before execution:

```sql
SELECT status,
       COUNT(*)
FROM vehicles
GROUP BY status;
```

After execution:

```sql
SELECT status,
       COUNT(*)
FROM vehicles
GROUP BY status;
```

Then validate:

* Expected records processed.
* Expected records skipped.
* Correct status changes.
* No duplicate processing.
* Error records handled.
* Audit timestamps updated.

---

# 90. How do you validate an ETL process?

Typical flow:

```text
Source
  ↓
Extract
  ↓
Transform
  ↓
Load
  ↓
Target
```

Validate:

* Record counts.
* Field mappings.
* Transformations.
* Data types.
* Null handling.
* Duplicate handling.
* Rejected records.
* Error handling.
* Referential integrity.

---

# 91. How do you validate data transformation?

Suppose source stores:

```text
first_name = John
last_name  = Smith
```

Target requires:

```text
full_name = John Smith
```

Validate:

```sql
SELECT first_name,
       last_name,
       CONCAT(first_name, ' ', last_name) AS expected_name
FROM source_customer;
```

Compare with target:

```sql
SELECT full_name
FROM target_customer;
```

---

# 92. How do you test pagination at the database level?

Suppose API returns 20 records per page.

Validate:

```text
Page 1 → records 1-20
Page 2 → records 21-40
```

Check:

* No duplicate records between pages.
* No missing records.
* Stable ordering.
* Correct total count.

A deterministic `ORDER BY` is important for reliable pagination.

---

# 93. How do you test sorting?

API requests:

```text
sortBy=createdDate
order=DESC
```

Database:

```sql
SELECT *
FROM vehicles
ORDER BY created_date DESC;
```

Compare API results with the expected database ordering.

---

# 94. How do you validate filtering?

API:

```text
status=ACTIVE
region=US
```

Database:

```sql
SELECT *
FROM vehicles
WHERE status = 'ACTIVE'
  AND region = 'US';
```

Validate:

* Correct records returned.
* No inactive records.
* No other regions.
* Correct total count.

---

# 95. What would you do if database count and UI count are different?

I would investigate systematically:

```text
UI Count
   ↓
API Count
   ↓
Database Count
```

Check:

1. UI filters.
2. API filters.
3. Pagination.
4. Soft-deleted records.
5. Database query.
6. Replication delay.
7. Timezone/date filters.
8. Caching.
9. Data synchronization.
10. Environment/database connection.

I would first reproduce the exact filtering conditions before raising a defect.

---

# 96. What would you do if a query returns duplicate data?

First determine whether duplicates are real or caused by a JOIN.

Example:

```sql
SELECT c.customer_id,
       c.name,
       v.vin
FROM customers c
JOIN vehicles v
    ON c.customer_id = v.customer_id;
```

One customer with multiple vehicles naturally produces multiple rows.

I would check the business expectation before calling it a defect.

---

# 97. How do you troubleshoot a slow SQL query?

My approach:

```text
1. Reproduce the query
2. Check execution time
3. Check execution plan
4. Check indexes
5. Check joins
6. Check filtering
7. Check row counts
8. Check blocking/locks
9. Check database resources
10. Compare production and lower environments
```

I would avoid blindly adding indexes without understanding the workload.

---

# 98. What is Database Locking?

A lock controls concurrent access to database resources.

Example:

```text
Transaction A
      ↓
Updates Record
      ↓
Lock

Transaction B
      ↓
Attempts Update
      ↓
Waits
```

QA may encounter:

* Blocking
* Deadlocks
* Long-running transactions
* Lock escalation

---

# 99. What is a Deadlock?

A deadlock occurs when two transactions wait for each other indefinitely.

Example:

```text
Transaction A locks Table/Row 1
Transaction B locks Table/Row 2

A waits for B
B waits for A
```

The database typically detects the deadlock and terminates one transaction.

### QA Validation

Verify:

* Application handles the error.
* Retry mechanism works if designed.
* No corrupted/partial data remains.

---

# 100. What is Database Regression Testing?

Database regression testing verifies that new application/database changes have not broken existing functionality.

After a schema change, validate:

* Existing queries.
* APIs.
* UI workflows.
* Stored procedures.
* Views.
* Reports.
* Data integrity.
* Existing relationships.
* Existing automation.

---

# 101. How would you test a database schema change?

### Scenario

A new column is added:

```sql
ALTER TABLE vehicles
ADD battery_capacity DECIMAL(10,2);
```

Validate:

1. Existing records.
2. New records.
3. NULL/default behavior.
4. API response.
5. UI display.
6. Insert.
7. Update.
8. Existing queries.
9. Reports.
10. Performance.

---

# 102. How do you validate backward compatibility after a DB change?

Check whether existing:

* APIs
* Stored procedures
* Queries
* Reports
* Applications
* Batch jobs
* ETL processes

continue to work.

A schema change should be evaluated for all consumers of that database object.

---

# 103. How do you identify unused or unexpected data?

Example:

```sql
SELECT status,
       COUNT(*)
FROM vehicles
GROUP BY status;
```

Unexpected values may reveal:

* Migration problems.
* Application bugs.
* Data corruption.
* Missing validation.

---

# 104. How do you validate record counts across related tables?

Example:

```sql
SELECT COUNT(*)
FROM customers;
```

Then:

```sql
SELECT COUNT(*)
FROM vehicles;
```

But raw counts alone are not sufficient.

For relationship validation:

```sql
SELECT COUNT(*)
FROM vehicles v
JOIN customers c
    ON v.customer_id = c.customer_id;
```

Compare against the expected relationship rules.

---

# 105. How do you validate one-to-one relationships?

Suppose each customer should have one profile.

Find customers with multiple profiles:

```sql
SELECT customer_id,
       COUNT(*)
FROM customer_profiles
GROUP BY customer_id
HAVING COUNT(*) > 1;
```

Expected:

```text
No records
```

---

# 106. How do you validate one-to-many relationships?

Example:

```text
Customer → Vehicles
```

A customer may have multiple vehicles.

Validate that every vehicle belongs to one valid customer:

```sql
SELECT v.vehicle_id
FROM vehicles v
LEFT JOIN customers c
    ON v.customer_id = c.customer_id
WHERE c.customer_id IS NULL;
```

---

# 107. How do you validate many-to-many relationships?

Usually a junction table is used.

Example:

```text
customers
vehicles
customer_vehicles
```

Validate:

```sql
SELECT cv.*
FROM customer_vehicles cv
LEFT JOIN customers c
    ON cv.customer_id = c.customer_id
LEFT JOIN vehicles v
    ON cv.vehicle_id = v.vehicle_id
WHERE c.customer_id IS NULL
   OR v.vehicle_id IS NULL;
```

Expected:

```text
No orphan relationships
```

---

# 108. What SQL queries should a QA engineer know?

At minimum:

```sql
SELECT
WHERE
ORDER BY
GROUP BY
HAVING
DISTINCT
COUNT
SUM
AVG
MIN
MAX
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL JOIN
UNION
EXISTS
IN
NOT IN
CASE
COALESCE
SUBQUERY
CTE
ROW_NUMBER
RANK
DENSE_RANK
INSERT
UPDATE
DELETE
```

---

# 109. What is the difference between UNION and UNION ALL?

`UNION` removes duplicate rows.

```sql
SELECT email FROM customers_us
UNION
SELECT email FROM customers_ca;
```

`UNION ALL` retains duplicates.

```sql
SELECT email FROM customers_us
UNION ALL
SELECT email FROM customers_ca;
```

`UNION ALL` is generally faster when duplicate removal is not required.

---

# 110. What is EXISTS?

`EXISTS` checks whether a subquery returns at least one row.

Example:

```sql
SELECT *
FROM customers c
WHERE EXISTS (
    SELECT 1
    FROM vehicles v
    WHERE v.customer_id = c.customer_id
);
```

This returns customers who have at least one vehicle.

---

# 111. How do you find customers who do not have vehicles?

Using `NOT EXISTS`:

```sql
SELECT *
FROM customers c
WHERE NOT EXISTS (
    SELECT 1
    FROM vehicles v
    WHERE v.customer_id = c.customer_id
);
```

---

# 112. What is COALESCE?

`COALESCE` returns the first non-NULL value.

```sql
SELECT COALESCE(phone, 'Not Available')
FROM customers;
```

If phone is NULL:

```text
Not Available
```

is returned.

---

# 113. What is CASE?

`CASE` implements conditional logic.

```sql
SELECT vin,
       CASE
           WHEN status = 'ACTIVE' THEN 'Valid'
           WHEN status = 'INACTIVE' THEN 'Not Active'
           ELSE 'Unknown'
       END AS status_description
FROM vehicles;
```

---

# 114. How do you find records with a specific pattern?

Using `LIKE`:

```sql
SELECT *
FROM customers
WHERE name LIKE 'John%';
```

Meaning:

```text
Starts with John
```

Another example:

```sql
SELECT *
FROM customers
WHERE email LIKE '%@gmail.com';
```

---

# 115. How do you validate string length?

```sql
SELECT *
FROM customers
WHERE LENGTH(name) > 100;
```

The function varies by database. For example, SQL Server commonly uses `LEN()`.

---

# 116. How do you find invalid VIN lengths?

```sql
SELECT vin
FROM vehicles
WHERE LENGTH(vin) <> 17;
```

Use the appropriate string-length function for your database.

---

# 117. How do you validate data after a production deployment?

I would perform controlled production validation:

```text
1. Verify schema version
2. Verify critical tables
3. Verify migration status
4. Verify record counts
5. Verify critical business records
6. Verify APIs
7. Verify application workflows
8. Verify logs/monitoring
9. Verify no unexpected errors
10. Confirm rollback readiness
```

I would use read-only queries wherever possible.

---

# 118. How do you validate a production database safely?

Important practices:

* Use read-only access.
* Avoid destructive SQL.
* Use highly targeted queries.
* Never run DELETE/UPDATE without authorization.
* Use transaction controls where appropriate.
* Validate the database/environment before querying.
* Follow production access procedures.

---

# 119. What SQL mistakes can cause production incidents?

Common examples:

```sql
UPDATE customers
SET status = 'INACTIVE';
```

without a `WHERE` clause.

Or:

```sql
DELETE FROM vehicles;
```

without filtering.

Other risks:

* Incorrect JOIN.
* Missing WHERE condition.
* Wrong environment.
* Wrong database.
* Incorrect transaction handling.
* Unexpected NULL behavior.
* Incorrect date range.
* Cartesian joins.

---

# 120. What is a Cartesian Join?

A Cartesian join returns every combination of rows from two tables.

Example:

```sql
SELECT *
FROM customers
CROSS JOIN vehicles;
```

If:

```text
100 customers
200 vehicles
```

the result can contain:

```text
20,000 rows
```

An accidental missing JOIN condition can cause a similar problem.

---

# 121. How do you identify an incorrect JOIN?

Check:

* Join keys.
* Cardinality.
* Expected record count.
* Duplicate results.
* Foreign-key relationships.
* Business relationship.

Example:

```sql
SELECT COUNT(*)
FROM customers c
JOIN vehicles v
    ON c.customer_id = v.customer_id;
```

Compare the result against the expected relationship.

---

# 122. How do you validate database data using automation?

A typical automation flow:

```text
Test Case
   ↓
Perform UI/API Action
   ↓
Capture Business ID
   ↓
Connect to Database
   ↓
Execute Parameterized Query
   ↓
Fetch Result
   ↓
Compare Expected vs Actual
   ↓
Report Result
```

For example:

```text
Selenium/Playwright
        ↓
Create Vehicle
        ↓
VIN
        ↓
Java + JDBC
        ↓
SQL Query
        ↓
Database Validation
```

---

# 123. How can Java connect to a database for QA automation?

Using JDBC.

Example:

```java
Connection connection =
    DriverManager.getConnection(
        dbUrl,
        username,
        password
    );

PreparedStatement statement =
    connection.prepareStatement(
        "SELECT status FROM vehicles WHERE vin = ?"
    );

statement.setString(1, vin);

ResultSet resultSet =
    statement.executeQuery();
```

Then validate the returned data.

---

# 124. Why should PreparedStatement be preferred?

Instead of dynamically concatenating SQL:

```java
"SELECT * FROM users WHERE id = " + id
```

use:

```java
PreparedStatement statement =
    connection.prepareStatement(
        "SELECT * FROM users WHERE id = ?"
    );

statement.setInt(1, id);
```

Benefits include:

* Parameterization.
* Better security.
* Reduced SQL injection risk.
* Cleaner test automation.
* Better handling of parameters.

---

# 125. How do you handle database credentials in automation?

Do not hard-code:

```java
String password = "MyPassword123";
```

Instead use:

* Environment variables.
* Secret managers.
* CI/CD secrets.
* Encrypted configuration.
* Secure credential stores.

---

# 126. How do you validate multiple database records in automation?

Do not always validate only one record.

Example:

```sql
SELECT vin,
       status,
       region
FROM vehicles
WHERE customer_id = ?;
```

Then iterate through the result set and validate:

```text
Record count
VIN
Status
Region
Relationships
```

---

# 127. What if the database contains millions of records?

Avoid:

```sql
SELECT *
FROM vehicles;
```

Instead use:

```sql
SELECT vin,
       status,
       region
FROM vehicles
WHERE customer_id = ?
LIMIT 100;
```

or the equivalent syntax for the target database.

Use:

* Targeted queries.
* Indexed columns.
* Pagination.
* Appropriate filters.
* Aggregations where possible.

---

# 128. How do you validate a large dataset efficiently?

Use:

### Count comparison

```sql
SELECT COUNT(*)
FROM source_table;
```

### Aggregates

```sql
SELECT SUM(amount),
       MIN(created_date),
       MAX(created_date)
FROM transactions;
```

### Group comparisons

```sql
SELECT status,
       COUNT(*)
FROM transactions
GROUP BY status;
```

### Hash/checksum comparison

Where supported and appropriate.

### Sampling

Validate representative records from different categories.

---

# 129. How do you validate database consistency after a failed transaction?

### Scenario

An order process fails after inserting the order but before inserting order items.

Check:

```sql
SELECT *
FROM orders
WHERE order_id = 1001;
```

And:

```sql
SELECT *
FROM order_items
WHERE order_id = 1001;
```

If the transaction is expected to be atomic, neither partial state nor inconsistent data should remain.

---

# 130. Senior-Level Scenario: UI says vehicle creation failed, but DB contains the vehicle. What do you investigate?

I would investigate the complete flow:

```text
UI
 ↓
API
 ↓
Service
 ↓
Database
```

Check:

1. API response.
2. HTTP status.
3. Application logs.
4. Database transaction.
5. Timeout.
6. Retry behavior.
7. Duplicate request.
8. Async processing.
9. UI error handling.
10. Whether the DB commit succeeded before the UI received an error.

This could be a transaction, timeout, retry, or error-handling issue rather than simply a database defect.

---

# 131. Senior-Level Scenario: API returns 200 but database contains incorrect data. What do you do?

I would compare:

```text
Request
   ↓
API Response
   ↓
Database Record
```

Then inspect:

* Request payload.
* Service transformation.
* Stored procedure.
* Database trigger.
* Mapping logic.
* Default values.
* Data type conversion.
* Transaction.
* Application logs.

I would create a defect only after identifying the expected behavior and reproducible mismatch.

---

# 132. Senior-Level Scenario: Duplicate records appear intermittently. How would you investigate?

I would check:

1. Concurrent requests.
2. Retry mechanism.
3. Idempotency.
4. Unique constraints.
5. Application logic.
6. Transaction isolation.
7. Message queue retries.
8. Batch jobs.
9. Database triggers.
10. Race conditions.

Example query:

```sql
SELECT business_key,
       COUNT(*)
FROM transactions
GROUP BY business_key
HAVING COUNT(*) > 1;
```

Then correlate duplicate records using timestamps and request IDs.

---

# 133. Senior-Level Scenario: Database validation passes manually but automation fails. What do you check?

I would check:

* Database connection.
* Environment.
* Credentials.
* Schema.
* Test data.
* Transaction state.
* Query parameters.
* Case sensitivity.
* Timezone.
* Replication delay.
* Connection pooling.
* Automation timing.
* Cleanup from previous tests.

A common mistake is assuming the automation is querying the same environment that was manually tested.

---

# 134. Senior-Level Scenario: Tests pass in QA but fail in production because of database data.

Investigate:

```text
Schema differences
Data volume
Indexes
Statistics
Configuration
Permissions
Stored procedures
Environment variables
Reference data
Database version
Replication
```

QA should compare environments and not assume that identical application code means identical database behavior.

---

# 135. Senior-Level Scenario: A database query returns different results in QA and production.

I would compare:

1. Query.
2. Database version.
3. Schema.
4. Data.
5. Indexes.
6. Constraints.
7. Views.
8. Stored procedures.
9. Functions.
10. Collation.
11. Timezone.
12. Configuration.
13. Statistics.
14. Permissions.

Then isolate the difference systematically.

---

# 136. Senior-Level Scenario: A production query is timing out.

I would:

```text
1. Reproduce safely
2. Check query execution plan
3. Check locks/blocking
4. Check indexes
5. Check row volume
6. Check database resources
7. Check recent deployments
8. Compare historical performance
9. Identify the bottleneck
10. Work with DBA/development team
```

I would avoid making unapproved production changes.

---

# 137. Senior-Level Scenario: How would you design database validation for a new feature?

I would start with the business flow:

```text
Requirement
    ↓
UI/API
    ↓
Business Logic
    ↓
Database Changes
```

Then identify:

* Tables affected.
* Columns affected.
* Relationships.
* Constraints.
* Stored procedures.
* Views.
* Triggers.
* Data transformations.
* Audit fields.
* Error scenarios.

Then create positive, negative, boundary, integration, regression, and data-integrity tests.

---

# 138. Senior-Level Scenario: How do you decide what database validations belong in automation?

Automate validations that are:

* Repeatable.
* Stable.
* Business-critical.
* Time-consuming manually.
* Data-intensive.
* Required for regression.

Examples:

```text
API creates record
        ↓
DB record validation
```

```text
UI updates record
        ↓
DB validation
```

```text
Batch job
        ↓
Record count/data validation
```

Avoid automating unstable implementation details that are not part of the business contract.

---

# 139. What are the most important SQL queries for a QA interview?

### Find duplicates

```sql
SELECT column_name,
       COUNT(*)
FROM table_name
GROUP BY column_name
HAVING COUNT(*) > 1;
```

### Find NULLs

```sql
SELECT *
FROM table_name
WHERE column_name IS NULL;
```

### Count records

```sql
SELECT COUNT(*)
FROM table_name;
```

### Find orphan records

```sql
SELECT child.*
FROM child_table child
LEFT JOIN parent_table parent
    ON child.parent_id = parent.id
WHERE parent.id IS NULL;
```

### Find latest record

```sql
SELECT *
FROM (
    SELECT t.*,
           ROW_NUMBER() OVER (
               PARTITION BY business_id
               ORDER BY created_date DESC
           ) AS rn
    FROM table_name t
) x
WHERE rn = 1;
```

### Group records

```sql
SELECT status,
       COUNT(*)
FROM table_name
GROUP BY status;
```

### Compare values

```sql
SELECT a.id,
       a.value AS source_value,
       b.value AS target_value
FROM table_a a
JOIN table_b b
    ON a.id = b.id
WHERE a.value <> b.value;
```

---

# 140. Final Senior QA Database Testing Checklist

Before completing database validation, check:

```text
[ ] Correct database/environment
[ ] Correct schema
[ ] Correct table
[ ] Correct test data
[ ] Record existence
[ ] Record count
[ ] Required fields
[ ] NULL handling
[ ] Duplicate records
[ ] Primary key
[ ] Foreign key
[ ] Referential integrity
[ ] Data types
[ ] Data length
[ ] Data precision
[ ] Business rules
[ ] CRUD operations
[ ] UI-to-DB validation
[ ] API-to-DB validation
[ ] DB-to-API validation
[ ] Stored procedures
[ ] Views
[ ] Triggers
[ ] Transactions
[ ] Commit/Rollback
[ ] Audit fields
[ ] Date/time validation
[ ] Timezone validation
[ ] Data migration
[ ] ETL validation
[ ] Batch processing
[ ] Performance
[ ] Indexes
[ ] Locks/blocking
[ ] Error handling
[ ] Security
[ ] Regression impact
[ ] Production safety
```

# 141. Quick Interview Strategy

For senior QA/SDET SQL questions, avoid answering only with a query.

Use this structure:

```text
1. Understand the business requirement
2. Identify the unique business key
3. Identify the affected tables
4. Write a targeted SQL query
5. Validate expected vs actual data
6. Check related records
7. Check negative scenarios
8. Check data integrity
9. Check logs/API/UI when necessary
10. Automate repeatable validations
```

### Example Interview Response

**Interviewer:** How would you validate that a vehicle was successfully created?

**Strong Answer:**

> I would capture the VIN or vehicle ID from the application or API response and use it as the business key. I would query the vehicle table and validate that the record exists with the expected VIN, customer ID, region, model, and status. I would also validate related customer data through the foreign-key relationship, check for duplicate VINs, verify audit fields such as created date, and confirm that the API/UI response matches the database. For regression, I would automate this validation using JDBC or the appropriate database client.

---

# 142. Key SQL Topics for Senior QA Interviews

The most important areas to master are:

```text
SQL Basics
    ↓
SELECT / WHERE / ORDER BY
    ↓
GROUP BY / HAVING
    ↓
JOINs
    ↓
Subqueries
    ↓
Aggregate Functions
    ↓
UNION / EXISTS
    ↓
CASE / COALESCE
    ↓
CTEs
    ↓
Window Functions
    ↓
ROW_NUMBER / RANK / DENSE_RANK
    ↓
CRUD
    ↓
Constraints
    ↓
Transactions
    ↓
Stored Procedures
    ↓
Views
    ↓
Triggers
    ↓
Indexes
    ↓
Execution Plans
    ↓
Performance
    ↓
Data Migration
    ↓
API/UI/DB Validation
    ↓
Database Automation
    ↓
Real-Time Production Scenarios
```

---

# 143. Final Interview Mindset

For a senior QA interview, the interviewer is usually evaluating more than whether you know SQL syntax.

Demonstrate that you can:

* Understand business data.
* Identify the correct database objects.
* Write efficient and safe SQL.
* Validate relationships.
* Detect data-quality issues.
* Investigate production problems.
* Understand transactions.
* Understand performance.
* Validate APIs and UI against the database.
* Automate database validation.
* Troubleshoot inconsistencies across distributed systems.
* Work safely with production data.

The strongest answer combines:

```text
Business Understanding
        +
SQL Knowledge
        +
Database Testing
        +
API/UI Validation
        +
Automation
        +
Production Troubleshooting
```
