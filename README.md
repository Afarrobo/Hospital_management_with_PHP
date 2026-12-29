
# 🏥 Hospital Management System
### CSE479 – Hospital Management Project

A PHP-based web application designed to manage hospital activities, including patient management, doctor management, appointment applications, discharge records, and administrative reporting.

---

## 📌 Project Information

| Information | Details |
|---|---|
| Project Name | Hospital Management System |
| Course Code | CSE479 |
| Submitted To | Arman Hossain |
| Designation | Lecturer |
| Department | Computer Science and Engineering |
| University | East West University |

---

## 📖 Project Overview

The Hospital Management System is a web-based application developed to organize and simplify different hospital management activities.

The system provides separate interfaces and functionalities for three types of users:

- **Administrator:** Manages hospital administration, doctors, patient information, income reports, and other administrative activities.
- **Doctor:** Manages appointments, patient information, and patient discharge records.
- **Patient:** Manages personal profiles, applies for appointments, checks appointment information, and views invoices.

The application uses PHP for server-side processing and MySQL for database operations. Users interact with the system through a web browser.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To develop a centralized hospital management system.
- To organize patient and doctor information.
- To provide appointment application and management functionality.
- To simplify administrative tasks.
- To maintain patient-related records.
- To support hospital income and administrative reporting.
- To provide separate access interfaces for patients, doctors, and administrators.

---

## ✨ Main Features

### 1. 👨‍💼 Administration Module

- Admin dashboard.
- Doctor list management.
- Doctor job list viewing.
- Patient management.
- Income reporting.
- Report generation.
- Administrative navigation.

### 2. 👨‍⚕️ Doctor Module

- Doctor login.
- Doctor dashboard/view.
- Appointment management.
- Patient information management.
- Discharge management.
- Doctor navigation.

### 3. 🧑‍🤝‍🧑 Patient Module

- Patient login.
- Patient profile.
- Appointment application.
- Appointment information.
- Patient records viewing.
- Invoice viewing.
- Patient navigation.

### 4. 🔐 Access and Database Module

- Administrator authentication interface.
- Doctor authentication interface.
- Patient authentication interface.
- Shared MySQL database connection.

---

## 🏗️ System Architecture

The application is organized into four major functional areas:

1. Administration
2. Doctor Care
3. Patient Care
4. Access and Accounts

### System Architecture Diagram

Explore the interactive project architecture generated from the GitHub repository:

🔗 **[View System Architecture on GitDiagram](https://gitdiagram.com/afarrobo/hospital_management_with_php)**

🔗 **[View Source Code on GitHub](https://github.com/Afarrobo/Hospital_management_with_PHP)**

### System Workflow

```text
                 Hospital Management System
                            |
             +--------------+--------------+
             |              |              |
          Patient         Doctor       Administrator
             |              |              |
         Login Page      Login Page     Login Page
             |              |              |
       Patient Care     Doctor Care   Administration
             |              |              |
       - Profile         - Appointments  - Dashboard
       - Appointments    - Patients      - Doctor List
       - Application     - Discharge     - Patient Mgmt
       - Invoice                         - Income Report
             |              |              |
             +--------------+--------------+
                            |
                     MySQL Database
```

---

## 📂 Project Structure

```text
Hospital_management_with_PHP/
│
├── admin/
│   ├── admin.php
│   ├── doc_list.php
│   ├── doc_job_list.php
│   ├── income.php
│   ├── patient.php
│   ├── report.php
│   ├── view.php
│   └── sidenav.php
│
├── doctor/
│   ├── appointment.php
│   ├── patient.php
│   ├── discharge.php
│   ├── view.php
│   └── sidenav.php
│
├── patient/
│   ├── appointment.php
│   ├── invoice.php
│   ├── profile.php
│   ├── view.php
│   └── sidenav.php
│
├── include/
│   ├── adminlogin.php
│   ├── doctorlogin.php
│   ├── patient_log.php
│   ├── connection.php
│   └── apply.php
│
└── README.md
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PHP | Backend development and server-side processing |
| MySQL | Database management |
| XAMPP | Local web server environment |
| Apache | Hosting the PHP application locally |
| HTML | Web page structure |
| CSS | Web page styling |
| JavaScript | Client-side functionality |
| Visual Studio Code | Code editing and development |
| Git & GitHub | Source code management |

---

## 📋 Prerequisites

Before running the project, make sure you have installed:

1. **XAMPP** – To run Apache and MySQL locally.
2. **Visual Studio Code** – To view and edit project files.
3. **Web Browser** – Google Chrome, Firefox, or Microsoft Edge.
4. **Git** (optional) – To clone the repository.

---

## 🚀 Installation and Setup

Follow these steps to run the project locally.

### Step 1: Clone the Repository

Open your terminal or command prompt and execute:

```bash
git clone https://github.com/Afarrobo/Hospital_management_with_PHP.git
```

Alternatively, download the repository as a ZIP file from GitHub and extract it.

### Step 2: Move the Project to XAMPP

Copy the extracted project folder into the XAMPP `htdocs` directory.

Example:

```text
C:\xampp\htdocs\Hospital_management_with_PHP
```

### Step 3: Start XAMPP

1. Open the XAMPP Control Panel.
2. Start Apache.
3. Start MySQL.
4. Make sure both services are running.

### Step 4: Configure the Database

The project uses MySQL through the `mysqli` connection in:

```text
include/connection.php
```

The database configuration is:

```php
<?php

$host = "localhost:3307";
$user = "root";
$pass = "";
$db = "hospital";

$connect = mysqli_connect($host, $user, $pass, $db);

if (!$connect) {
    die("Connection failed: " . mysqli_connect_error());
}

?>
```

To configure the database:

1. Open phpMyAdmin:

   http://localhost/phpmyadmin/

2. Create a database named `hospital`.
3. Import the project's SQL database file if available.
4. Ensure that the MySQL port matches the port configured in `connection.php`.

**Note:** The current connection configuration uses MySQL port `3307`. If your XAMPP MySQL server uses port `3306`, update the connection configuration accordingly.

### Step 5: Run the Application

Open your web browser and navigate to:

```text
http://localhost/Hospital_management_with_PHP/
```

---

## 🔑 Main Application Entry Points

| User / Module | PHP File |
|---|---|
| Administrator Dashboard | `admin/admin.php` |
| Administrator Login | `include/adminlogin.php` |
| Doctor Login | `include/doctorlogin.php` |
| Patient Login | `include/patient_log.php` |
| Doctor Appointments | `doctor/appointment.php` |
| Patient Appointments | `patient/appointment.php` |
| Appointment Application | `include/apply.php` |
| Database Connection | `include/connection.php` |

---

## ⚙️ How the System Works

The application follows a role-based workflow.

### 1. User Authentication

Patients, doctors, and administrators access the application through separate login pages.

### 2. Patient Activities

Patients can view their profiles, access appointment information, submit appointment applications, and view invoices.

### 3. Doctor Activities

Doctors can manage appointment information, access patient details, and maintain discharge-related records.

### 4. Administrative Activities

Administrators can manage doctor and patient information, view doctor job listings, access income reports, and generate administrative reports.

### 5. Database Interaction

The application uses a shared MySQL database connection to perform database operations through PHP.

---

## 📊 Project Architecture Visualization

For a more detailed understanding of the application's internal organization, explore the automatically generated repository diagram.

**GitDiagram:**

https://gitdiagram.com/afarrobo/hospital_management_with_php

GitDiagram provides a visual representation of the repository, including:

- Main application components.
- PHP file organization.
- Relationships between different modules.
- User interactions.
- Connections between application components.

---

## 🎓 Academic Submission

**Project Name:** Hospital Management System

**Course:** CSE479 – Hospital Management Project

**Submitted To:**

**Arman Hossain**  
Lecturer  
Department of Computer Science and Engineering  
East West University

**Project Repository:**

https://github.com/Afarrobo/Hospital_management_with_PHP

---

## 👩‍💻 Developer

Developed as part of the CSE479 academic project at East West University.

---

## 📄 License

This project is intended for academic and educational purposes.
