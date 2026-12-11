# Day 3 – SQL Server Data Types

## Topics Covered
- Introduction to SQL Data Types
- Numeric Data Types
- Character Data Types
- String Data Types
- Date and Time Data Types
- Boolean Data Type

## What I Learned

### Numeric Data Types
- INT – Stores integer values.
- BIGINT – Stores large integer values.
- FLOAT – Stores approximate decimal values.
- DECIMAL – Stores exact decimal values.

### String Data Types
- CHAR – Fixed-length character values.
- VARCHAR – Variable-length character values.
- NCHAR – Fixed-length Unicode character values.
- NVARCHAR – Variable-length Unicode character values.

### Date and Time Data Types
- DATE – Stores date values.
- TIME – Stores time values.
- DATETIME – Stores date and time values.
- DATETIME2 – Stores date and time with higher precision.

### Boolean Data Type
- BIT – Stores 0, 1, or NULL.

## Practical Learning

```sql
CREATE TABLE Employee (
    EmpID INT,
    EmpName VARCHAR(50),
    Age INT,
    Salary DECIMAL(10,2),
    JoiningDate DATE,
    IsActive BIT
);

SELECT * FROM Employee;
```

## What I Understood
I understood that data types define the type of values that can be stored in database columns. Selecting appropriate data types helps maintain data accuracy and consistency.

## Learning Outcome
Learned different SQL Server data types and their usage while creating database tables.
