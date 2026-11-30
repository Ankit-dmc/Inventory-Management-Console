# Inventory Management Console

A simple console-based Inventory Management System built with **Java**, **JDBC** and **PostgreSQL**. It runs entirely in the terminal and stores all data in a PostgreSQL database.

## Features

- Add, view, update and delete products
- Track stock levels per product
- Manage customers
- Place and manage orders with stock validation
- Custom exceptions for out-of-stock and invalid-order cases
- Menu-driven console interface

## Tech Stack

| Layer | Technology |
|-------|------------|
| Language | Java |
| Database | PostgreSQL |
| Connectivity | JDBC (PostgreSQL JDBC driver) |
| Build tool | Maven |

## Project Structure

```
Inventory-Management-Console
├── pom.xml
└── src
    └── main/java
        ├── model        # Product, Customer, Warehouse, Inventory, Order, OrderItem, OrderStatus
        ├── dao          # ProductDAO, CustomerDAO, InventoryDAO, OrderDAO (JDBC access)
        ├── service      # ProductService, CustomerService, InventoryService, OrderService
        ├── exception    # OutOfStockException, InvalidOrderException
        ├── util         # DBConnection
        └── Main.java    # Console menu / entry point
```

The code follows a layered design: **Main → Service → DAO → Database**.

## Prerequisites

- JDK 17 or higher
- Maven 3.8+
- PostgreSQL 14+

## Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/coder-subhajit/Inventory-Management-Console.git
   cd Inventory-Management-Console
   ```

2. **Create the database**

   ```sql
   CREATE DATABASE inventory_db;
   ```

   Then create the required tables in `inventory_db`.

3. **Configure the connection**

   Open `DBConnection.java` (in the `util` package) and set your details:

   ```java
   private static final String URL = "jdbc:postgresql://localhost:5432/inventory_db";
   private static final String USER = "your_username";
   private static final String PASSWORD = "your_password";
   ```

4. **Build the project**

   ```bash
   mvn clean install
   ```

5. **Run the application**

   ```bash
   mvn exec:java -Dexec.mainClass="Main"
   ```

   Or run `Main.java` directly from your IDE (IntelliJ / Eclipse).

## Usage

On launch, a menu is shown in the terminal. Enter the number of the option you want:

```
===== Inventory Management =====
1. Product Management
2. Customer Management
3. Inventory / Stock
4. Orders
0. Exit
```

## Future Improvements

- Migrate to Spring Boot with REST APIs (see **NexCart**)
- Add a web frontend
- Add unit tests with JUnit
- Add authentication and role-based access

## Author

**Subhajit Barik**
[GitHub](https://github.com/coder-subhajit) · [LinkedIn](https://linkedin.com/in/subhajit-barik-24549531a) ·
