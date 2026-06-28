Excellent. We'll build this like a real enterprise application. Below is **Module 1 – Security** for **MariaDB 10.6+**.

This module creates:

* Roles
* Users
* Audit columns
* Foreign key constraints
* Indexes
* Sample data

---

# Module 1 - Security

```sql
CREATE DATABASE IF NOT EXISTS alan_store
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;

USE alan_store;
```

---

# Table : roles

```sql
CREATE TABLE roles
(
    role_id INT UNSIGNED NOT NULL AUTO_INCREMENT,

    role_code VARCHAR(30) NOT NULL,
    role_name VARCHAR(100) NOT NULL,
    description VARCHAR(255),

    is_active TINYINT(1) NOT NULL DEFAULT 1,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (role_id),

    UNIQUE KEY uk_roles_role_code(role_code),
    UNIQUE KEY uk_roles_role_name(role_name)

) ENGINE=InnoDB;
```

---

# Default Roles

```sql
INSERT INTO roles
(role_code,role_name,description)
VALUES

('ADMIN',
'Administrator',
'System Administrator'),

('MANAGER',
'Store Manager',
'Store Operations'),

('CASHIER',
'Cashier',
'Sales Counter'),

('INVENTORY',
'Inventory Manager',
'Warehouse'),

('ACCOUNTING',
'Accounting',
'Finance'),

('REPORTING',
'Reporting',
'Read Only');
```

---

# Table : users

```sql
CREATE TABLE users
(
    user_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    username VARCHAR(50) NOT NULL,

    password_hash VARCHAR(255) NOT NULL,

    first_name VARCHAR(100) NOT NULL,

    last_name VARCHAR(100),

    email VARCHAR(150),

    phone VARCHAR(30),

    role_id INT UNSIGNED NOT NULL,

    employee_number VARCHAR(30),

    is_active TINYINT(1) NOT NULL DEFAULT 1,

    last_login TIMESTAMP NULL,

    failed_login_attempts SMALLINT NOT NULL DEFAULT 0,

    password_changed_at TIMESTAMP NULL,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY(user_id),

    CONSTRAINT fk_users_role
        FOREIGN KEY(role_id)
        REFERENCES roles(role_id),

    UNIQUE KEY uk_username(username),

    UNIQUE KEY uk_email(email),

    INDEX idx_users_role(role_id),

    INDEX idx_users_active(is_active)

) ENGINE=InnoDB;
```

---

# Sample Users

Passwords below are placeholders. In the application, store **bcrypt** password hashes instead of plain text.

```sql
INSERT INTO users
(
username,
password_hash,
first_name,
last_name,
email,
phone,
role_id,
employee_number
)
VALUES

(
'admin',
'CHANGE_ME_TO_BCRYPT_HASH',
'Alan',
'Administrator',
'admin@cloudinvation.com',
'4085551000',
1,
'E100'
),

(
'manager',
'CHANGE_ME_TO_BCRYPT_HASH',
'John',
'Manager',
'manager@cloudinvation.com',
'4085551001',
2,
'E101'
),

(
'cashier1',
'CHANGE_ME_TO_BCRYPT_HASH',
'Sarah',
'Cashier',
'cashier@cloudinvation.com',
'4085551002',
3,
'E102'
);
```

---

# View - Active Users

```sql
CREATE VIEW vw_active_users AS

SELECT

u.user_id,
u.username,
u.first_name,
u.last_name,
u.email,
r.role_name,
u.last_login

FROM users u

JOIN roles r
ON u.role_id=r.role_id

WHERE u.is_active=1;
```

---

# View - User Roles

```sql
CREATE VIEW vw_user_roles AS

SELECT

u.username,

CONCAT(u.first_name,' ',u.last_name) AS full_name,

r.role_code,

r.role_name

FROM users u

JOIN roles r

ON r.role_id=u.role_id;
```

---

# Recommended indexes

```sql
CREATE INDEX idx_users_last_login
ON users(last_login);

CREATE INDEX idx_users_employee
ON users(employee_number);
```

---

# Security Best Practices

Your son should follow these rules from the beginning:

* **Never store plain-text passwords.** Use a strong password hashing algorithm such as **bcrypt** in the backend application before saving passwords.
* Enforce unique usernames and email addresses.
* Use role-based authorization (Admin, Manager, Cashier, etc.) rather than hardcoding permissions.
* Record failed login attempts and consider locking accounts after repeated failures.
* Use HTTPS in production so credentials are encrypted in transit.

---

# Module 1 Entity Relationship Diagram

```text
+----------------+
|     roles      |
+----------------+
| role_id (PK)   |
| role_code      |
| role_name      |
| description    |
| is_active      |
| created_at     |
| updated_at     |
+----------------+
        |
        | 1
        |
        |<---------------------+
        |                      |
        |                      | many
+-----------------------------+
|           users             |
+-----------------------------+
| user_id (PK)                |
| username                    |
| password_hash               |
| first_name                  |
| last_name                   |
| email                       |
| phone                       |
| role_id (FK)                |
| employee_number             |
| is_active                   |
| last_login                  |
| failed_login_attempts       |
| password_changed_at         |
| created_at                  |
| updated_at                  |
+-----------------------------+
```

This is a solid enterprise-style security foundation. The next logical module is **Module 2 – Product Catalog**, where we'll create `categories`, `suppliers`, `products`, and `inventory` with full DDL and relationships.
