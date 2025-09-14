# Student Database App (Java + MySQL)

## 📌 Overview
This is a simple console-based Java application to manage student records using JDBC and MySQL.

## ⚙️ Features
- Insert Student
- View All Students
- Update Student Department
- Delete Student

## 🛠️ Technologies Used
- Java
- JDBC (MySQL Connector)
- MySQL (Workbench / Server)

## 🗄️ Database Setup
Run this SQL script in MySQL Workbench:
```sql
CREATE DATABASE IF NOT EXISTS studentdb;
USE studentdb;
CREATE TABLE IF NOT EXISTS students (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT NOT NULL,
    department VARCHAR(50) NOT NULL
);

INSERT INTO students (id, name, age, department) VALUES
(1, 'Amal', 21, 'Mathematics'),
(2, 'Kasun', 22, 'Statistics'),
(3, 'Nimal', 23, 'Physics');
