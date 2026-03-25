# 📌 URL Shortener (PHP)

A simple and efficient **URL Shortener Web Application** built using PHP and MySQL. This project allows users to convert long URLs into short, manageable links and redirect seamlessly.

---

## 🚀 Features

* 🔗 Shorten long URLs into compact links
* ⚡ Fast redirection to original URLs
* 🗂️ Store and manage URLs using a database
* 🔒 Basic validation for input URLs
* 📊 (Optional Upgrade) Track number of clicks
* 🎯 Clean and minimal UI

---

## 🛠️ Tech Stack

* **Frontend:** HTML, CSS
* **Backend:** PHP
* **Database:** MySQL
* **Server:** Apache (XAMPP / WAMP)

---

## 📂 Project Structure

```bash
url-shortener-php/
│── index.php          # Main UI
│── shorten.php        # URL shortening logic
│── redirect.php       # Handles redirection
│── config.php         # Database connection
│── assets/            # CSS / static files
│── database.sql       # Database schema
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/url-shortener-php.git
cd url-shortener-php
```

### 2️⃣ Setup Database

* Open **phpMyAdmin**
* Create a database (e.g., `url_shortener`)
* Import `database.sql`

---

### 3️⃣ Configure Database Connection

Edit `config.php`:

```php
$host = "localhost";
$user = "root";
$password = "";
$database = "url_shortener";
```

---

### 4️⃣ Run the Project

* Move project folder to:

  ```
  htdocs (XAMPP) / www (WAMP)
  ```
* Start Apache & MySQL
* Open in browser:

  ```
  http://localhost/url-shortener-php
  ```

---

## 📸 Screenshots

*(Add screenshots here for better presentation)*

---

## 📈 Future Enhancements

* 📊 Click analytics dashboard
* 🔐 User authentication (login/signup)
* 🌐 Custom short URLs
* ☁️ Deploy on AWS / Vercel
* 📱 Responsive UI improvements

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork this repo and submit a pull request.

---

## 📄 License

This project is open-source and available under the MIT License.

---

## 👩‍💻 Author

**Zubeda Yasmeen**

* GitHub: [https://github.com/zubaida-yasmeen](https://github.com/zubaida-yasmeen)
---

## ⭐ If you like this project

Give it a star ⭐ and share it!

---
