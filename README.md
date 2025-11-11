# 🎓 Student Management System (JDBC + MySQL)

A simple Java console application that performs CRUD operations on student data using JDBC.

## ⚙️ Features
- Add new students
- View all students
- Update student details
- Delete student records

## 🧰 Tools & Technologies
- Java 17+
- MySQL
- JDBC
- MySQL Connector/J

## 🗃️ Database Setup
```sql
CREATE DATABASE student_db;
USE student_db;
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT,
    course VARCHAR(100),
    city VARCHAR(100)
);
```

## 🚀 How to Run
1. Import the project into your IDE (Eclipse / IntelliJ / VS Code).
2. Add `mysql-connector-j.jar` to the classpath.
3. Update `DatabaseConnection.java` with your MySQL username/password.
4. Run `StudentManagementSystem.java`.

## 📈 Future Enhancements
- GUI using Swing
- Login system
- Export data to Excel or CSV

---
Made with ❤️ using Java + MySQL
