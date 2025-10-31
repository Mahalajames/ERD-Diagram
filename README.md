# ERD-Diagram Mahala James 
SQL Assignment part 2

// Mahala James - Bookstore ERD (Part 2)
// Refactored design from Part 1: Orders_Summary → Orders + OrderItems
// Relationships: 
// Customers (1) → Orders (N)
// Orders (1) → OrderItems (N)
// Books (1) → OrderItems (N)

Table Customers {
  customer_id INT [pk, increment] // PK
  first_name VARCHAR(50)
  last_name VARCHAR(50)
  email VARCHAR(100) [unique] // no duplicate emails
  phone VARCHAR(20)
}

Table Books {
  book_id INT [pk, increment] // PK
  title VARCHAR(150)
  author VARCHAR(100)
  category VARCHAR(50)
  price DECIMAL(10,2) [note: "CHECK (price > 0)"]
}

Table Orders {
  order_id INT [pk, increment] // PK
  customer_id INT [ref: > Customers.customer_id] // FK → Customers
  order_date DATE
  status VARCHAR(20)
}

Table OrderItems {
  order_item_id INT [pk, increment] // PK
  order_id INT [ref: > Orders.order_id] // FK → Orders
  book_id INT [ref: > Books.book_id]   // FK → Books
  quantity INT [note: "CHECK (quantity > 0)"]
  unit_price_at_sale DECIMAL(10,2)
}

// -----------------------------------------------------------
// RELATIONSHIPS
// -----------------------------------------------------------
// Customers (1) → Orders (N)
// Orders (1) → OrderItems (N)
// Books (1) → OrderItems (N)

// -----------------------------------------------------------
// Normalization Note:
// Orders_Summary (Part 1) was decomposed into:
//   - Orders: order_id, customer_id, order_date, status
//   - OrderItems: order_item_id, order_id, book_id, quantity, unit_price_at_sale
// This design removes redundancy and supports multiple books per order.
