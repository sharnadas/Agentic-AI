**AI ASSIGNED Database Design & Testing**

Tools
  - mysql, postgresql
  - vs code
  -ERD Evaluate (Data Grip/PhpStrom)

  1.Software Development Approach
    - Front End First
    -Back ENd First


Backend First Workflow
-Database Design
-API Development
-Postman Testing
-Deployment Strategy


Database Design & Testing (Step by Step)
Application Features & Requirement Listing
Data Flow Diagram (DFD)
User Journey & Technical Flow
Database Schema Planning
ERD Diagram & Relationship
SQL DDL (Table Creation)
Test Data Preparation (DQL)
Query Execution & Testing
Table, Key & Relationship Evaluation

**Application Features & Requirement Listing**
 1.Authetication & Account Access (common requirement)
   -User login 
   - user registration for new tenants
   - forgot password with otp verfication and password reset
   - logout 

   **Payment**
    -SSL Commerce payment sucess, failure and cancel handling
    -Email Notifications


    # 🗄️ Database Design — Developer-এর সম্পূর্ণ Flow
### যেকোনো সাইটের জন্য (E-Commerce উদাহরণ সহ)

> **একজন Developer হিসেবে Database Design শুরু করার আগে থেকে শেষ পর্যন্ত — ধাপে ধাপে।**

---

## 🔁 Big Picture — পুরো Flow এক নজরে

```
STEP 1            STEP 2             STEP 3            STEP 4
Requirements  →  Entity চিহ্নিত  →  ER Diagram  →  Normalization
(কী লাগবে?)      (কীসের Data?)      (সম্পর্ক?)       (ভুল ঠিক করা)
     ↓
STEP 5            STEP 6             STEP 7            STEP 8
SQL Schema   →   Index দেওয়া   →   Testing     →   Deploy + Monitor
(Table তৈরি)     (Fast করা)         (যাচাই করা)      (চালু করা)
```

---

## STEP 1 — Requirements বোঝা (সবার আগে এটা)

> কোড করার আগে **কাগজে বা Notion-এ** এই প্রশ্নগুলোর উত্তর লিখে ফেলো।

### যে প্রশ্নগুলো করতে হবে নিজেকে:

```
✅ আমার সাইটে কে কে আছে?
   → Customer, Admin, Seller, Delivery Man?

✅ তারা কী কী করবে?
   → Product দেখবে, Order দেবে, Payment করবে?

✅ কী কী Data store করতে হবে?
   → User info, Product, Order, Payment, Review?

✅ কতজন User হতে পারে?
   → ১০০ জন? ১ লাখ? ১০ লাখ?

✅ কোন Data বেশি Read হবে, কোনটা বেশি Write হবে?
   → Product list = বেশি Read | Order place = Write
```

### E-Commerce সাইটের Requirements উদাহরণ:

| কে করবে | কী করবে |
|---------|---------|
| Customer | Register, Login, Product browse, Cart, Order, Payment, Review দেওয়া |
| Admin | Product add/edit, Order manage, User manage, Report দেখা |
| System | Stock কমানো, Email পাঠানো, Recommendation |

---

## STEP 2 — Entity চিহ্নিত করা

> Requirements পড়ে **Noun** (বিশেষ্য) গুলো বের করো — এগুলোই তোমার Table হবে।

### কীভাবে করবে:

```
Requirements থেকে Noun বের করো:
"একজন Customer একটি Product Cart-এ রেখে Order দেয়
 এবং Payment করে। পরে Review লেখে।"

Nouns = Customer, Product, Cart, Order, Payment, Review
              ↓
এগুলোই হবে তোমার Tables!
```

### E-Commerce-এর সব Entity:

```
Primary Entities (মূল টেবিল):
├── users           → সব ধরনের ব্যবহারকারী
├── products        → পণ্য
├── categories      → পণ্যের ক্যাটাগরি
├── orders          → অর্ডার
├── order_items     → অর্ডারের প্রতিটি পণ্য
├── payments        → পেমেন্ট তথ্য
├── addresses       → ঠিকানা
├── reviews         → পণ্যের রিভিউ
└── carts           → Shopping Cart

Supporting Entities (সহায়ক টেবিল):
├── product_images  → পণ্যের ছবি
├── coupons         → ছাড়ের কুপন
├── wishlists       → Wishlist
└── notifications   → নোটিফিকেশন
```

---

## STEP 3 — Relationship বোঝা (Entity-র মধ্যে সম্পর্ক)

> একটি Entity আরেকটির সাথে কীভাবে সম্পর্কিত — এটা বোঝা সবচেয়ে গুরুত্বপূর্ণ।

### ৩ ধরনের Relationship:

```
1️⃣  One-to-One  (1:1)
    একজন User-এর একটিই Profile
    User ──── Profile

2️⃣  One-to-Many  (1:N)
    একজন User অনেক Order দিতে পারে
    User ──< Orders

3️⃣  Many-to-Many  (M:N)
    একটি Order-এ অনেক Product
    একটি Product অনেক Order-এ থাকতে পারে
    Orders >──< Products
    (মাঝে একটি Junction Table লাগে: order_items)
```

### E-Commerce Relationship Map:

```
users ──────────────────< orders
  │                          │
  │                          ├──< order_items >──── products
  │                          │                          │
  │                    payments                   categories
  │                                                    │
  ├──< addresses                               product_images
  │
  ├──< reviews ──────────── products
  │
  └──── carts ──< cart_items >──── products
```

---

## STEP 4 — ER Diagram আঁকা

> Relationship বোঝার পরে Diagram আঁকো। (Draw.io, dbdiagram.io, বা কাগজে)

### dbdiagram.io তে লেখার Format:

```
Table users {
  id         uuid     [pk]
  email      varchar  [unique, not null]
  full_name  varchar  [not null]
  role       varchar  [note: 'customer, admin, seller']
  created_at timestamp
}

Table products {
  id          uuid    [pk]
  name        varchar [not null]
  price       decimal [not null]
  stock       integer [default: 0]
  category_id uuid    [ref: > categories.id]
  created_at  timestamp
}

Table orders {
  id         uuid    [pk]
  user_id    uuid    [ref: > users.id]
  status     varchar [note: 'pending, confirmed, shipped, delivered']
  total      decimal
  created_at timestamp
}

Table order_items {
  id         uuid    [pk]
  order_id   uuid    [ref: > orders.id]
  product_id uuid    [ref: > products.id]
  quantity   integer
  price      decimal  [note: 'সেই সময়ের price ধরে রাখা হয়']
}
```

---

## STEP 5 — Normalization (Table সঠিক করা)

> Data যেন duplicate না হয় এবং consistency থাকে — এই ৩টি Rule follow করো।

### 3 টি Simple Rule:

```
┌─────────────────────────────────────────────────────────┐
│  1NF — প্রতিটি Column-এ একটিই Value থাকবে             │
│         ❌ phone: "01711, 01811"                        │
│         ✅ আলাদা Table: user_phones                     │
├─────────────────────────────────────────────────────────┤
│  2NF — Primary Key-এর উপর সম্পূর্ণ Dependent হতে হবে  │
│         ❌ order_items-এ product_name রাখা              │
│         ✅ product_name শুধু products Table-এ থাকবে    │
├─────────────────────────────────────────────────────────┤
│  3NF — Non-key Column অন্য Non-key-এর উপর Dependent   │
│         না হওয়া                                         │
│         ❌ orders-এ city এবং zip_code দুটোই রাখা        │
│         ✅ addresses Table-এ রাখো, orders-এ শুধু FK     │
└─────────────────────────────────────────────────────────┘
```

### Common Mistakes ও Fix:

```sql
-- ❌ ভুল: orders Table-এ customer_name রাখা
orders (id, customer_name, customer_email, product_name, total)

-- ✅ সঠিক: Foreign Key দিয়ে Reference করা
users    (id, full_name, email)
orders   (id, user_id→users.id, total)
products (id, name, price)
order_items (id, order_id→orders.id, product_id→products.id, qty, price)
```

---

## STEP 6 — SQL Schema লেখা (Actual Table তৈরি)

> এখন Diagram-কে Real SQL-এ রূপান্তর করো।

### E-Commerce সম্পূর্ণ Schema:

```sql
-- =============================================
-- DATABASE তৈরি
-- =============================================
CREATE DATABASE ecommerce_db;
\c ecommerce_db;

-- UUID Extension (PostgreSQL)
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";


-- =============================================
-- 1. USERS TABLE
-- =============================================
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    full_name   VARCHAR(255)    NOT NULL,
    email       VARCHAR(255)    UNIQUE NOT NULL,
    password    VARCHAR(255)    NOT NULL,           -- hashed password
    phone       VARCHAR(20),
    role        VARCHAR(20)     NOT NULL DEFAULT 'customer'
                    CHECK (role IN ('customer', 'admin', 'seller')),
    is_active   BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);


-- =============================================
-- 2. ADDRESSES TABLE
-- =============================================
CREATE TABLE addresses (
    id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id      UUID         NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    label        VARCHAR(50)  DEFAULT 'home',       -- 'home', 'office'
    full_address TEXT         NOT NULL,
    city         VARCHAR(100),
    district     VARCHAR(100),
    postal_code  VARCHAR(20),
    is_default   BOOLEAN      DEFAULT FALSE,
    created_at   TIMESTAMPTZ  NOT NULL DEFAULT NOW()
);


-- =============================================
-- 3. CATEGORIES TABLE (Self-referencing tree)
-- =============================================
CREATE TABLE categories (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name        VARCHAR(200)    NOT NULL,
    slug        VARCHAR(200)    UNIQUE NOT NULL,
    parent_id   UUID            REFERENCES categories(id),  -- Sub-category
    image_url   TEXT,
    is_active   BOOLEAN         NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW()
);

-- উদাহরণ:
-- Electronics (parent_id = NULL)
--   └── Mobile Phones (parent_id = Electronics.id)
--         └── Smartphones (parent_id = Mobile Phones.id)


-- =============================================
-- 4. PRODUCTS TABLE
-- =============================================
CREATE TABLE products (
    id           UUID          PRIMARY KEY DEFAULT uuid_generate_v4(),
    name         VARCHAR(500)  NOT NULL,
    slug         VARCHAR(500)  UNIQUE NOT NULL,
    description  TEXT,
    price        NUMERIC(12,2) NOT NULL CHECK (price >= 0),
    sale_price   NUMERIC(12,2) CHECK (sale_price >= 0),
    stock        INTEGER       NOT NULL DEFAULT 0 CHECK (stock >= 0),
    sku          VARCHAR(100)  UNIQUE,
    category_id  UUID          REFERENCES categories(id),
    seller_id    UUID          REFERENCES users(id),
    is_active    BOOLEAN       NOT NULL DEFAULT TRUE,
    created_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at   TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);


-- =============================================
-- 5. PRODUCT IMAGES TABLE
-- =============================================
CREATE TABLE product_images (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    product_id  UUID        NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    image_url   TEXT        NOT NULL,
    is_primary  BOOLEAN     DEFAULT FALSE,           -- মূল/প্রথম ছবি
    sort_order  INTEGER     DEFAULT 0,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);


-- =============================================
-- 6. CARTS TABLE
-- =============================================
CREATE TABLE carts (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID        UNIQUE NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE cart_items (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    cart_id     UUID        NOT NULL REFERENCES carts(id) ON DELETE CASCADE,
    product_id  UUID        NOT NULL REFERENCES products(id),
    quantity    INTEGER     NOT NULL DEFAULT 1 CHECK (quantity > 0),
    added_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (cart_id, product_id)                    -- একই product দুইবার না
);


-- =============================================
-- 7. ORDERS TABLE
-- =============================================
CREATE TABLE orders (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id         UUID          NOT NULL REFERENCES users(id),
    address_id      UUID          REFERENCES addresses(id),
    status          VARCHAR(30)   NOT NULL DEFAULT 'pending'
                        CHECK (status IN (
                            'pending', 'confirmed', 'processing',
                            'shipped', 'delivered', 'cancelled', 'refunded'
                        )),
    subtotal        NUMERIC(14,2) NOT NULL,
    discount_amount NUMERIC(14,2) DEFAULT 0,
    delivery_charge NUMERIC(10,2) DEFAULT 0,
    total_amount    NUMERIC(14,2) NOT NULL,
    coupon_code     VARCHAR(50),
    notes           TEXT,
    placed_at       TIMESTAMPTZ   NOT NULL DEFAULT NOW(),
    updated_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);


-- =============================================
-- 8. ORDER ITEMS TABLE (Orders + Products junction)
-- =============================================
CREATE TABLE order_items (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_id    UUID          NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    product_id  UUID          NOT NULL REFERENCES products(id),
    quantity    INTEGER       NOT NULL CHECK (quantity > 0),
    unit_price  NUMERIC(12,2) NOT NULL,              -- Order সময়ের price (Fixed!)
    total_price NUMERIC(12,2) NOT NULL               -- quantity × unit_price
                    GENERATED ALWAYS AS (quantity * unit_price) STORED
);


-- =============================================
-- 9. PAYMENTS TABLE
-- =============================================
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    order_id        UUID          UNIQUE NOT NULL REFERENCES orders(id),
    amount          NUMERIC(14,2) NOT NULL,
    method          VARCHAR(50)   NOT NULL
                        CHECK (method IN (
                            'bkash', 'nagad', 'rocket',
                            'card', 'bank_transfer', 'cash_on_delivery'
                        )),
    status          VARCHAR(20)   NOT NULL DEFAULT 'pending'
                        CHECK (status IN (
                            'pending', 'processing', 'completed', 'failed', 'refunded'
                        )),
    transaction_id  VARCHAR(200)  UNIQUE,            -- Payment gateway-এর ID
    gateway_response JSONB,                          -- Gateway-এর পুরো Response
    paid_at         TIMESTAMPTZ,
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);


-- =============================================
-- 10. REVIEWS TABLE
-- =============================================
CREATE TABLE reviews (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID        NOT NULL REFERENCES users(id),
    product_id  UUID        NOT NULL REFERENCES products(id),
    order_id    UUID        REFERENCES orders(id),  -- Verified purchase check
    rating      SMALLINT    NOT NULL CHECK (rating BETWEEN 1 AND 5),
    title       VARCHAR(200),
    body        TEXT,
    is_approved BOOLEAN     DEFAULT FALSE,
    created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, product_id)                    -- একজন একটি পণ্যে একটিই Review
);


-- =============================================
-- 11. COUPONS TABLE
-- =============================================
CREATE TABLE coupons (
    id              UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    code            VARCHAR(50)   UNIQUE NOT NULL,
    type            VARCHAR(20)   NOT NULL
                        CHECK (type IN ('percentage', 'fixed')),
    discount_value  NUMERIC(10,2) NOT NULL CHECK (discount_value > 0),
    min_order_amount NUMERIC(12,2) DEFAULT 0,
    max_uses        INTEGER,
    used_count      INTEGER       DEFAULT 0,
    starts_at       TIMESTAMPTZ,
    expires_at      TIMESTAMPTZ,
    is_active       BOOLEAN       DEFAULT TRUE,
    created_at      TIMESTAMPTZ   NOT NULL DEFAULT NOW()
);


-- =============================================
-- 12. WISHLISTS TABLE
-- =============================================
CREATE TABLE wishlists (
    id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id     UUID        NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    product_id  UUID        NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    added_at    TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    UNIQUE (user_id, product_id)
);
```

---

## STEP 7 — Index দেওয়া (Query Fast করা)

> যেসব Column দিয়ে বেশি Search বা Filter হয় — সেগুলোতে Index দাও।

```sql
-- =============================================
-- USERS
-- =============================================
CREATE INDEX idx_users_email    ON users(email);
CREATE INDEX idx_users_role     ON users(role) WHERE is_active = TRUE;

-- =============================================
-- PRODUCTS — সবচেয়ে বেশি Query হওয়া Table
-- =============================================
CREATE INDEX idx_products_category  ON products(category_id);
CREATE INDEX idx_products_seller    ON products(seller_id);
CREATE INDEX idx_products_price     ON products(price);
CREATE INDEX idx_products_slug      ON products(slug);
-- Active products-এর জন্য Partial Index (দ্রুত)
CREATE INDEX idx_products_active    ON products(category_id, price)
    WHERE is_active = TRUE;

-- =============================================
-- ORDERS — User-এর order history
-- =============================================
CREATE INDEX idx_orders_user_id     ON orders(user_id);
CREATE INDEX idx_orders_status      ON orders(status);
CREATE INDEX idx_orders_placed_at   ON orders(placed_at DESC);
-- Composite: user-এর specific status-এর order খোঁজা
CREATE INDEX idx_orders_user_status ON orders(user_id, status);

-- =============================================
-- REVIEWS — Product rating দেখানো
-- =============================================
CREATE INDEX idx_reviews_product    ON reviews(product_id)
    WHERE is_approved = TRUE;

-- =============================================
-- Full-text Search (Product search bar)
-- =============================================
CREATE INDEX idx_products_search
    ON products
    USING gin(to_tsvector('english', name || ' ' || COALESCE(description, '')));
```

---

## STEP 8 — Testing (Database যাচাই করা)

> Table তৈরির পরে এই Checklist ধরে Test করো।

### ৮.১ — Manual Test (pgAdmin বা psql দিয়ে)

```sql
-- ✅ TEST 1: User তৈরি হয় কিনা
INSERT INTO users (full_name, email, password, role)
VALUES ('Rahim Uddin', 'rahim@example.com', 'hashed_pass_here', 'customer');

-- ✅ TEST 2: Duplicate email reject হয় কিনা
INSERT INTO users (full_name, email, password)
VALUES ('Another', 'rahim@example.com', 'pass');
-- ফলাফল: ERROR — duplicate key value violates unique constraint ✅

-- ✅ TEST 3: Invalid role reject হয় কিনা
INSERT INTO users (full_name, email, password, role)
VALUES ('Test', 'test2@test.com', 'pass', 'superuser');
-- ফলাফল: ERROR — violates check constraint ✅

-- ✅ TEST 4: Order দেওয়া
INSERT INTO orders (user_id, status, subtotal, total_amount)
VALUES (
    (SELECT id FROM users WHERE email = 'rahim@example.com'),
    'pending', 1500.00, 1600.00
);

-- ✅ TEST 5: Order Item যোগ করা
INSERT INTO order_items (order_id, product_id, quantity, unit_price)
VALUES (
    (SELECT id FROM orders LIMIT 1),
    (SELECT id FROM products LIMIT 1),
    2, 750.00
);

-- ✅ TEST 6: Negative stock reject হয় কিনা
INSERT INTO products (name, slug, price, stock)
VALUES ('Test Product', 'test-product', 100, -5);
-- ফলাফল: ERROR — check constraint ✅

-- ✅ TEST 7: FK Violation — অবৈধ user_id দিয়ে order দেওয়া
INSERT INTO orders (user_id, subtotal, total_amount)
VALUES ('00000000-0000-0000-0000-000000000000', 100, 100);
-- ফলাফল: ERROR — foreign key violation ✅
```

### ৮.২ — Query Performance Test

```sql
-- Query কত সময় নিচ্ছে দেখো
EXPLAIN ANALYZE
SELECT p.id, p.name, p.price
FROM products p
WHERE p.category_id = 'some-uuid'
  AND p.is_active = TRUE
ORDER BY p.price ASC
LIMIT 20;

-- ভালো ফলাফল:
-- "Index Scan using idx_products_active ..." ✅
-- Execution Time: < 5ms ✅

-- খারাপ ফলাফল:
-- "Seq Scan on products ..." ❌ (Index নেই বা ভুল Index)
```

### ৮.৩ — Data Integrity Checklist

```sql
-- ১. Orphan records নেই তো? (Parent ছাড়া Child)
SELECT COUNT(*) FROM order_items oi
LEFT JOIN orders o ON o.id = oi.order_id
WHERE o.id IS NULL;
-- ফলাফল: 0 হওয়া উচিত ✅

-- ২. Negative amount নেই তো?
SELECT COUNT(*) FROM orders WHERE total_amount < 0;
-- ফলাফল: 0 ✅

-- ৩. Stock কি ঠিক আছে?
SELECT COUNT(*) FROM products WHERE stock < 0;
-- ফলাফল: 0 ✅

-- ৪. প্রতিটি Order-এর কি item আছে?
SELECT o.id FROM orders o
LEFT JOIN order_items oi ON oi.order_id = o.id
WHERE oi.id IS NULL;
-- ফলাফল: Empty ✅

-- ৫. Payment ও Order amount কি match করে?
SELECT o.id, o.total_amount, p.amount
FROM orders o
JOIN payments p ON p.order_id = o.id
WHERE o.total_amount != p.amount;
-- ফলাফল: Empty ✅
```

---

## STEP 9 — Common Useful Queries (Real-world)

> এই queries গুলো সবসময় কাজে লাগে।

```sql
-- =============================================
-- Dashboard Statistics
-- =============================================

-- আজকের total order ও revenue
SELECT
    COUNT(*)                    AS total_orders,
    SUM(total_amount)           AS total_revenue,
    AVG(total_amount)           AS avg_order_value
FROM orders
WHERE placed_at::DATE = CURRENT_DATE;

-- Top 5 বিক্রি হওয়া Product
SELECT
    p.name,
    SUM(oi.quantity)   AS total_sold,
    SUM(oi.total_price) AS total_revenue
FROM order_items oi
JOIN products p ON p.id = oi.product_id
JOIN orders o ON o.id = oi.order_id
WHERE o.status = 'delivered'
GROUP BY p.id, p.name
ORDER BY total_sold DESC
LIMIT 5;

-- প্রতিটি Category-তে কতটি Product আছে
SELECT
    c.name AS category,
    COUNT(p.id) AS product_count,
    AVG(p.price) AS avg_price
FROM categories c
LEFT JOIN products p ON p.category_id = c.id AND p.is_active = TRUE
GROUP BY c.id, c.name
ORDER BY product_count DESC;

-- =============================================
-- Customer Order History
-- =============================================
SELECT
    o.id,
    o.status,
    o.total_amount,
    o.placed_at,
    COUNT(oi.id) AS item_count
FROM orders o
JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = 'customer-uuid-here'
GROUP BY o.id
ORDER BY o.placed_at DESC;

-- =============================================
-- Product Search (Full-text)
-- =============================================
SELECT
    id, name, price, stock,
    ts_rank(
        to_tsvector('english', name || ' ' || COALESCE(description, '')),
        plainto_tsquery('english', 'samsung mobile phone')
    ) AS rank
FROM products
WHERE
    is_active = TRUE AND
    to_tsvector('english', name || ' ' || COALESCE(description, ''))
    @@ plainto_tsquery('english', 'samsung mobile phone')
ORDER BY rank DESC
LIMIT 10;

-- =============================================
-- Automatic updated_at (Trigger)
-- =============================================
CREATE OR REPLACE FUNCTION update_timestamp()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- প্রতিটি Table-এ trigger লাগাও
CREATE TRIGGER trg_users_updated
    BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trg_products_updated
    BEFORE UPDATE ON products
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();

CREATE TRIGGER trg_orders_updated
    BEFORE UPDATE ON orders
    FOR EACH ROW EXECUTE FUNCTION update_timestamp();
```

---

## STEP 10 — Final Checklist (Deploy-এর আগে)

```
Schema Design
──────────────
☐ প্রতিটি Table-এ Primary Key (UUID বা SERIAL) আছে
☐ Foreign Keys সঠিকভাবে দেওয়া হয়েছে
☐ NOT NULL দেওয়া হয়েছে যেখানে দরকার
☐ CHECK constraints দেওয়া হয়েছে (role, status, price >= 0)
☐ UNIQUE constraint দেওয়া হয়েছে (email, sku, slug)
☐ Timestamp column আছে (created_at, updated_at)
☐ Sensitive data (password) কখনো plain text নেই

Indexes
──────────────
☐ বেশি Search হওয়া column-এ Index দেওয়া হয়েছে
☐ Foreign Key column-গুলোতে Index আছে
☐ EXPLAIN ANALYZE দিয়ে Slow query নেই

Testing
──────────────
☐ INSERT, UPDATE, DELETE সব কাজ করে
☐ Constraint violation সঠিক error দেয়
☐ FK violation reject হয়
☐ Orphan record নেই
☐ Negative value reject হয়

Security
──────────────
☐ আলাদা Database User তৈরি করা হয়েছে (root দিয়ে না)
☐ Password hashed (bcrypt/argon2)
☐ Database SSL enabled
☐ .env file-এ credentials রাখা (.gitignore-এ দেওয়া)

Backup
──────────────
☐ Auto backup configured
☐ Restore test করা হয়েছে
☐ Production আলাদা, Development আলাদা database
```

---

## 📌 সংক্ষিপ্ত Rule of Thumb

```
১. Requirements না বুঝে কোড করা শুরু করো না
২. প্রথমে কাগজে/Notion-এ Diagram আঁকো
৩. Noun = Table, Verb = Relationship
৪. Data duplicate করো না — FK use করো
৫. price/amount সবসময় NUMERIC — কখনো FLOAT না
৬. Password কখনো plain text রাখবে না
৭. created_at, updated_at সবসময় রাখো
৮. Deploy-এর আগে EXPLAIN ANALYZE দিয়ে check করো
```

---

*📝 Tools: PostgreSQL · dbdiagram.io · pgAdmin · Draw.io*
*🔗 Practice Site: https://dbdiagram.io — এখানে Table লিখে Diagram দেখতে পারবে*


