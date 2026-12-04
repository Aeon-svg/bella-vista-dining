
# Bella Vista Dining
### Web-Based Restaurant Reservation and Management System

## Project Overview

Bella Vista Dining is a web-based restaurant reservation and management system designed to make restaurant operations more organized, convenient, and efficient. It allows customers to create accounts, browse the restaurant's menu, view available tables, make reservations, and order food online.

The system also provides administrative features for managing reservations, tables, menu items, customer feedback, and restaurant transactions.

## Features

### Customer Features
- User registration and login.
- Email verification during account creation.
- Terms and Conditions during registration.
- Password recovery functionality.
- Interactive restaurant table map.
- Real-time table availability status.
- Online table reservations.
- Reservation status tracking.
- Digital food menu with categories.
- Online food ordering.
- Digital receipts with order breakdown.
- Customer feedback and rating system.

### Administrator Features
- Dashboard for restaurant management.
- Reservation management.
- Table availability management.
- Menu and food category management.
- Order monitoring.
- Customer feedback management.
- Reservation status management.

### Reservation Features
- Interactive single-floor restaurant layout.
- Table selection based on availability and capacity.
- Temporary table locking for 10 minutes.
- Reservation duration of 120 minutes.
- Prevention of overlapping reservations.
- Reservation approval and cancellation.
- QR code generation after reservation approval.

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling and layout |
| JavaScript | Interactive functionality |
| PHP | Backend development |
| MySQL | Database management |
| Bootstrap | Responsive interface |
| XAMPP | Local development server |
| PHPMailer | Email verification and notifications |
| QR Code | Reservation verification |

## System Modules

1. **Customer Management** – Handles customer registration, authentication, and account management.
2. **Reservation Management** – Handles table selection, booking requests, and reservation statuses.
3. **Table Management** – Displays table availability and seating capacity.
4. **Menu Management** – Organizes food items and menu categories.
5. **Food Ordering** – Allows customers to order available food items.
6. **Receipt Management** – Generates digital receipts for customer orders.
7. **Feedback Management** – Collects customer ratings and feedback.

## Installation and Setup

Follow these steps to run Bella Vista Dining locally.

### Prerequisites
- XAMPP
- PHP 8.x
- MySQL
- Web Browser

### Step 1: Clone the Repository

Open your terminal and execute:

```bash
git clone https://github.com/USERNAME/bella-vista-dining.git
```

Replace `USERNAME` with your GitHub username.

### Step 2: Move the Project

Place the downloaded project folder inside:

```text
C:\xampp\htdocs\
```

### Step 3: Start XAMPP

Open XAMPP Control Panel and start:
- Apache
- MySQL

### Step 4: Import the Database

1. Open phpMyAdmin.
2. Create the database required by the project.
3. Import the provided `.sql` database file.
4. Make sure the database configuration matches your local MySQL settings.

### Step 5: Configure the Database

Update the database connection settings in the project's configuration file.

Make sure the hostname, database name, username, and password are correct.

### Step 6: Run the System

Open your browser and visit:

```text
http://localhost/bella_vista_dining/
```

Adjust the URL according to your actual project folder name.

## Restaurant Table Configuration

The system includes nine configured tables:

| Table Type | Quantity | Seating Capacity |
|---|---:|---:|
| Standard Tables | 4 | 4 each |
| Family Tables | 3 | 8 each |
| VIP Rooms | 2 | 20 each |

Reservations support 1–20 guests, subject to the selected table's capacity.

## Security

The system incorporates account authentication, email verification, reservation validation, and role-based access to management features.

**Important:** Do not upload database passwords, SMTP credentials, API keys, or other sensitive configuration files to a public repository.

## Project Information

**Project Name:** Bella Vista Dining

**Project Type:** Web-Based Restaurant Reservation and Management System

**Development Environment:** XAMPP (Apache, PHP, MySQL)

**Purpose:** To provide a convenient online reservation and food ordering platform while improving restaurant management and customer service.

**Developed By:** The Students of Batangas State University JPLPC- Malvar Campus

## License

This project was developed for academic purposes. All rights reserved by the respective developers.
