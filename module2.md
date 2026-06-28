## Module 2 – Product Catalog

Creates:

```text
categories
suppliers
products
inventory
```

Run this after **Module 1**.

```sql
USE alan_store;
```

## 1. categories

```sql
CREATE TABLE categories
(
    category_id INT UNSIGNED NOT NULL AUTO_INCREMENT,

    category_code VARCHAR(30) NOT NULL,
    category_name VARCHAR(100) NOT NULL,
    description VARCHAR(255),

    parent_category_id INT UNSIGNED NULL,

    is_active TINYINT(1) NOT NULL DEFAULT 1,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (category_id),

    UNIQUE KEY uk_categories_code (category_code),
    UNIQUE KEY uk_categories_name (category_name),

    CONSTRAINT fk_categories_parent
        FOREIGN KEY (parent_category_id)
        REFERENCES categories(category_id)

) ENGINE=InnoDB;
```

## 2. suppliers

```sql
CREATE TABLE suppliers
(
    supplier_id INT UNSIGNED NOT NULL AUTO_INCREMENT,

    supplier_code VARCHAR(30) NOT NULL,
    supplier_name VARCHAR(150) NOT NULL,
    contact_name VARCHAR(100),
    phone VARCHAR(30),
    email VARCHAR(150),
    address_line1 VARCHAR(255),
    address_line2 VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    postal_code VARCHAR(20),
    country VARCHAR(100) DEFAULT 'USA',

    is_active TINYINT(1) NOT NULL DEFAULT 1,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (supplier_id),

    UNIQUE KEY uk_suppliers_code (supplier_code),
    INDEX idx_suppliers_name (supplier_name),
    INDEX idx_suppliers_active (is_active)

) ENGINE=InnoDB;
```

## 3. products

```sql
CREATE TABLE products
(
    product_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    product_code VARCHAR(50) NOT NULL,
    barcode VARCHAR(100),
    sku VARCHAR(100),

    product_name VARCHAR(200) NOT NULL,
    description VARCHAR(500),

    category_id INT UNSIGNED NOT NULL,
    supplier_id INT UNSIGNED NULL,

    unit_of_measure VARCHAR(20) NOT NULL DEFAULT 'EA',

    cost_price DECIMAL(10,2) NOT NULL DEFAULT 0.00,
    selling_price DECIMAL(10,2) NOT NULL DEFAULT 0.00,

    tax_rate DECIMAL(5,2) NOT NULL DEFAULT 0.00,

    is_taxable TINYINT(1) NOT NULL DEFAULT 1,
    is_active TINYINT(1) NOT NULL DEFAULT 1,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (product_id),

    UNIQUE KEY uk_products_code (product_code),
    UNIQUE KEY uk_products_barcode (barcode),
    UNIQUE KEY uk_products_sku (sku),

    INDEX idx_products_name (product_name),
    INDEX idx_products_category (category_id),
    INDEX idx_products_supplier (supplier_id),
    INDEX idx_products_active (is_active),

    CONSTRAINT fk_products_category
        FOREIGN KEY (category_id)
        REFERENCES categories(category_id),

    CONSTRAINT fk_products_supplier
        FOREIGN KEY (supplier_id)
        REFERENCES suppliers(supplier_id),

    CONSTRAINT chk_products_cost_price
        CHECK (cost_price >= 0),

    CONSTRAINT chk_products_selling_price
        CHECK (selling_price >= 0)

) ENGINE=InnoDB;
```

## 4. inventory

```sql
CREATE TABLE inventory
(
    inventory_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    product_id BIGINT UNSIGNED NOT NULL,

    quantity_on_hand INT NOT NULL DEFAULT 0,
    minimum_stock_level INT NOT NULL DEFAULT 0,
    maximum_stock_level INT NOT NULL DEFAULT 0,

    reorder_quantity INT NOT NULL DEFAULT 0,

    shelf_location VARCHAR(100),

    last_restocked_at TIMESTAMP NULL,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (inventory_id),

    UNIQUE KEY uk_inventory_product (product_id),

    INDEX idx_inventory_low_stock (quantity_on_hand, minimum_stock_level),

    CONSTRAINT fk_inventory_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id),

    CONSTRAINT chk_inventory_quantity
        CHECK (quantity_on_hand >= 0)

) ENGINE=InnoDB;
```

## Seed data

```sql
INSERT INTO categories
(category_code, category_name, description)
VALUES
('DRINKS', 'Drinks', 'Soft drinks, water, juice'),
('SNACKS', 'Snacks', 'Chips, crackers, cookies'),
('DAIRY', 'Dairy', 'Milk, cheese, yogurt'),
('CANDY', 'Candy', 'Chocolate and candy'),
('FROZEN', 'Frozen Food', 'Frozen meals and ice cream'),
('HOUSEHOLD', 'Household', 'Basic household items');
```

```sql
INSERT INTO suppliers
(supplier_code, supplier_name, contact_name, phone, email, city, state, country)
VALUES
('SUP001', 'Coca-Cola Distributor', 'Mike Smith', '4085552001', 'orders@coke-example.com', 'San Jose', 'CA', 'USA'),
('SUP002', 'Snack Wholesale Inc', 'Lisa Brown', '4085552002', 'sales@snack-example.com', 'Fremont', 'CA', 'USA'),
('SUP003', 'Local Dairy Supply', 'David Lee', '4085552003', 'orders@dairy-example.com', 'Sunnyvale', 'CA', 'USA');
```

```sql
INSERT INTO products
(product_code, barcode, sku, product_name, category_id, supplier_id, cost_price, selling_price, tax_rate, is_taxable)
VALUES
('P1001', '049000000001', 'COKE-20OZ', 'Coca-Cola 20 oz', 1, 1, 1.10, 2.49, 8.75, 1),
('P1002', '049000000002', 'WATER-16OZ', 'Bottled Water 16 oz', 1, 1, 0.35, 1.49, 0.00, 0),
('P2001', '028400000001', 'CHIPS-LAYS', 'Lays Classic Chips', 2, 2, 0.90, 2.99, 8.75, 1),
('P3001', '070000000001', 'MILK-1GAL', 'Whole Milk 1 Gallon', 3, 3, 3.10, 5.49, 0.00, 0);
```

```sql
INSERT INTO inventory
(product_id, quantity_on_hand, minimum_stock_level, maximum_stock_level, reorder_quantity, shelf_location)
VALUES
(1, 100, 20, 200, 50, 'Aisle 1 - Cooler'),
(2, 150, 30, 300, 75, 'Aisle 1'),
(3, 80, 15, 150, 40, 'Aisle 2'),
(4, 25, 10, 60, 20, 'Cooler Section');
```

## Useful views

### Active products

```sql
CREATE VIEW vw_active_products AS
SELECT
    p.product_id,
    p.product_code,
    p.barcode,
    p.product_name,
    c.category_name,
    s.supplier_name,
    p.cost_price,
    p.selling_price,
    p.tax_rate,
    p.is_taxable,
    p.is_active
FROM products p
JOIN categories c
    ON c.category_id = p.category_id
LEFT JOIN suppliers s
    ON s.supplier_id = p.supplier_id
WHERE p.is_active = 1;
```

### Low stock products

```sql
CREATE VIEW vw_low_stock_products AS
SELECT
    p.product_id,
    p.product_code,
    p.product_name,
    i.quantity_on_hand,
    i.minimum_stock_level,
    i.reorder_quantity,
    i.shelf_location
FROM inventory i
JOIN products p
    ON p.product_id = i.product_id
WHERE i.quantity_on_hand <= i.minimum_stock_level
AND p.is_active = 1;
```

## Test queries

```sql
SELECT * FROM vw_active_products;
```

```sql
SELECT * FROM vw_low_stock_products;
```

Next: **Module 3 – Purchasing** with `purchase_orders` and `purchase_order_items`.
