# 🏢 Vendor Management System

A modern **Vendor Management System** built with **Laravel** and packaged using **Electron JS** for a desktop-friendly experience.  
This application helps organizations manage **suppliers, contracts, and purchase orders** efficiently in a secure environment.

---

## 🚀 Overview

The Vendor Management System (VMS) provides a centralized platform to manage all vendor-related activities including supplier onboarding, contract tracking, and order processing.  
It’s designed for businesses seeking to simplify supplier communication and ensure smoother procurement workflows.

---

## ⚙️ Features

### 👥 Vendor Management

- Add, update, view, and remove vendors.
- Maintain vendor profiles including contact details, business category, and payment terms.
- Archive inactive vendors for historical tracking.

### 📑 Contract Management

- Create and manage vendor contracts with start/end dates, payment schedules, and renewal alerts.
- Track contract compliance and upload related documents securely.

### 📦 Order Management

- Manage purchase orders linked to vendors.
- Track order status (pending, approved, delivered, canceled).
- Generate invoices and maintain order history.

### 🧾 Reporting

- Generate reports for vendor performance, order summary, and contract renewals.

---

## 🧩 Tech Stack

- **Framework:** Laravel (PHP 7.4 - 8.1 compatible)
- **Frontend:** Electron JS Wrapper (Desktop Integration)
- **Database:** MySQL / MariaDB
- **Package Manager:** Composer, NPM
- **Authentication:** Laravel Breeze / Sanctum (customizable)

---

## 🖥️ Installation Guide

### Prerequisites

Before installing, ensure the following are installed on your system:

1. PHP 7.4 – 8.1
2. Composer
3. Node.js and npm

### Installation Steps

1. Clone the repository

```bash
git clone https://github.com/SevenSquare-Tech/vendor-management-system.git
```

2. Install dependencies

```bash
npm install
```

3. Navigate to the Laravel app directory

```bash
cd www/
composer install
```

4. Configure environment variables

```bash
cp .env.example .env
```

5. Run migrations and seeders

```bash
php artisan migrate --seed
```

6. Start the application

```bash
php artisan serve
```

Your app should now be running at 👉 **http://localhost:8000**

---

## 🧠 Additional Notes

- The Electron JS wrapper allows packaging Laravel as a desktop application.
- Update `.env` with correct database credentials before running migrations.
- Use `npm run dev` for live-reload frontend builds if applicable.

---

## 🛠️ Future Enhancements

- Vendor performance analytics dashboard
- Automated contract renewal reminders
- Email notification system for new purchase orders

---

## 🙌 Acknowledgements

Built with ❤️ using **Laravel**, **Electron JS**, and open-source technologies.  
Special thanks to the developer community for providing the tools that power this application.

---
