# Day 03 – C# Fundamentals Part 2 (OOP)

**Week 1 | Foundations | Day 3 of 30**

## Topics Covered
- Classes and Objects
- Constructors and Properties
- Inheritance
- Polymorphism
- Interfaces and Abstract Classes
- Collections – List<T> and Dictionary<K,V>

## Practical Task – Product Management System

### Objective
Create a simple Product Management System using C# Object-Oriented Programming concepts.

### Classes Used

**1. Product Class**
- Id
- Name
- Price
- Stock
- Parameterized Constructor

**2. ProductService Class**

Methods:
- `AddProduct()` – Adds a new product.
- `ListProducts()` – Displays all products.
- `FindProduct()` – Searches for a product using its ID.

### Concepts Implemented
- Created a Product class to represent product details.
- Used properties to store product information.
- Used a constructor to initialize product values.
- Used `List<Product>` to store multiple products.
- Used methods to add, display, and search products.
- Used `foreach` to display product details.
- Used `Find()` to search for a product by ID.

## Sample Output

```text
Product added successfully!
Product added successfully!
Product added successfully!

--- Product List ---
ID: 101
Name: Laptop
Price: 50000
Stock: 10

ID: 102
Name: Mouse
Price: 500
Stock: 25

ID: 103
Name: Keyboard
Price: 1200
Stock: 15

--- Search Product ---
Product Found: Mouse
Price: 500
Stock: 25
```

## Tools Used
- C#
- .NET 10 SDK
- Visual Studio Code
- PowerShell

## Status
Completed – Day 03 OOP concepts and practical implementation.
