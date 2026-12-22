# Day 08 – C# Fundamentals Part 1

**Week 1 | Foundations | Day 8 of 30**

## Topics Covered

### 1. Variables and Data Types

Learned how to declare variables and store different types of values in C#.

| Data Type | Description |
|---|---|
| `int` | Stores whole numbers |
| `string` | Stores text |
| `bool` | Stores true or false values |
| `decimal` | Stores precise decimal values |
| `double` | Stores floating-point numbers |
| `char` | Stores a single character |

**Code Example:**

```csharp
int age = 21;
string name = "Ragavi";
bool isStudent = true;
decimal price = 2500.50m;
double percentage = 85.5;
char grade = 'A';

Console.WriteLine(name);
Console.WriteLine(age);
Console.WriteLine(isStudent);
Console.WriteLine(price);
Console.WriteLine(percentage);
Console.WriteLine(grade);
```

### 2. Type Conversion and Type Casting

Learned how to convert values from one data type to another.

**Implicit Conversion**

Automatically converts a smaller compatible data type into a larger data type.

```csharp
int number = 100;
double result = number;

Console.WriteLine(result);
```

**Explicit Conversion**

Manually converts a value using a casting operator.

```csharp
double price = 99.99;
int result = (int)price;

Console.WriteLine(result);
```

**Using Convert Methods**

```csharp
string ageText = "21";
int age = Convert.ToInt32(ageText);

Console.WriteLine(age);
```

### 3. Operators in C#

Learned different types of operators used to perform calculations and comparisons.

- Arithmetic Operators
- Assignment Operators
- Comparison Operators
- Logical Operators
- Increment and Decrement Operators
- Conditional (Ternary) Operator

**Code Example:**

```csharp
int a = 10;
int b = 5;

Console.WriteLine(a + b);
Console.WriteLine(a - b);
Console.WriteLine(a * b);
Console.WriteLine(a / b);
Console.WriteLine(a % b);
```

**Output:**

```text
15
5
50
2
0
```

## Practical Exercise – Product Bill Calculator

Developed a simple Product Bill Calculator using C# variables, decimal values, arithmetic operators, and string interpolation.

**Code:**

```csharp
string productName = "Laptop";

decimal price = 1000m;
int quantity = 2;

decimal total = price * quantity;
decimal discount = total * 0.10m;
decimal finalPrice = total - discount;

Console.WriteLine("PRODUCT BILL");
Console.WriteLine($"Product: {productName}");
Console.WriteLine($"Price: {price}");
Console.WriteLine($"Quantity: {quantity}");
Console.WriteLine($"Total: {total}");
Console.WriteLine($"Discount: {discount}");
Console.WriteLine($"Final Price: {finalPrice}");
```

**Output:**

```text
PRODUCT BILL
Product: Laptop
Price: 1000
Quantity: 2
Total: 2000
Discount: 200.00
Final Price: 1800.00
```

## Key Learnings

- Declaring and initializing variables.
- Understanding commonly used C# data types.
- Performing implicit and explicit type conversions.
- Converting values using built-in Convert methods.
- Performing arithmetic calculations.
- Using comparison and logical operators.
- Understanding assignment, increment, and decrement operators.
- Applying C# fundamentals in a practical billing application.

## Tools & Technologies

- C#
- .NET 10 SDK
- Visual Studio Code
- PowerShell

## Learning Outcome

Gained a basic understanding of C# fundamentals and applied variables, data types, type conversions, and operators in a practical console application.

**Day 08 Status: Completed**

**Next:** Conditional Statements and Loops – `if`, `if-else`, `switch`, `for`, `foreach`, and `while`.
