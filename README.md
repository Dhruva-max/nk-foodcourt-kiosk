# NK Food Court Kiosk CMS

A modern, mobile-friendly PHP/MySQL Content Management System (CMS) for canteen/kiosk menu, powered by blog-style CRUD operations and an admin panel.

---

## 🚀 Features
- Professional, responsive design
- Browse menu by category (Dal & Sabzi, Chinese, Beverages, etc.)
- View all menu items with price, type and images
- Admin login (secure password)
- Add, edit, and delete menu items (CRUD)
- Upload menu item images
- Category statistics and browsing
- Menu search
- Full session/logout support
- Runs on WAMP/XAMPP or any LAMP stack

---

## 📂 Project Structure

```
nk-foodcourt-kiosk/
│
├── admin/
│   ├── add_post.php
│   ├── edit_post.php
│   ├── delete_post.php
│   ├── manage_categories.php
│   ├── index.php
│   ├── login.php
│   └── logout.php
│
├── config/
│   └── database.php
│
├── css/
│   └── style.css
│
├── uploads/
│   └── (uploaded menu images)
│
├── database-schema.sql
├── index.php
├── menu.php
├── search.php
├── category.php
└── README.md
```



---

## 💾 Installation (WAMP/XAMPP Localhost)

1. **Clone or Download** this repository:
    ```
    git clone https://github.com/Dhruva-max/nk-foodcourt-kiosk.git
    cd nk-foodcourt-kiosk
    ```

2. **Move to WAMP/XAMPP root**
    - Example: `C:\wamp64new\www\PHP\nk-foodcourt-kiosk`

3. **Create Database**
    - phpMyAdmin → create `nk_foodcourt` database
    - Import `database-schema.sql`

4. **Edit DB Config (if needed)**
    - Edit `config/database.php` for MySQL user/pass if necessary

5. **Visit the App**
    - [http://localhost/PHP/nk-foodcourt-kiosk/](http://localhost/PHP/nk-foodcourt-kiosk/)

6. **Admin Login**
    - Username: `admin`
    - Password: `admin123`

---

## 🛠️ Main Tech Stack

- PHP 7.4+
- MySQL / MariaDB
- HTML5, CSS3 (custom, not Bootstrap)
- JS (optional, for validation)

---

## 🧩 Sample .gitignore

You can use this to keep uploads/temp files out of Git:

uploads/
*.log
.env
Thumbs.db
.DS_Store
*.bak
*.tmp

text

---

## 🖼️ Screenshots
Add your screenshots after uploading to `/screenshots`

---

## 🙋 FAQ / Help

- **Blank/white screen?** - Make sure DB config is correct and enable `ini_set('display_errors',1);`
- **Wrong admin password?** - Use `reset_admin.php` to reset login
- **GitHub not pushing?** - Set up your repo first ([see guide](https://github.com/new)), then `git push`

**Need help? [Open an issue](https://github.com/Dhruva-max/nk-foodcourt-kiosk/issues) on GitHub.**

---

## 📄 License

For educational (diploma/CA2) and practical kiosk/canteen use.

---

**Project by [Dhruva-max](https://github.com/Dhruva-max) | Final Year Diploma**
