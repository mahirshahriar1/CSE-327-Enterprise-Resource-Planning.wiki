# Database Schema Documentation

![DB Schema](https://firebasestorage.googleapis.com/v0/b/nsucpc-97cd3.appspot.com/o/wiki%2FDb_Schema.jpg?alt=media&token=cfd8ade2-4b80-4e6f-9b8d-ca16bfdbf372)


## Overview
This document provides an overview of the database schema, explaining each table, its columns, and relationships. This schema supports user management, attendance tracking, leave management, product inventory, sales orders, and financial transactions.

---

## Tables

### 1. `users` Table
Stores user information, including roles and departments.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique user identifier   |
| `name`         | `VARCHAR(100)` | User's full name                      |
| `email`        | `VARCHAR(100)` | Unique user email                     |
| `password`     | `VARCHAR(255)` | User's password                       |
| `role_id`      | `INT`          | References `roles(id)`                |
| `department`   | `VARCHAR(100)` | User's department                     |
| `needs_new_pass` | `BOOLEAN`    | Flag for password reset requirement   |

### 2. `roles` Table
Defines user roles and permissions.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique role identifier   |
| `role_name`    | `VARCHAR(50)`  | Role name (e.g., Admin, Employee)     |
| `permissions`  | `VARCHAR(255)` | Role-specific permissions             |

### 3. `attendance` Table
Tracks user attendance with check-in and check-out timestamps.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique attendance record |
| `user_id`      | `INT`          | References `users(id)`                |
| `check_in`     | `TIMESTAMP`    | Check-in time                         |
| `check_out`    | `TIMESTAMP`    | Check-out time                        |
| `total_hours`  | `DECIMAL(5,2)` | Total hours worked                    |

### 4. `leave` Table
Manages user leave details.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique leave record      |
| `user_id`      | `INT`          | References `users(id)`                |
| `leave_type`   | `VARCHAR(50)`  | Type of leave (e.g., sick, vacation)  |
| `start_date`   | `DATE`         | Start date of leave                   |
| `end_date`     | `DATE`         | End date of leave                     |
| `status`       | `VARCHAR(20)`  | Leave status (e.g., approved, pending)|

### 5. `products` Table
Stores information about products.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique product identifier|
| `name`         | `VARCHAR(100)` | Product name                          |
| `brand`        | `VARCHAR(50)`  | Product brand                         |
| `season`       | `VARCHAR(50)`  | Season (e.g., summer, winter)         |
| `price`        | `DECIMAL(10,2)`| Product price                         |

### 6. `stock` Table
Manages stock levels for products across warehouses.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique stock record      |
| `product_id`   | `INT`          | References `products(id)`             |
| `quantity`     | `INT`          | Quantity in stock                     |
| `warehouse_id` | `INT`          | References `warehouses(id)`           |
| `location`     | `VARCHAR(100)` | Stock location                        |

### 7. `warehouses` Table
Stores information about warehouses.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique warehouse ID      |
| `name`         | `VARCHAR(100)` | Warehouse name                        |
| `capacity`     | `INT`          | Capacity of warehouse                 |
| `location`     | `VARCHAR(100)` | Warehouse location                    |

### 8. `customers` Table
Stores customer information.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique customer ID       |
| `name`         | `VARCHAR(100)` | Customer's name                       |
| `contact`      | `VARCHAR(50)`  | Contact information                   |
| `order_history`| `TEXT`         | Customer's order history              |

### 9. `sales_orders` Table
Tracks sales orders placed by customers.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique sales order ID    |
| `customer_id`  | `INT`          | References `customers(id)`            |
| `product_id`   | `INT`          | References `products(id)`             |
| `order_date`   | `DATE`         | Order date                            |
| `quantity`     | `INT`          | Quantity ordered                      |

### 10. `invoices` Table
Manages invoices linked to sales orders.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique invoice ID        |
| `sales_order_id` | `INT`        | References `sales_orders(id)`         |
| `customer_id`  | `INT`          | References `customers(id)`            |
| `amount`       | `DECIMAL(10,2)`| Invoice amount                        |
| `status`       | `VARCHAR(20)`  | Invoice status (e.g., paid, pending)  |

### 11. `financial_transactions` Table
Logs all financial transactions.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique transaction ID    |
| `account_type` | `VARCHAR(50)`  | Type of account (e.g., revenue, expense) |
| `amount`       | `DECIMAL(10,2)`| Transaction amount                    |
| `transaction_date` | `DATE`     | Date of transaction                   |

### 12. `payments` Table
Stores payment details for invoices.

| Column         | Type           | Description                           |
|----------------|----------------|---------------------------------------|
| `id`           | `SERIAL`       | Primary key, unique payment ID        |
| `invoice_id`   | `INT`          | References `invoices(id)`             |
| `amount`       | `DECIMAL(10,2)`| Payment amount                        |
| `payment_date` | `DATE`         | Date of payment                       |
| `payment_method` | `VARCHAR(50)`| Payment method (e.g., credit card)    |

---

## Relationships

- **User and Role**: A user is associated with a role via the `role_id` in the `users` table, which references `roles(id)`.
- **User and Attendance**: The `attendance` table tracks each user's attendance records, linked via `user_id`.
- **User and Leave**: The `leave` table manages leave records for users, linked via `user_id`.
- **Product and Stock**: The `stock` table tracks quantities for each product in different warehouses, linked via `product_id`.
- **Product and Sales Orders**: The `sales_orders` table links customer orders to products via `product_id`.
- **Sales Orders and Invoices**: Each sales order can generate an invoice, linked via `sales_order_id` in the `invoices` table.
- **Invoice and Payment**: Payments are linked to invoices through `invoice_id` in the `payments` table.

---

## Sample Data for Roles

```sql
INSERT INTO roles (role_name, permissions)
VALUES 
    ('Admin', 'all_permissions'),
    ('Employee', 'basic_permissions'),
    ('Sales Group', 'sales_permissions'),
    ('Purchase Group', 'purchase_permissions'),
    ('Accountant', 'finance_permissions'),
    ('Corporate', 'corporate_permissions')
ON CONFLICT (role_name) DO NOTHING;
