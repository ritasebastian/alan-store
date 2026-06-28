Great — below is **Module 3 – Purchasing & Inventory Movement**.

Run after **Module 1** and **Module 2**.

```sql
USE alan_store;
```

## 1. purchase_orders

```sql
CREATE TABLE purchase_orders
(
    po_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    po_number VARCHAR(50) NOT NULL,

    supplier_id INT UNSIGNED NOT NULL,

    po_date DATE NOT NULL,
    expected_delivery_date DATE,

    status ENUM('DRAFT','ORDERED','PARTIALLY_RECEIVED','RECEIVED','CANCELLED')
        NOT NULL DEFAULT 'DRAFT',

    subtotal DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    tax_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    shipping_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    total_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,

    created_by BIGINT UNSIGNED NOT NULL,
    notes VARCHAR(500),

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (po_id),

    UNIQUE KEY uk_po_number (po_number),

    INDEX idx_po_supplier (supplier_id),
    INDEX idx_po_status (status),
    INDEX idx_po_date (po_date),

    CONSTRAINT fk_po_supplier
        FOREIGN KEY (supplier_id)
        REFERENCES suppliers(supplier_id),

    CONSTRAINT fk_po_created_by
        FOREIGN KEY (created_by)
        REFERENCES users(user_id)

) ENGINE=InnoDB;
```

## 2. purchase_order_items

```sql
CREATE TABLE purchase_order_items
(
    po_item_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    po_id BIGINT UNSIGNED NOT NULL,
    product_id BIGINT UNSIGNED NOT NULL,

    ordered_quantity INT NOT NULL,
    received_quantity INT NOT NULL DEFAULT 0,

    unit_cost DECIMAL(10,2) NOT NULL,
    tax_rate DECIMAL(5,2) NOT NULL DEFAULT 0.00,

    line_subtotal DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    line_tax DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    line_total DECIMAL(12,2) NOT NULL DEFAULT 0.00,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (po_item_id),

    UNIQUE KEY uk_po_product (po_id, product_id),

    INDEX idx_poi_po (po_id),
    INDEX idx_poi_product (product_id),

    CONSTRAINT fk_poi_po
        FOREIGN KEY (po_id)
        REFERENCES purchase_orders(po_id),

    CONSTRAINT fk_poi_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id),

    CONSTRAINT chk_poi_ordered_qty
        CHECK (ordered_quantity > 0),

    CONSTRAINT chk_poi_received_qty
        CHECK (received_quantity >= 0),

    CONSTRAINT chk_poi_unit_cost
        CHECK (unit_cost >= 0)

) ENGINE=InnoDB;
```

## 3. goods_receipts

```sql
CREATE TABLE goods_receipts
(
    receipt_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
    receipt_number VARCHAR(50) NOT NULL,

    po_id BIGINT UNSIGNED NOT NULL,
    supplier_id INT UNSIGNED NOT NULL,

    received_date DATE NOT NULL,

    received_by BIGINT UNSIGNED NOT NULL,

    status ENUM('DRAFT','POSTED','CANCELLED')
        NOT NULL DEFAULT 'DRAFT',

    notes VARCHAR(500),

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (receipt_id),

    UNIQUE KEY uk_receipt_number (receipt_number),

    INDEX idx_gr_po (po_id),
    INDEX idx_gr_supplier (supplier_id),
    INDEX idx_gr_date (received_date),

    CONSTRAINT fk_gr_po
        FOREIGN KEY (po_id)
        REFERENCES purchase_orders(po_id),

    CONSTRAINT fk_gr_supplier
        FOREIGN KEY (supplier_id)
        REFERENCES suppliers(supplier_id),

    CONSTRAINT fk_gr_received_by
        FOREIGN KEY (received_by)
        REFERENCES users(user_id)

) ENGINE=InnoDB;
```

## 4. goods_receipt_items

```sql
CREATE TABLE goods_receipt_items
(
    receipt_item_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    receipt_id BIGINT UNSIGNED NOT NULL,
    po_item_id BIGINT UNSIGNED NOT NULL,
    product_id BIGINT UNSIGNED NOT NULL,

    received_quantity INT NOT NULL,
    unit_cost DECIMAL(10,2) NOT NULL,

    line_total DECIMAL(12,2) NOT NULL DEFAULT 0.00,

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (receipt_item_id),

    INDEX idx_gri_receipt (receipt_id),
    INDEX idx_gri_product (product_id),
    INDEX idx_gri_po_item (po_item_id),

    CONSTRAINT fk_gri_receipt
        FOREIGN KEY (receipt_id)
        REFERENCES goods_receipts(receipt_id),

    CONSTRAINT fk_gri_po_item
        FOREIGN KEY (po_item_id)
        REFERENCES purchase_order_items(po_item_id),

    CONSTRAINT fk_gri_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id),

    CONSTRAINT chk_gri_qty
        CHECK (received_quantity > 0),

    CONSTRAINT chk_gri_cost
        CHECK (unit_cost >= 0)

) ENGINE=InnoDB;
```

## 5. supplier_invoices

```sql
CREATE TABLE supplier_invoices
(
    invoice_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    invoice_number VARCHAR(50) NOT NULL,
    supplier_id INT UNSIGNED NOT NULL,
    po_id BIGINT UNSIGNED NULL,
    receipt_id BIGINT UNSIGNED NULL,

    invoice_date DATE NOT NULL,
    due_date DATE,

    subtotal DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    tax_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    shipping_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,
    total_amount DECIMAL(12,2) NOT NULL DEFAULT 0.00,

    payment_status ENUM('UNPAID','PARTIAL','PAID','VOID')
        NOT NULL DEFAULT 'UNPAID',

    notes VARCHAR(500),

    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
        ON UPDATE CURRENT_TIMESTAMP,

    PRIMARY KEY (invoice_id),

    UNIQUE KEY uk_supplier_invoice (supplier_id, invoice_number),

    INDEX idx_si_supplier (supplier_id),
    INDEX idx_si_po (po_id),
    INDEX idx_si_receipt (receipt_id),
    INDEX idx_si_status (payment_status),

    CONSTRAINT fk_si_supplier
        FOREIGN KEY (supplier_id)
        REFERENCES suppliers(supplier_id),

    CONSTRAINT fk_si_po
        FOREIGN KEY (po_id)
        REFERENCES purchase_orders(po_id),

    CONSTRAINT fk_si_receipt
        FOREIGN KEY (receipt_id)
        REFERENCES goods_receipts(receipt_id)

) ENGINE=InnoDB;
```

## 6. inventory_transactions

This is very important. It records every stock movement.

```sql
CREATE TABLE inventory_transactions
(
    inventory_transaction_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,

    product_id BIGINT UNSIGNED NOT NULL,

    transaction_type ENUM(
        'PURCHASE_RECEIPT',
        'SALE',
        'RETURN',
        'ADJUSTMENT_IN',
        'ADJUSTMENT_OUT',
        'DAMAGE',
        'TRANSFER_IN',
        'TRANSFER_OUT'
    ) NOT NULL,

    reference_table VARCHAR(50),
    reference_id BIGINT UNSIGNED,

    quantity_change INT NOT NULL,

    quantity_before INT NOT NULL,
    quantity_after INT NOT NULL,

    unit_cost DECIMAL(10,2),
    notes VARCHAR(500),

    created_by BIGINT UNSIGNED NOT NULL,
    created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,

    PRIMARY KEY (inventory_transaction_id),

    INDEX idx_it_product (product_id),
    INDEX idx_it_type (transaction_type),
    INDEX idx_it_reference (reference_table, reference_id),
    INDEX idx_it_created_at (created_at),

    CONSTRAINT fk_it_product
        FOREIGN KEY (product_id)
        REFERENCES products(product_id),

    CONSTRAINT fk_it_created_by
        FOREIGN KEY (created_by)
        REFERENCES users(user_id)

) ENGINE=InnoDB;
```

## Sample purchase order

```sql
INSERT INTO purchase_orders
(
    po_number,
    supplier_id,
    po_date,
    expected_delivery_date,
    status,
    subtotal,
    tax_amount,
    shipping_amount,
    total_amount,
    created_by,
    notes
)
VALUES
(
    'PO-1001',
    1,
    CURRENT_DATE,
    DATE_ADD(CURRENT_DATE, INTERVAL 3 DAY),
    'ORDERED',
    110.00,
    0.00,
    10.00,
    120.00,
    1,
    'Initial Coca-Cola stock order'
);
```

```sql
INSERT INTO purchase_order_items
(
    po_id,
    product_id,
    ordered_quantity,
    unit_cost,
    tax_rate,
    line_subtotal,
    line_tax,
    line_total
)
VALUES
(
    1,
    1,
    100,
    1.10,
    0.00,
    110.00,
    0.00,
    110.00
);
```

## Sample goods receipt

```sql
INSERT INTO goods_receipts
(
    receipt_number,
    po_id,
    supplier_id,
    received_date,
    received_by,
    status,
    notes
)
VALUES
(
    'GR-1001',
    1,
    1,
    CURRENT_DATE,
    1,
    'POSTED',
    'Received full Coca-Cola order'
);
```

```sql
INSERT INTO goods_receipt_items
(
    receipt_id,
    po_item_id,
    product_id,
    received_quantity,
    unit_cost,
    line_total
)
VALUES
(
    1,
    1,
    1,
    100,
    1.10,
    110.00
);
```

## Update inventory after receipt

```sql
UPDATE inventory
SET quantity_on_hand = quantity_on_hand + 100,
    last_restocked_at = CURRENT_TIMESTAMP
WHERE product_id = 1;
```

## Insert inventory transaction

```sql
INSERT INTO inventory_transactions
(
    product_id,
    transaction_type,
    reference_table,
    reference_id,
    quantity_change,
    quantity_before,
    quantity_after,
    unit_cost,
    notes,
    created_by
)
VALUES
(
    1,
    'PURCHASE_RECEIPT',
    'goods_receipts',
    1,
    100,
    100,
    200,
    1.10,
    'Stock received from PO-1001',
    1
);
```

## Update PO received quantity

```sql
UPDATE purchase_order_items
SET received_quantity = received_quantity + 100
WHERE po_item_id = 1;
```

## Update PO status

```sql
UPDATE purchase_orders
SET status = 'RECEIVED'
WHERE po_id = 1;
```

## Useful views

### Purchase order summary

```sql
CREATE VIEW vw_purchase_order_summary AS
SELECT
    po.po_id,
    po.po_number,
    s.supplier_name,
    po.po_date,
    po.expected_delivery_date,
    po.status,
    po.total_amount,
    u.username AS created_by
FROM purchase_orders po
JOIN suppliers s
    ON s.supplier_id = po.supplier_id
JOIN users u
    ON u.user_id = po.created_by;
```

### Purchase order detail

```sql
CREATE VIEW vw_purchase_order_detail AS
SELECT
    po.po_number,
    p.product_code,
    p.product_name,
    poi.ordered_quantity,
    poi.received_quantity,
    poi.unit_cost,
    poi.line_total,
    po.status
FROM purchase_order_items poi
JOIN purchase_orders po
    ON po.po_id = poi.po_id
JOIN products p
    ON p.product_id = poi.product_id;
```

### Inventory movement history

```sql
CREATE VIEW vw_inventory_movement_history AS
SELECT
    it.inventory_transaction_id,
    p.product_code,
    p.product_name,
    it.transaction_type,
    it.quantity_change,
    it.quantity_before,
    it.quantity_after,
    it.reference_table,
    it.reference_id,
    u.username AS created_by,
    it.created_at
FROM inventory_transactions it
JOIN products p
    ON p.product_id = it.product_id
JOIN users u
    ON u.user_id = it.created_by;
```

## Test queries

```sql
SELECT * FROM vw_purchase_order_summary;
SELECT * FROM vw_purchase_order_detail;
SELECT * FROM vw_inventory_movement_history;
```

Next module should be **Module 4 – Sales / POS**, including `customers`, `sales`, `sale_items`, and `payments`.
