# 🖥️ ComputerShop – PC Parts & Gaming Gear Store

A full-featured e-commerce web application for computer hardware and gaming peripherals, built with **PHP**, **MySQL**, and **vanilla CSS/JS**.

---

## 📋 Features

- 🛒 Shop with product categories (CPU, GPU, RAM, Keyboards, Mice, Monitors, Headsets, Chairs, Tables, Mouse Pads)
- 🔐 User authentication (signup, login, logout)
- 👤 User profile with order history and wishlist
- 🛍️ Shopping cart & checkout
- ⭐ Product reviews
- 🔧 Admin panel (manage products, inventory, orders)
- 📦 Inventory management with image upload

---

## ⚙️ Setup Instructions

### Requirements
- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL/MariaDB + PHP)

### Steps

1. **Clone or download this repository** into your XAMPP `htdocs` folder:
   ```
   C:\xampp\htdocs\computershop\
   ```

2. **Start XAMPP**  
   Open XAMPP Control Panel and start **Apache** and **MySQL**.

3. **Set up the database**  
   Double-click `db_setup.bat` in the root folder.  
   Press **Enter** to confirm all prompts.

   > This runs `Computerlogs_importable.sql` which creates the database, tables, procedures, triggers, and seeds sample data.

4. **Open in browser**  
   Navigate to:  
   ```
   http://localhost/computershop/website/index.php
   ```

---

## 🔑 Login Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | `admin_leb` | `admin123` |
| User | `fatima` | `12345678` |
| User | `ibrahim` | `12345678` |
| User | `layla_a` | `987654321` |

---

## 🗂️ Project Structure

```
computershop/
├── website/                   # PHP web application
│   ├── index.php              # Home page
│   ├── shop.php               # Product listing
│   ├── sproduct.php           # Single product page
│   ├── cart.php               # Shopping cart
│   ├── checkout.php           # Checkout
│   ├── profile.php            # User profile & orders
│   ├── wishlist.php           # Wishlist
│   ├── login.php / signup.php # Authentication
│   ├── about.php / contact.php
│   ├── adminpanel.php         # Admin dashboard
│   ├── inventory.php          # Inventory management
│   ├── style.css              # Main stylesheet
│   ├── script.js              # JavaScript
│   ├── include/
│   │   └── connect.php        # Database connection
│   ├── img/                   # Static images (logo, banners, icons)
│   └── product_images/        # Product photos (seeded + admin uploads)
├── Computerlogs_importable.sql  # All-in-one import (recommended)
├── Computerlogs_createDB.sql
├── Computerlogs_createTables.sql
├── Computerlogs_createTriggers.sql
├── Computerlogs_createProcedures.sql
├── Computerlogs_addKeys.sql
├── Computerlogs_populate.sql
├── Computerlogs.sql
├── add_categories.sql
├── db_setup.bat               # Quick setup script
└── computer.erwin             # ERwin database model
```

---

## 🛠️ Database

The database is named **`project`** and includes:
- `accounts` – user accounts
- `products` – product catalog
- `orders` + `order-details` – order management
- `wishlist` – saved items
- `reviews` – product reviews
- Stored procedures and triggers for business logic

---

## 📝 Notes

- **Database connection** is configured in `website/include/connect.php`.  
  Default settings: host `localhost`, user `root`, no password, DB `project`.
- Product images uploaded via the admin panel are stored in `website/product_images/`.
- The `computer.erwin` file is the ERwin data model for the database schema.