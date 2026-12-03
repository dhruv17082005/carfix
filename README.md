# 🚗 Carfix Motor Works – Car Service & Spare Parts Management System

# ZIP FILE DWONLOAD LINK: https://drive.google.com/file/d/1CC_LLWV14rLjSt23swMmV0Uc8ZOkCDt4/view?usp=drive_link

## 📌 Project Overview

Carfix Motor Works is a web-based automobile service and spare parts management platform designed to simplify vehicle servicing, appointment scheduling, and car spare parts purchasing.

The system provides a centralized platform where customers can explore available automotive services, book service appointments, browse car parts, and manage their orders. It also includes separate dashboards for administrators, employees, and vendors to manage business operations efficiently.

## ✨ Key Features

### 👤 Customer Module
- User registration and login.
- Browse available car services.
- View detailed service information.
- Schedule car service appointments.
- Browse cars and car-related information.
- Explore available car spare parts.
- Add spare parts to shopping cart.
- Place and manage orders.
- View booking and order history.
- Manage customer profile.
- Contact and FAQ sections.

### 🔐 Admin Module
- Admin login and dashboard.
- Manage customer details.
- Manage employee information.
- Manage vendor registrations.
- Approve vendor registrations.
- Manage car brands and car listings.
- Manage service categories and service details.
- Manage spare parts and parts information.
- View and manage service bookings.
- Manage customer orders.
- Track completed and pending services.
- Manage website information and FAQs.

### 👨‍🔧 Employee Module
- Employee login and profile management.
- View assigned service bookings.
- View service details.
- Manage pending work.
- Update work-in-progress status.
- Mark service work as completed.
- View completed work history.

### 🏪 Vendor Module
- Vendor registration and login.
- Manage vendor profile.
- Add car listings.
- Edit car information.
- View car booking details.
- Confirm and cancel car bookings.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development |
| MySQL | Database management |
| HTML5 | Website structure |
| CSS3 | Website styling |
| JavaScript | Frontend functionality |
| Bootstrap | Responsive user interface |
| jQuery | Frontend interactions |
| AdminLTE | Admin dashboard interface |
| XAMPP | Local development environment |

## 📂 Project Modules

- `user/` – Customer website and account functionality.
- `admin/` – Administrative dashboard and management.
- `employee/` – Employee dashboard and service management.
- `vendor/` – Vendor dashboard and car management.
- `garage.sql` – MySQL database structure and data.

## ⚙️ Installation and Setup

### Step 1: Install XAMPP
Download and install XAMPP on your computer.

### Step 2: Copy Project
Extract the project folder and move the `garageval` folder into:

`C:\xampp\htdocs\`

### Step 3: Start XAMPP
Open XAMPP Control Panel and start:
- Apache
- MySQL

### Step 4: Create Database
1. Open `http://localhost/phpmyadmin/`.
2. Create a database named `garage`.
3. Select the newly created database.
4. Click the Import option.
5. Import the `garage.sql` file from the project folder.

### Step 5: Configure Database
Check the database connection files in the following folders:

- `user/conn.php`
- `admin/conn.php`
- `employee/conn.php`
- `vendor/conn.php`

Update the database credentials according to your local MySQL configuration.

### Step 6: Run the Project

Open your browser and visit:

`http://localhost/garageval/user/`

## 🎯 Project Objectives

- Digitize traditional car servicing operations.
- Simplify online vehicle service appointment booking.
- Provide convenient access to car spare parts.
- Improve management of customer bookings and orders.
- Provide separate access for administrators, employees, and vendors.
- Centralize automobile service and vendor management.

## 🚀 Future Enhancements

- Online payment gateway integration.
- Real-time service booking notifications.
- Improved security and authentication.
- Service appointment tracking.
- Mobile-friendly interface improvements.
- Advanced reporting and analytics.

## 👨‍💻 Project Information

**Project Name:** Carfix Motor Works  
**Project Type:** Web Application  
**Domain:** Automobile Service Management  
**Backend:** PHP  
**Database:** MySQL  
**Frontend:** HTML, CSS, JavaScript, Bootstrap

---

⭐ If you find this project useful, consider giving this repository a star!
