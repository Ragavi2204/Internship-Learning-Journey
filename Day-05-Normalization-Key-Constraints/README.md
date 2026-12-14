
# Day 05 - Normalization and Key Constraints

## 1. Introduction

Today I learned about Database Normalization and Key Constraints in SQL Server.

Normalization is the process of organizing data into tables to reduce data redundancy and improve data consistency.

Key constraints help maintain accuracy and relationships between tables.

## 2. Database Normalization

Normalization is used to:
- Reduce duplicate data.
- Avoid data inconsistency.
- Organize database tables.
- Improve data integrity.

### First Normal Form (1NF)

A table is in 1NF when:
- Each column contains atomic (single) values.
- There are no repeating groups.
- Each row can be uniquely identified.

Example:

```sql
CREATE TABLE Student (
    StudentID INT PRIMARY KEY,
    StudentName VARCHAR(50),
    Course VARCHAR(50)
);
```

### Second Normal Form (2NF)

A table is in 2NF when:
- It is already in 1NF.
- Every non-key column depends on the whole primary key.
- Partial dependency is removed.

### Third Normal Form (3NF)

A table is in 3NF when:
- It is already in 2NF.
- Non-key columns depend only on the primary key.
- Transitive dependency is removed.

## 3. Key Constraints

Keys are used to identify records and establish relationships between tables.

### Primary Key

- Uniquely identifies each row.
- Does not allow NULL values.
- Does not allow duplicate values.

```sql
CREATE TABLE Department (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);
```

### Foreign Key

- Connects two tables.
- References a primary key or unique key in another table.
- Maintains referential integrity.

```sql
CREATE TABLE Employee (
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Department(DeptID)
);
```

### UNIQUE Constraint

- Prevents duplicate values in a column.

```sql
CREATE TABLE Users (
    UserID INT PRIMARY KEY,
    Email VARCHAR(100) UNIQUE
);
```

### NOT NULL Constraint

- Ensures that a column cannot contain NULL values.

```sql
CREATE TABLE StudentDetails (
    StudentID INT PRIMARY KEY,
    StudentName VARCHAR(50) NOT NULL
);
```

### CHECK Constraint

- Ensures that values satisfy a specified condition.

```sql
CREATE TABLE Staff (
    StaffID INT PRIMARY KEY,
    Age INT CHECK (Age >= 18)
);
```

### DEFAULT Constraint

- Assigns a default value when no value is provided.

```sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    Status VARCHAR(20) DEFAULT 'Pending'
);
```

## 4. Practical Example

```sql
CREATE TABLE Department (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50) UNIQUE
);

CREATE TABLE Employee (
    EmpID INT PRIMARY KEY,
    EmpName VARCHAR(50) NOT NULL,
    Age INT CHECK (Age >= 18),
    Salary DECIMAL(10,2),
    DeptID INT,
    Status VARCHAR(20) DEFAULT 'Active',
    FOREIGN KEY (DeptID) REFERENCES Department(DeptID)
);

INSERT INTO Department
VALUES (1, 'IT'), (2, 'HR');

INSERT INTO Employee (EmpID, EmpName, Age, Salary, DeptID)
VALUES
(101, 'Arun', 22, 25000, 1),
(102, 'Priya', 23, 30000, 2);

SELECT * FROM Department;
SELECT * FROM Employee;
```

## 5. What I Understood

- Normalization reduces data redundancy.
- 1NF ensures atomic values.
- 2NF removes partial dependency.
- 3NF removes transitive dependency.
- Primary Key uniquely identifies records.
- Foreign Key connects related tables.
- UNIQUE prevents duplicate values.
- CHECK validates data.
- DEFAULT provides a default value.
- NOT NULL prevents NULL values.

## 6. Tools Used

- Microsoft SQL Server
- DBeaver
- Docker

## 7. Conclusion

Today I learned how normalization organizes database tables and how key constraints maintain data integrity and relationships in SQL Server.
