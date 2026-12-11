# Day 4 – SQL DDL and DML Commands

## Topics Covered
- Introduction to SQL Commands
- DDL – Data Definition Language
- DML – Data Manipulation Language
- CREATE
- ALTER
- DROP
- TRUNCATE
- INSERT
- UPDATE
- DELETE

## 1. DDL – Data Definition Language

DDL commands are used to create and modify database structures.

### CREATE
Creates a new table.

```sql
CREATE TABLE Employee (
    EmpID INT,
    EmpName VARCHAR(50),
    Age INT
);
```

### ALTER
Modifies an existing table structure.

```sql
ALTER TABLE Employee
ADD Salary DECIMAL(10,2);
```

### DROP
Deletes a table and its structure.

```sql
DROP TABLE Employee;
```

### TRUNCATE
Removes all records while keeping the table structure.

```sql
TRUNCATE TABLE Employee;
```

## 2. DML – Data Manipulation Language

DML commands are used to manage records inside tables.

### INSERT
Adds new records.

```sql
INSERT INTO Employee
(EmpID, EmpName, Age)
VALUES
(1, 'Ravi', 22);
```

### UPDATE
Modifies existing records.

```sql
UPDATE Employee
SET Age = 23
WHERE EmpID = 1;
```

### DELETE
Deletes specific records.

```sql
DELETE FROM Employee
WHERE EmpID = 1;
```

## What I Understood
I understood the difference between DDL and DML commands. DDL is used to manage database structures, whereas DML is used to insert, update, and delete records.

## Practical Learning
- Created tables using CREATE.
- Modified table structures using ALTER.
- Inserted records using INSERT.
- Updated records using UPDATE.
- Deleted records using DELETE.

## Learning Outcome
Understood the basic DDL and DML commands and learned how to perform database operations using SQL Server.
