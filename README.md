# MediConnect+ – Smart Medical Appointment System

A Java-based medical appointment management system developed using Object-Oriented Programming (OOP) principles, featuring MySQL database integration, role-based access, medical record management, and accessibility-focused functionality.

## Project Overview

MediConnect+ is a medical appointment management system designed to streamline interactions between administrators, doctors, and patients. It provides a centralized platform for managing appointments, patient information, medical records, and prescriptions.

The system demonstrates core Object-Oriented Programming concepts, including Encapsulation, Inheritance, Polymorphism, and Abstraction, while incorporating accessibility features to improve usability for different users.

## Tech Stack

- **Programming Language:** Java
- **Database:** MySQL
- **Database Integration:** JDBC
- **Architecture:** Model-View-Controller (MVC)
- **Programming Paradigm:** Object-Oriented Programming (OOP)
- **Storage:** MySQL with In-Memory Caching

## Key Features

### User Management
- Role-based authentication for Administrators, Doctors, and Patients.
- Patient registration and account management.
- User profile management.

### Appointment Management
- Book medical appointments.
- View appointment schedules.
- Manage and cancel appointments.
- Monitor appointment records.

### Medical Records and Prescriptions
- Maintain patient medical histories.
- Create and manage medical records.
- Generate and manage prescriptions.

### Admin Dashboard
- Manage doctor and patient accounts.
- Monitor all appointments.
- View system statistics.
- Generate administrative reports.

### Accessibility Features
- Adjustable font sizes.
- Multiple themes, including Light, Dark, and High Contrast.
- Text-to-speech assistance.
- Voice assistance and commands.
- Enhanced button sizes.
- Screen reader support.

## System Architecture

The project follows a modular structure that separates data models, business logic, user interfaces, and utility functions.

```text
MediConnect+/
└── src/
    ├── model/
    │   ├── User.java
    │   ├── Admin.java
    │   ├── Doctor.java
    │   ├── Patient.java
    │   ├── Appointment.java
    │   ├── MedicalRecord.java
    │   └── Prescription.java
    ├── service/
    │   ├── LoginService.java
    │   ├── RegistrationService.java
    │   ├── AppointmentService.java
    │   ├── ReportService.java
    │   └── AccessibilityService.java
    ├── ui/
    │   ├── LoginScreen.java
    │   ├── AdminDashboard.java
    │   ├── DoctorDashboard.java
    │   └── PatientHomeScreen.java
    ├── util/
    │   ├── DataStore.java
    │   ├── DatabaseConnection.java
    │   ├── InputValidator.java
    │   └── ConsolePrinter.java
    └── Main.java
```

## Installation and Setup

### Prerequisites

- Java JDK 8 or higher
- MySQL Server
- XAMPP or another MySQL environment
- Command Prompt or terminal

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd MediConnect
```

### 2. Set Up the Database

1. Start MySQL through XAMPP or your preferred database environment.
2. Open phpMyAdmin or MySQL Workbench.
3. Import the `create_database.sql` file.
4. Verify the database connection settings in the application.

For additional instructions, refer to `DATABASE_SETUP.md`.

### 3. Compile the Application

Run the following command from the project directory:

```bash
javac -d . src\Main.java src\SimpleMain.java src\TestSwingUI.java src\model\*.java src\service\*.java src\ui\*.java src\ui\swing\*.java src\util\*.java
```

### 4. Run the Application

```bash
java Main
```

## Object-Oriented Programming Principles

The system demonstrates the four fundamental OOP principles:

- **Encapsulation** – Uses private fields and public getters and setters to protect data.
- **Inheritance** – Uses an abstract `User` class as the base for Admin, Doctor, and Patient classes.
- **Polymorphism** – Implements method overriding and dynamic method resolution.
- **Abstraction** – Separates implementation details through abstract classes and service layers.

## Design Patterns

- **Singleton Pattern** – Used in DataStore and AccessibilityService.
- **Service Layer Pattern** – Separates business logic from the user interface.
- **MVC Architecture** – Organizes the application into models, views, and controllers.

## Testing

The system includes manual testing scenarios covering:

- User authentication and registration.
- Appointment booking and cancellation.
- Medical record creation and viewing.
- Prescription management.
- Report generation.
- Accessibility feature functionality.

## Project Purpose

This project demonstrates the practical application of advanced Object-Oriented Programming concepts in developing a database-driven medical appointment system, with an emphasis on modular architecture, data management, role-based functionality, and accessibility.

## Development Team

**MediConnect+ Development Team**

*Advanced Object-Oriented Programming Final Project*

## License

This project was developed for academic and educational purposes.

---

**MediConnect+ Smart Medical Appointment System**  
*Java | MySQL | Object-Oriented Programming*
