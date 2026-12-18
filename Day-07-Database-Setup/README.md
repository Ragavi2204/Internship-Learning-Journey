---

# Day 07 – PostgreSQL Setup & .NET 10 Environment Configuration

## 1. Objective

Set up the development environment for Full Stack Development using React, TypeScript, .NET 10 and PostgreSQL.

## 2. Tools and Technologies

- .NET 10 SDK
- Node.js
- npm
- Git
- Docker
- PostgreSQL 18
- DBeaver

## 3. Environment Verification

| Technology | Version / Status |
|---|---|
| .NET SDK | 10.0.405 |
| Node.js | v22.18.0 |
| npm | 10.9.3 |
| Git | 2.53.0 |
| Docker | 29.10.1 |
| PostgreSQL | 18.7 |

## 4. PostgreSQL Installation

- Installed PostgreSQL 18.7 on Windows.
- Verified PostgreSQL database service.
- Confirmed PostgreSQL service was running.
- Configured PostgreSQL bin directory in the PATH environment variable.

### Version Verification

```powershell
psql --version
```

Output:

```text
psql (PostgreSQL) 18.7
```

## 5. DBeaver Configuration

- Opened DBeaver.
- Created a new PostgreSQL connection.
- Configured localhost connection.
- Used port 5432.
- Successfully connected PostgreSQL with DBeaver.

### Connection Details

| Property | Value |
|---|---|
| Host | localhost |
| Port | 5432 |
| Database | postgres |
| Username | postgres |

## 6. Database Creation

Created a new database named:

```sql
CREATE DATABASE inventory_db;
```

Verified the database in DBeaver.

## 7. .NET SDK Verification

Installed .NET 10 SDK and configured the Windows PATH environment variable.

```powershell
dotnet --version
dotnet --list-sdks
```

Output:

```text
10.0.405
10.0.405 [C:\Program Files\dotnet\sdk]
```

## 8. What I Learned

- Understood the difference between MySQL and PostgreSQL.
- Learned PostgreSQL installation and configuration.
- Understood database server and database client concepts.
- Learned how to connect PostgreSQL with DBeaver.
- Practiced environment variable and PATH configuration.
- Understood the role of .NET SDK in backend development.
- Created a PostgreSQL database for the Inventory Management project.

## 9. Outcome

Successfully configured the PostgreSQL database environment, connected PostgreSQL with DBeaver, created the `inventory_db` database and verified the .NET 10 SDK.

**Status: Completed**
