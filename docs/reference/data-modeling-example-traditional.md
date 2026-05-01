# Example - Building a Traditional Data Model

**Source:** [Practical Data Modeling - Substack](https://practicaldatamodeling.substack.com/p/example-building-a-traditional-data)

**Author:** Joe Reis

**Description:** Using the levels to build a traditional conceptual, logical, and physical data model

---

## Introduction

This example demonstrates building a traditional data model. Unlike many textbook examples that assume greenfield development, this reflects reality: most organizations have existing data systems. Data modeling is often an act of understanding what already exists (reverse engineering) rather than starting from scratch (forward engineering).

Whether forward or reverse engineering, the conceptual, logical, and physical layers of data modeling apply equally.

## Conceptual Data Model

Conceptual modeling involves collaborating with stakeholders to understand their world and create a high-level data model.

### Example Interview

**Interview with Dana, Head of E-commerce Operations:**

**Me:** Dana, to get us started, I'd like to understand how you think about the core parts of e-commerce operations. Who or what are the most important things you deal with?

**Dana:** Sure. Our order workflow is obviously critical. We have customers, of course. They place orders, which contain one or more products. We also track payments for those orders.

**Me:** Great. So just to repeat back: we're working with customers, orders, products, and payments. How are those related?

**Dana:** A customer can place many orders. Each order usually includes multiple products. And every order has at least one payment—most often a single credit card transaction, but sometimes customers split payments.

### Conceptual Model Summary

**Entities:**
- Customer
- Order
- Product
- Payment

**Relationships:**
- Customer places an Order
- Order contains Product(s)
- Order has Payment(s)
- Customer makes a Payment

### Key Insights

**The Importance of Semantics:** During the interview, Dana mentions "customer." But what is a customer? Someone who's ever purchased? Someone who purchased in the last 90 days? The same term can mean different things to different departments (e-commerce operations vs. marketing vs. logistics). Aligning on definitions is as important as drawing the model.

## Logical Data Model

The logical model expands on the conceptual model by adding attributes, keys, and cardinalities in a technology-agnostic way.

### Example Interview with Mike (Senior Backend Engineer)

**You:** Mike, let's move one layer down. I want to take these concepts and start adding more structure. Can you help me understand what attributes each of these entities typically has?

**Mike:** Sure. The customers table has customer_id, first_name, last_name, email, and created_at.

**You:** So, customer_id would be the primary key here?

**Mike:** Yes, it's an integer. All primary keys are integers in the database.

**You:** Great. For Orders?

**Mike:** The Orders table has order_id, customer_id, order_date, and status.

**You:** And how are products stored?

**Mike:** Products are in the Products table: product_id, name, sku, price, and category. There's also an OrderItems table with order_id and product_id, plus a quantity associated with an order.

**You:** Perfect. So that's our join table for the many-to-many relationship between Orders and Products?

**Mike:** Exactly.

**You:** What about Payments?

**Mike:** That's a separate Payments table. It includes payment_id, order_id, customer_id, amount, payment_method, and payment_date.

### Entities and Attributes

- **Customer** - customer_id, first_name, last_name, email, created_at
- **Order** - order_id, customer_id, order_date, status
- **Product** - product_id, name, sku, price, category
- **OrderItems** - order_id, product_id, quantity
- **Payment** - payment_id, order_id, amount, payment_method, payment_date

### Relationships with Keys

```
[Customer] (customer_id PK) --- (places) ---> [Order] (order_id, customer_id FK)

[Order] (order_id PK) --- (contains) ---> [OrderItems] (order_id FK, product_id FK, Quantity)

[OrderItems] (order_id FK, product_id FK, Quantity) --- (contains) ---> [Product] (product_id PK)

[Order] (order_id PK) --- (has) ---> [Payment](order_id FK)

[Customer] (customer_id PK)  --- (makes) ---> [Payment] (customer_id FK)
```

## Physical Data Model

The physical model brings the logical model into reality with specific implementation details.

### Interview with Mike (Technical Implementation Details)

**You:** Now that we've established the logical model, let's discuss its actual implementation. Mike, can you walk me through the key technical decisions in the current database?

**Mike:** Sure. It's a PostgreSQL database. We use integers for all primary keys. Email fields are VARCHAR(255), and we index order_date on the Order table because that's frequently queried.

**You:** Got it. Are all foreign key relationships enforced in the database?

**Mike:** Yes.

**You:** Good to know. And are any fields optional?

**Mike:** Yeah, payment_method is nullable because we log the order before the payment is confirmed.

**You:** OK. So in the physical model, I'll specify stuff like this:
- Data types (VARCHAR(255), DECIMAL(10,2), etc.)
- Nullability
- Indexes
- Any deviations from the logical model
- Notes about constraints or platform behavior

**Mike:** That's spot on. Oh, one more thing. We also have a created_at and updated_at timestamp on every table. Except OrderItems.

**You:** In our previous chat, you didn't mention that every table has created_at and updated_at. But good call. I'll make a note of that in the schema documentation.

### PostgreSQL DDL

```sql
-- Customers Table
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders Table
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
    order_date TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    status VARCHAR(50) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Products Table
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    sku VARCHAR(100) UNIQUE NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    category VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- OrderItems Table (Junction Table)
CREATE TABLE order_items (
    order_id INTEGER NOT NULL REFERENCES orders(order_id),
    product_id INTEGER NOT NULL REFERENCES products(product_id),
    quantity INTEGER NOT NULL CHECK (quantity > 0),
    PRIMARY KEY (order_id, product_id)
);

-- Payments Table
CREATE TABLE payments (
    payment_id SERIAL PRIMARY KEY,
    order_id INTEGER NOT NULL REFERENCES orders(order_id),
    customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
    amount DECIMAL(10, 2) NOT NULL,
    payment_method VARCHAR(50),  -- Nullable until confirmed
    payment_date TIMESTAMP NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_orders_order_date ON orders(order_date);
CREATE INDEX idx_payments_order_id ON payments(order_id);
```

## Key Takeaways

1. **Real-world modeling often starts with existing systems** - Most data modeling is reverse engineering, not greenfield development

2. **Stakeholder interviews are critical** - Talk to both business stakeholders (for conceptual understanding) and technical stakeholders (for implementation details)

3. **Semantics matter** - The same term can mean different things to different people. Always clarify definitions.

4. **The three levels serve different purposes:**
   - **Conceptual** - High-level business understanding, technology-agnostic
   - **Logical** - Structure with attributes and keys, still technology-agnostic
   - **Physical** - Implementation-specific with data types, constraints, and indexes

5. **You can work in either direction** - Build forward from conceptual to physical, or reverse engineer from physical back to conceptual

6. **Iterative refinement is normal** - New details emerge (like the created_at/updated_at fields) as you dig deeper

---

**Note:** This example focuses on traditional relational database modeling. The same principles can be applied to semi-structured and unstructured data modeling.
