# StoreTrack 🏪

A lightweight inventory and sales management web app built for small store owners. Track stock, record sales, and view profit reports — all in one place.

---

## 📸 Screenshots


inventory
<img width="1919" height="927" alt="image" src="https://github.com/user-attachments/assets/75064f4a-5fff-4220-9a81-8aa7eb02dd16" />
Dashbaord 
<img width="1918" height="931" alt="image" src="https://github.com/user-attachments/assets/0e80dce3-57fb-4e51-963a-6c33b3c39821" />
Record Sale
<img width="1919" height="929" alt="image" src="https://github.com/user-attachments/assets/5d06e56f-d58d-4078-bda3-8ebd51d25176" />
Sales History
<img width="1918" height="936" alt="image" src="https://github.com/user-attachments/assets/6d1f8b04-f610-49ce-abe2-8a4ae044c11c" />
Profit Report
<img width="1899" height="928" alt="image" src="https://github.com/user-attachments/assets/b5604a49-20a8-4287-86b0-4820859ac83f" />




## ✨ Features

- 🔐 **User Authentication** — Signup, login, logout with secure password hashing
- 📦 **Inventory Management** — Add, edit, delete items with cost/selling price and stock count
- 🧾 **Record Sales** — Select item, quantity and customer; stock auto-deducted on sale
- 📜 **Sales History** — View all transactions with filters (Today / This Week / This Month / All Time)
- 📊 **Profit Report** — Revenue vs profit charts, top items, category breakdown, margin analysis
- 👥 **Multi-user** — Each account sees only their own inventory and sales data
- 📉 **Low Stock Alerts** — Dashboard warns when any item drops to 5 or fewer units
- 🔲 **Collapsible Sidebar** — Toggle the sidebar open/closed; preference is remembered
- 💰 **Rs. Currency** — Localised for Nepali/South Asian stores

---

## 🛠️ Tech Stack

| Layer      | Technology          |
|------------|---------------------|
| Backend    | PHP 8.x             |
| Database   | MySQL (via XAMPP)   |
| Frontend   | HTML, CSS, Vanilla JS |
| Charts     | Chart.js 4.4        |
| Server     | Apache (XAMPP)      |
| Auth       | PHP Sessions + password_hash() |

---

## 📁 Project Structure

```
StoreTrack/
├── index.php                  # Dashboard (protected)
├── login.php                  # Login page
├── signup.php                 # Signup page
├── logout.php                 # Session destroy + redirect
│
├── includes/
│   ├── auth_check.php         # Session guard (include on every protected page)
│   └── db.php                 # MySQLi database connection
│
├── pages/
│   ├── inventory.php          # Inventory CRUD
│   ├── record_sales.php       # Record a new sale
│   ├── sales_history.php      # View + filter all sales
│   └── profit_report.php      # Analytics + charts
│
├── assets/
│   └── css/
│       ├── dashboard.css      # Main stylesheet (all pages use this)
│       └── auth.css           # Login & signup styles
│
└── screenshots/               # (Create this folder for README images)
```

---

## ⚙️ Setup Instructions

### Requirements
- [XAMPP](https://www.apachefriends.org/) (Apache + MySQL + PHP 8.x)
- A browser

### Steps

**1. Clone or download the project**
```bash
git clone https://github.com/YOUR_USERNAME/StoreTrack.git
```
Or download the ZIP and extract it.

**2. Move to XAMPP's htdocs folder**
```
C:\xampp\htdocs\StoreTrack\
```

**3. Start XAMPP**
- Open XAMPP Control Panel
- Start **Apache** and **MySQL**

**4. Create the database**
- Open your browser and go to `http://localhost/phpmyadmin`
- Create a new database called `storetrack`
- Run the following SQL:

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE inventory (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL,
    selling_price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL,
    user_id INT NOT NULL DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE sales (
    id INT AUTO_INCREMENT PRIMARY KEY,
    item_id INT NOT NULL,
    item_name VARCHAR(255) NOT NULL,
    quantity INT NOT NULL,
    selling_price DECIMAL(10,2) NOT NULL,
    cost_price DECIMAL(10,2) NOT NULL,
    customer_name VARCHAR(255) DEFAULT 'Walk-in',
    sale_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    user_id INT NOT NULL DEFAULT 0
);
```

**5. Configure database connection**

Open `includes/db.php` and make sure it matches your XAMPP settings:
```php
$conn = new mysqli('localhost', 'root', '', 'storetrack');
```
> Default XAMPP has no password for root. If yours is different, update accordingly.

**6. Open the app**
```
http://localhost/StoreTrack/
```

---

## 🔒 Important Security Notes

> These are fine for local/learning use but should be fixed before any real deployment:

- Passwords are hashed with `password_hash()` ✅
- All DB queries use prepared statements (no SQL injection) ✅
- Sessions are properly destroyed on logout ✅
- Every user's data is isolated by `user_id` in all queries ✅
- **Not production-ready** — no HTTPS, no CSRF tokens, no rate limiting
- Do not expose this app on a public server without adding those protections

---

## 🚧 Known Limitations

- No image upload for inventory items
- No export to PDF/Excel (yet)
- No role system (admin vs staff) — single owner per account
- Currency is hardcoded as `Rs.` — not configurable
- No email verification on signup

---

## 🗺️ Roadmap / Future Ideas

- [ ] PDF/Excel export for sales reports
- [ ] Item image upload
- [ ] Staff accounts with limited permissions
- [ ] Barcode scanner support
- [ ] SMS/email low stock alerts
- [ ] Mobile app version
- [ ] Configurable currency and tax settings

---

## 👤 Author

**Your Name**
- GitHub: [Abhiyan Limbu](https://github.com/your_username)
- Email: growgether1@email.com

---

## 📄 License

This project is for personal/educational use. Feel free to fork and build on it.

---

> Built with PHP, MySQL, Chart.js and a lot of debugging 😅
