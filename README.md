<div align="center">

![E-Commerce Backend Management System](https://capsule-render.vercel.app/api?type=waving&height=200&color=gradient&customColorList=6,12,18&section=header&text=E-Commerce%20Backend&fontColor=ffffff&fontSize=52&fontAlignY=38&desc=Management%20System&descAlignY=60&descSize=22)

</div>

<h1 align="center">🛒 E-Commerce Backend Management System</h1>

<p align="center">
A REST API built with Python, Flask and MySQL to manage products, customers and orders.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PYTHON-3.8%2B-8B5CF6?style=for-the-badge&labelColor=555555&logo=python&logoColor=white" alt="Python 3.8+">
  <img src="https://img.shields.io/badge/FRAMEWORK-FLASK-8B5CF6?style=for-the-badge&labelColor=555555&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/DATABASE-MYSQL-8B5CF6?style=for-the-badge&labelColor=555555&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/API-REST-8B5CF6?style=for-the-badge&labelColor=555555" alt="REST API">
  <img src="https://img.shields.io/badge/ENDPOINTS-14-8B5CF6?style=for-the-badge&labelColor=555555" alt="14 endpoints">
</p>

<p align="center">
  <a href="https://github.com/Sanjaysharma28">
    <img src="https://img.shields.io/badge/GITHUB-SANJAYSHARMA28-8B5CF6?style=for-the-badge&labelColor=555555&logo=github&logoColor=white" alt="GitHub Sanjaysharma28">
  </a>
</p>

---

## ✨ Features
- **REST APIs** for product management, customer registration and order processing
- **CRUD operations** on products, with search, category filter and pagination
- **Customer registration** with email uniqueness and securely hashed passwords
- **Order processing** in a single database transaction: stock check, stock update and rollback on failure
- **Order lifecycle**: pending, confirmed, shipped, delivered or cancelled (cancelling restores stock)
- **Input validation** and consistent JSON error responses (400, 404, 409, 503)
- **Parameterised SQL queries** throughout
- Automated tests (`unittest`) that run against a real MySQL database

## 🛠 Tech Stack
Python 3.8+, Flask, MySQL 8 (or MariaDB), `mysql-connector-python`

## ⚙️ Setup
1. Install and start MySQL.
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Set your database credentials:
   ```bash
   # macOS / Linux
   export DB_USER=root
   export DB_PASSWORD=your_password

   # Windows (PowerShell)
   $env:DB_USER="root"; $env:DB_PASSWORD="your_password"
   ```
   Optional: `DB_HOST` (default `localhost`), `DB_PORT` (`3306`), `DB_NAME` (`ecommerce_db`), `PORT` (`5000`).
4. Start the API (the database and tables are created automatically):
   ```bash
   python app.py
   ```
   The API runs at `http://127.0.0.1:5000`.

## 🧪 Run the Tests
```bash
python -m unittest discover -s tests -v
```
The tests create and drop a separate `ecommerce_test` database.

## 🔌 API Endpoints
| Method | Endpoint | Description |
|---|---|---|
| GET | `/health` | Health check |
| POST | `/products` | Create a product |
| GET | `/products` | List products (`?q=`, `?category=`, `?in_stock=true`, `?limit=`, `?offset=`) |
| GET | `/products/<id>` | Get one product |
| PUT | `/products/<id>` | Update a product |
| DELETE | `/products/<id>` | Delete a product (blocked if it is in an order) |
| POST | `/customers` | Register a customer |
| GET | `/customers` | List customers |
| GET | `/customers/<id>` | Get one customer |
| PUT | `/customers/<id>` | Update name and phone |
| POST | `/orders` | Place an order |
| GET | `/orders` | List orders (`?status=`, `?customer_id=`) |
| GET | `/orders/<id>` | Get an order with its items |
| PATCH | `/orders/<id>/status` | Move an order through its lifecycle |

## 📬 Example Requests
```bash
# Create a product
curl -X POST localhost:5000/products -H "Content-Type: application/json" \
  -d '{"name":"USB Cable","price":199,"stock":20,"category":"Accessories"}'

# Register a customer
curl -X POST localhost:5000/customers -H "Content-Type: application/json" \
  -d '{"name":"Asha Rao","email":"asha@example.com","phone":"9876543210","password":"secret123"}'

# Place an order
curl -X POST localhost:5000/orders -H "Content-Type: application/json" \
  -d '{"customer_id":1,"items":[{"product_id":1,"quantity":3}]}'

# Mark it confirmed
curl -X PATCH localhost:5000/orders/1/status -H "Content-Type: application/json" \
  -d '{"status":"confirmed"}'
```

## 🗄 Database Schema
Four tables: `products`, `customers`, `orders`, `order_items`
(see `schema.sql`). `orders` links to `customers`, and `order_items` links
orders to products with the quantity and the price at the time of purchase.

## 📁 Project Structure
```
ecommerce-backend/
├── app.py            # Flask API: validation, SQL layer, routes
├── schema.sql        # table definitions
├── requirements.txt
├── tests/
│   └── test_api.py   # 10 automated API tests
└── README.md
```

---

<p align="center">Built by <a href="https://github.com/Sanjaysharma28">Sanjay Sharma R</a></p>
