# Day 06 - SQL Joins and Aggregate Functions

## 1. SQL Joins

SQL Joins are used to combine records from two or more tables based on a related column.

### 1.1 INNER JOIN

Returns only matching records from both tables.

```sql
SELECT
    S.StudentID,
    S.StudentName,
    D.DeptName
FROM Student_Key S
INNER JOIN Department_Key D
ON S.DeptID = D.DeptID;
```

**Expected Output:**

| StudentID | StudentName | DeptName |
|---|---|---|
| 1 | Arun | IT |
| 2 | Ragavi | HR |

### 1.2 LEFT JOIN

Returns all records from the left table and matching records from the right table.

```sql
SELECT
    S.StudentID,
    S.StudentName,
    D.DeptName
FROM Student_Key S
LEFT JOIN Department_Key D
ON S.DeptID = D.DeptID;
```

**Expected Output:** All students are displayed. Unmatched department names appear as NULL.

### 1.3 RIGHT JOIN

Returns all records from the right table and matching records from the left table.

```sql
SELECT
    S.StudentID,
    S.StudentName,
    D.DeptName
FROM Student_Key S
RIGHT JOIN Department_Key D
ON S.DeptID = D.DeptID;
```

**Expected Output:** All departments are displayed. Unmatched student details appear as NULL.

### 1.4 FULL OUTER JOIN

Returns all matching and non-matching records from both tables.

```sql
SELECT
    S.StudentID,
    S.StudentName,
    D.DeptName
FROM Student_Key S
FULL OUTER JOIN Department_Key D
ON S.DeptID = D.DeptID;
```

### 1.5 SELF JOIN

Joins a table with itself to identify relationships between records.

```sql
CREATE TABLE Employee_Manager (
    EmpID INT,
    EmpName VARCHAR(50),
    ManagerID INT
);

INSERT INTO Employee_Manager
VALUES
(1, 'Ravi', NULL),
(2, 'Ragavi', 1),
(3, 'Priya', 1),
(4, 'Divya', 2);

SELECT
    E.EmpName AS Employee,
    M.EmpName AS Manager
FROM Employee_Manager E
LEFT JOIN Employee_Manager M
ON E.ManagerID = M.EmpID;
```

**Expected Output:**

| Employee | Manager |
|---|---|
| Ravi | NULL |
| Ragavi | Ravi |
| Priya | Ravi |
| Divya | Ragavi |

### 1.6 CROSS JOIN

Returns all possible combinations of records from both tables.

```sql
SELECT
    S.StudentName,
    D.DeptName
FROM Student_Key S
CROSS JOIN Department_Key D;
```

## 2. SELECT Statements and Operators

### 2.1 SELECT Statement

```sql
SELECT StudentName
FROM Student_Key;
```

### 2.2 DISTINCT

Returns unique values.

```sql
SELECT DISTINCT DeptID
FROM Student_Key;
```

### 2.3 WHERE Clause

Filters records based on a condition.

```sql
SELECT *
FROM Student_Key
WHERE Age > 20;
```

### 2.4 AND Operator

Both conditions must be true.

```sql
SELECT *
FROM Student_Key
WHERE Age > 20 AND DeptID = 10;
```

### 2.5 OR Operator

At least one condition must be true.

```sql
SELECT *
FROM Student_Key
WHERE DeptID = 10 OR DeptID = 20;
```

### 2.6 NOT Operator

Returns records that do not satisfy the condition.

```sql
SELECT *
FROM Student_Key
WHERE NOT DeptID = 10;
```

### 2.7 IN Operator

Checks values within a specified list.

```sql
SELECT *
FROM Student_Key
WHERE DeptID IN (10, 20);
```

### 2.8 BETWEEN Operator

Selects values within a range.

```sql
SELECT *
FROM Student_Key
WHERE Age BETWEEN 20 AND 22;
```

### 2.9 LIKE Operator

Used for pattern matching.

```sql
-- Name starts with R
SELECT * FROM Student_Key
WHERE StudentName LIKE 'R%';

-- Name ends with a
SELECT * FROM Student_Key
WHERE StudentName LIKE '%a';

-- Name contains avi
SELECT * FROM Student_Key
WHERE StudentName LIKE '%avi%';

-- Second character is a
SELECT * FROM Student_Key
WHERE StudentName LIKE '_a%';
```

### 2.10 IS NULL

Checks NULL values.

```sql
SELECT *
FROM Student_Key
WHERE DeptID IS NULL;
```

### 2.11 ORDER BY

Sorts records in ascending or descending order.

```sql
-- Ascending
SELECT *
FROM Student_Key
ORDER BY StudentName ASC;

-- Descending
SELECT *
FROM Student_Key
ORDER BY StudentName DESC;
```

## 3. Aggregate Functions

Aggregate functions perform calculations on multiple records.

### Employee Table Creation

```sql
USE SQL_Practice;
GO

IF OBJECT_ID('dbo.Employee', 'U') IS NULL
BEGIN
    CREATE TABLE dbo.Employee (
        EmpID INT PRIMARY KEY,
        EmpName VARCHAR(50),
        Age INT,
        Department VARCHAR(50),
        Salary INT
    );

    INSERT INTO dbo.Employee
    (EmpID, EmpName, Age, Department, Salary)
    VALUES
    (101, 'Ragavi', 21, 'IT', 25000),
    (102, 'Priya', 22, 'HR', 30000),
    (103, 'Divya', 23, 'IT', 35000),
    (104, 'Kaviya', 21, 'Sales', 28000),
    (105, 'Nisha', 24, 'HR', 40000);
END;
GO

SELECT * FROM dbo.Employee;
GO
```

### 3.1 COUNT()

Counts the total number of records.

```sql
SELECT COUNT(*) AS TotalEmployees
FROM dbo.Employee;
```

**Output:** 5

### 3.2 SUM()

Calculates the total salary.

```sql
SELECT SUM(Salary) AS TotalSalary
FROM dbo.Employee;
```

**Output:** 158000

### 3.3 AVG()

Calculates the average salary.

```sql
SELECT AVG(Salary) AS AverageSalary
FROM dbo.Employee;
```

**Output:** 31600

### 3.4 MIN()

Returns the minimum salary.

```sql
SELECT MIN(Salary) AS MinimumSalary
FROM dbo.Employee;
```

**Output:** 25000

### 3.5 MAX()

Returns the maximum salary.

```sql
SELECT MAX(Salary) AS MaximumSalary
FROM dbo.Employee;
```

**Output:** 40000

### 3.6 All Aggregate Functions

```sql
SELECT
    COUNT(*) AS TotalEmployees,
    SUM(Salary) AS TotalSalary,
    AVG(Salary) AS AverageSalary,
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary
FROM dbo.Employee;
```

**Expected Output:**

| TotalEmployees | TotalSalary | AverageSalary | MinimumSalary | MaximumSalary |
|---|---|---|---|---|
| 5 | 158000 | 31600 | 25000 | 40000 |

## 4. GROUP BY

GROUP BY groups records with the same column values.

### 4.1 Department-wise Employee Count

```sql
SELECT
    Department,
    COUNT(*) AS TotalEmployees
FROM dbo.Employee
GROUP BY Department;
```

### 4.2 Department-wise Total Salary

```sql
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM dbo.Employee
GROUP BY Department;
```

### 4.3 Department-wise Average Salary

```sql
SELECT
    Department,
    AVG(Salary) AS AverageSalary
FROM dbo.Employee
GROUP BY Department;
```

### 4.4 Department-wise Minimum Salary

```sql
SELECT
    Department,
    MIN(Salary) AS MinimumSalary
FROM dbo.Employee
GROUP BY Department;
```

### 4.5 Department-wise Maximum Salary

```sql
SELECT
    Department,
    MAX(Salary) AS MaximumSalary
FROM dbo.Employee
GROUP BY Department;
```

### 4.6 Department-wise Salary Summary

```sql
SELECT
    Department,
    COUNT(*) AS TotalEmployees,
    SUM(Salary) AS TotalSalary,
    AVG(Salary) AS AverageSalary,
    MIN(Salary) AS MinimumSalary,
    MAX(Salary) AS MaximumSalary
FROM dbo.Employee
GROUP BY Department;
```

**Expected Output:**

| Department | TotalEmployees | TotalSalary | AverageSalary | MinimumSalary | MaximumSalary |
|---|---:|---:|---:|---:|---:|
| HR | 2 | 70000 | 35000 | 30000 | 40000 |
| IT | 2 | 60000 | 30000 | 25000 | 35000 |
| Sales | 1 | 28000 | 28000 | 28000 | 28000 |

## 5. HAVING Clause

HAVING filters grouped records based on aggregate conditions.

### 5.1 Departments with More Than One Employee

```sql
SELECT
    Department,
    COUNT(*) AS TotalEmployees
FROM dbo.Employee
GROUP BY Department
HAVING COUNT(*) > 1;
```

### 5.2 Departments with Total Salary Above 50000

```sql
SELECT
    Department,
    SUM(Salary) AS TotalSalary
FROM dbo.Employee
GROUP BY Department
HAVING SUM(Salary) > 50000;
```

## 6. WHERE with GROUP BY

WHERE filters records before grouping.

```sql
SELECT
    Department,
    AVG(Salary) AS AverageSalary
FROM dbo.Employee
WHERE Salary > 25000
GROUP BY Department;
```

## 7. Complete Filtering Query

Combines WHERE, GROUP BY, HAVING and ORDER BY.

```sql
SELECT
    Department,
    COUNT(*) AS TotalEmployees,
    SUM(Salary) AS TotalSalary
FROM dbo.Employee
WHERE Salary >= 25000
GROUP BY Department
HAVING COUNT(*) >= 1
ORDER BY TotalSalary DESC;
```

**Expected Output:**

| Department | TotalEmployees | TotalSalary |
|---|---:|---:|
| HR | 2 | 70000 |
| IT | 2 | 60000 |
| Sales | 1 | 28000 |

## 8. What I Learned

- Different types of SQL Joins.
- Combining data from multiple tables.
- SELECT and DISTINCT statements.
- WHERE clause and filtering operators.
- Pattern matching using LIKE.
- NULL value checking.
- Sorting using ORDER BY.
- Aggregate functions: COUNT, SUM, AVG, MIN and MAX.
- Grouping records using GROUP BY.
- Filtering groups using HAVING.
- Combining multiple SQL clauses.

## 9. Tools Used

- Microsoft SQL Server
- DBeaver
- Docker

## 10. Conclusion

Today I learned how to retrieve, combine, filter and summarize data using SQL queries in Microsoft SQL Server. I practiced different JOIN operations, filtering operators and aggregate functions using DBeaver.
