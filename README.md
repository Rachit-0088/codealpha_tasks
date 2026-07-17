# 🛒 Basic E-Commerce Website

A simple full-stack **E-Commerce Website** built using **HTML, CSS, JavaScript, Node.js, and Express.js**. The application allows users to browse products, view product details, add items to a shopping cart, and place orders. It demonstrates the core concepts of full-stack web development, RESTful APIs, and CRUD operations.

---

# Features

### User Features

* Browse all available products
* View detailed product information
* Add and remove items from the shopping cart
* Update product quantities in the cart
* Checkout and place orders
* Order confirmation page after successful purchase
* Responsive user interface

### Admin Features (Basic)

* Add new products
* Update existing product details
* Delete products
* View customer orders

---

# Tech Stack

### Frontend

* HTML5
* CSS3
* JavaScript 

### Backend

* Node.js
* Express.js

### Database

* MongoDB *(Recommended)*


---

# Project Structure

```text
ecommerce-site/

├── frontend/
│   ├── index.html
│   ├── products.html
│   ├── product.html
│   ├── cart.html
│   ├── checkout.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── app.js
│       ├── cart.js
│       └── product.js
│
├── backend/
│   ├── server.js
│   ├── routes/
│   │   ├── products.js
│   │   └── orders.js
│   ├── models/
│   │   ├── Product.js
│   │   └── Order.js
│   ├── controllers/
│   ├── package.json
│   └── .env
│
└── README.md
```

---

# Functional Modules

## Product Module

* Display all products
* View product details
* Product search (optional)
* Product management (Admin)

## Shopping Cart Module

* Add items to cart
* Remove items
* Update quantities
* Calculate total price

## Order Module

* Checkout process
* Customer information
* Order confirmation
* Store order details

---


---

# Installation

## 1. Clone the Repository



## 2. Navigate to the Project

```bash
cd ecommerce-site
```

## 3. Install Backend Dependencies

```bash
cd backend
npm install
```

## 4. Configure Environment Variables

Create a `.env` file inside the `backend` folder.

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

## 5. Start the Server

```bash
npm start
```

or

```bash
node server.js
```

The backend will start on:

```text
http://localhost:3000
```

---

# How to Use

1. Start the backend server.
2. Open the frontend in your browser.
3. Browse available products.
4. Click a product to view its details.
5. Add products to the shopping cart.
6. Proceed to checkout.
7. Enter shipping information.
8. Place the order.
9. View the order confirmation page.

---


---

# Future Enhancements

* User Registration and Login
* JWT Authentication
* Password Encryption
* Product Categories
* Product Search and Filtering
* Wishlist
* Product Reviews and Ratings
* Payment Gateway Integration 
* Order Tracking
* Inventory Management
* Admin Dashboard
* Email Notifications
* Responsive Mobile Design

---

# Learning Objectives

This project demonstrates:

* Full-Stack Web Development
* HTML, CSS, and JavaScript
* Node.js and Express.js
* RESTful API Development
* CRUD Operations
* Shopping Cart Logic
* Order Processing Workflow
* Database Integration
* Client–Server Architecture

---
