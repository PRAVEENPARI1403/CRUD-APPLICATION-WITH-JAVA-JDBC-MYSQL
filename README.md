# 🧾 CRUD Application with Java JDBC & MySQL

A simple **Java-based CRUD (Create, Read, Update, Delete) application** built using **JDBC** and **MySQL** to perform basic database operations. This project demonstrates how Java applications connect to relational databases and execute SQL queries using JDBC.

## 🚀 Features

* Add new records to database
* View existing records
* Update records
* Delete records
* MySQL database connectivity using JDBC
* Structured Java project (NetBeans/Java project style)

## 🛠️ Technologies Used

* **Java**
* **JDBC (Java Database Connectivity)**
* **MySQL**
* **SQL**
* **NetBeans IDE** (or any Java IDE)

## 📂 Project Structure

```
CRUD-APPLICATION-WITH-JAVA-JDBC-MYSQL
│
├── src/                # Java source code
├── build/              # Compiled files
├── nbproject/          # NetBeans project files
├── build.xml           # Ant build script
└── manifest.mf
```

## ⚙️ Requirements

Before running the project, make sure you have:

* Java JDK 8 or above
* MySQL Server
* MySQL JDBC Driver (Connector/J)
* IDE (NetBeans / IntelliJ / Eclipse)

## 🗄️ Database Setup

1. Create a MySQL database:

```sql
CREATE DATABASE crud_db;
```

2. Create required table (example):

```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);
```

3. Update database credentials inside your Java connection file:

```java
String url = "jdbc:mysql://localhost:3306/crud_db";
String user = "root";
String password = "your_password";
```
