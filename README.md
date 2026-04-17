# 🎓 Student Management System (JDBC + MySQL)

## 📌 Overview
A complete enterprise-level **Student Management System** built using:
- Java (JDBC)
- MySQL Database
- DAO Pattern
- Connection Pooling
- Transactions & Batch Processing

---

## 🚀 Features
✅ CRUD Operations  
✅ Connection Pooling (Apache DBCP)  
✅ Transaction Management  
✅ Stored Procedures  
✅ Batch Operations  
✅ Search & Filtering  
✅ Database Backup Support  

---

## 🏗️ Project Structure
```
src/com/studentmanagement/
├── config/
├── model/
├── dao/
├── service/
├── util/
database/
docs/
tests/
lib/
```

---

## 🛠️ Setup Instructions

### 1. Install Requirements
- Java 8+
- MySQL Server
- IDE (IntelliJ / Eclipse)

### 2. Database Setup
Run SQL from:
```
database/schema.sql
```

### 3. Configure DB
Update:
```
DatabaseConfig.java
```

### 4. Run Project
```
Run Main.java
```

---

## 📊 Database Design
- Students
- Courses
- Student_Courses (Many-to-Many)

---

## 🔐 Best Practices Used
- PreparedStatement (SQL Injection safe)
- DAO Design Pattern
- Connection Pooling
- Clean Code Structure

---

## 📸 Sample Output
- Add Student
- Search Student
- View All Students
- Batch Insert

---

## 📈 Future Enhancements
- REST API (Spring Boot)
- UI (React)
- Authentication System

---

## 👨‍💻 Author
Student Project (MCS Level)

---

⭐ If you like this project, give it a star!
