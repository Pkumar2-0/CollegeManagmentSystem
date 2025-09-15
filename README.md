# 🎓 College Management System (Java + MySQL + NetBeans)

A **College Management System** built using **Java (JDBC) in Apache NetBeans** and integrated with **MySQL database**.  
The system supports both **Admin** and **Student** sides with full **CRUD operations**.

---

## 🚀 Features

### 👨‍💼 Admin Side
- 🔐 Login with **Username & Password**
- ➕ Add Student
- 📋 View All Students
- ✏️ Update Student Records
- ❌ Delete Student Records

### 👨‍🎓 Student Side
- 🔐 Login with **Rollnumber & Password**
- 👀 View Own Profile
- 🔍 Search Student by Rollnumber

---

## 🛠 Tech Stack
- **Language:** Java (JDBC)  
- **IDE:** Apache NetBeans  
- **Database:** MySQL  
- **Tools:** MySQL Workbench / XAMPP  
- **Version Control:** Git & GitHub  

---

## 🗄 Database Schema

### Table: `admin`
| Column Name | Data Type      | Constraints     |
|-------------|---------------|-----------------|
| AdminID     | INT           | PRIMARY KEY AUTO_INCREMENT |
| Username    | VARCHAR(50)   | UNIQUE NOT NULL |
| Password    | VARCHAR(100)  | NOT NULL        |

### Table: `student`
| Column Name   | Data Type      | Constraints     |
|---------------|---------------|-----------------|
| Rollnumber    | INT           | PRIMARY KEY AUTO_INCREMENT |
| StudentName   | VARCHAR(100)  | NOT NULL        |
| Class         | VARCHAR(50)   | NOT NULL        |
| Password      | VARCHAR(100)  | NOT NULL        |

```sql
-- Admin Table
CREATE TABLE admin (
    AdminID INT PRIMARY KEY AUTO_INCREMENT,
    Username VARCHAR(50) UNIQUE NOT NULL,
    Password VARCHAR(100) NOT NULL
);

-- Student Table
CREATE TABLE student (
    Rollnumber INT PRIMARY KEY AUTO_INCREMENT,
    StudentName VARCHAR(100) NOT NULL,
    Class VARCHAR(50) NOT NULL,
    Password VARCHAR(100) NOT NULL
);
