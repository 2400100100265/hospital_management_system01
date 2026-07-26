 # 🏥 Hospital Management System

A **Java Console-Based Hospital Management System** built using **JDBC** and **MySQL**. This project allows users to manage patients, doctors, and appointments through a simple menu-driven interface.

---

## 📌 Features

- 👤 Add Patient
- 📋 View Patients
- 👨‍⚕️ Add Doctor
- 🩺 View Doctors
- 📅 Book Appointment
- 📖 View Appointments
- ❌ Delete Patient
- 🔗 JDBC Connectivity
- 🗄️ MySQL Database Integration

---

## 🛠️ Technologies Used

- Java
- JDBC (Java Database Connectivity)
- MySQL
- MySQL Connector/J
- IntelliJ IDEA / Eclipse / VS Code

---

## 📂 Project Structure

```
HospitalManagementSystem/
│
├── HospitalManagementSystem.java
├── mysql-connector-j.jar
├── README.md
```

---

## 🗃️ Database Setup

### Step 1: Create Database

```sql
CREATE DATABASE hospital_db;

USE hospital_db;
```

### Step 2: Create Tables

#### Patients Table

```sql
CREATE TABLE patients(
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    disease VARCHAR(100)
);
```

#### Doctors Table

```sql
CREATE TABLE doctors(
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    specialization VARCHAR(100)
);
```

#### Appointments Table

```sql
CREATE TABLE appointments(
    id INT PRIMARY KEY AUTO_INCREMENT,
    patient_id INT,
    doctor_id INT,
    appointment_date DATE,
    FOREIGN KEY(patient_id) REFERENCES patients(id),
    FOREIGN KEY(doctor_id) REFERENCES doctors(id)
);
```

---

## ⚙️ Configure Database Connection

Update the following variables in `HospitalManagementSystem.java` according to your MySQL configuration.

```java
static final String URL = "jdbc:mysql://localhost:3306/hospital_db";
static final String USER = "root";
static final String PASSWORD = "root";
```

---

## 📥 JDBC Driver

Download the **MySQL Connector/J** driver.

- Download: https://dev.mysql.com/downloads/connector/j/

Add the JAR file to your project's build path or libraries.

---

## ▶️ How to Run

1. Clone the repository.

```bash
git clone https://github.com/your-username/HospitalManagementSystem.git
```

2. Open the project in your preferred Java IDE.

3. Add the MySQL JDBC Driver (`mysql-connector-j.jar`).

4. Create the MySQL database and tables.

5. Update database credentials in the Java file.

6. Compile and run:

```bash
javac HospitalManagementSystem.java
java HospitalManagementSystem
```

---

## 📸 Sample Menu

```
====================================
 HOSPITAL MANAGEMENT SYSTEM
====================================

1. Add Patient
2. View Patients
3. Add Doctor
4. View Doctors
5. Book Appointment
6. View Appointments
7. Delete Patient
8. Exit
```

---

## 📋 Sample Output

```
Enter Patient Name: John Doe
Enter Age: 30
Enter Disease: Fever

Patient Added Successfully!
```

---

## 🚀 Future Enhancements

- Update Patient Details
- Update Doctor Details
- Delete Doctor
- Cancel Appointment
- Search Patient by ID
- Search Doctor by Name
- Login Authentication
- Billing Module
- GUI using Java Swing or JavaFX
- Spring Boot REST API Version

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push the branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

## 👨‍💻 Author

**Madhvendra Pandey*

---
 

---

⭐ If you found this project helpful, consider giving it a **star** on GitHub!
