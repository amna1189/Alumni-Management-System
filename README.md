# Alumni Management System (DSA Project)

A console-based **Alumni Management System** developed in **C++** using various **Data Structures and Algorithms (DSA)** concepts. The system manages student and alumni records for multiple university departments, providing role-based access for **Admin** and **HOD (Head of Department)** users.

---

## Project Overview

The Alumni Management System helps educational institutions maintain records of students, graduates, employment status, higher education details, and departmental statistics.

The project demonstrates the practical implementation of:

- Maps
- Vectors
- Queues
- Stacks
- Priority Queues (Heaps)
- File Handling
- Searching
- Sorting
- Validation using Regular Expressions
- Role-Based Access Control

---

## Features

### Authentication System
- Separate login for:
  - Admin
  - HOD
- First-time password setup
- Password masking using asterisks (`*****`)
- Maximum 3 login attempts
- Temporary system lock after repeated failed attempts

---

## Department Management

Supports the following departments:

- Computer Science (CS)
- Software Engineering (SE)
- Electrical Engineering (EE)
- Robotics & Intelligent Systems (RIS)
- Artificial Intelligence (AI)

Each department maintains multiple batches from **2012 to the current year**.

---

# Admin Functionalities

## 1. Add New Student
Admin can add student records with:

- Name
- Enrollment Number
- Email
- CGPA
- Semester
- Address
- Phone Number
- Freeze Status
- Graduation Status

---

## 2. View All Students

Displays complete batch information including:

- Student Name
- Enrollment Number
- Batch
- CGPA
- Status
- Email
- Phone Number
- Masters Information
- Employment Information

---

## 3. Search Student

Search student using:

- Name
- Enrollment Number

Displays detailed student profile.

---

## 4. View Top Students by CGPA

Shows top-performing students ranked according to CGPA using a **Priority Queue (Max Heap)**.

---

## 5. View Graduates by Year

Displays graduates sorted by graduation year using a **Priority Queue (Min Heap)**.

---

## 6. Update Student Information

Admin can update:

- CGPA
- Semester
- Phone Number
- Email
- Address
- Employment Details
- Masters Information
- Frozen Status

---

## 7. Add Graduate Information

Mark existing students as graduates and store:

### Higher Education Details
- Masters University
- Masters Degree

### Employment Details
- Company Name
- Job Position
- Salary

---

## 8. Mark Entire Batch as Graduated

Marks all students in a batch as graduated.

Students who did not graduate successfully can be marked accordingly.

---

# HOD Functionalities

HOD has **view-only access**.

---

## 1. Department Statistics

Displays:

- Total Students
- Total Graduates
- Frozen Students
- Average CGPA
- Graduation Rate

---

## 2. Batch Overview

Shows statistics for all batches including:

- Batch Year
- Number of Students
- Graduated Students
- Frozen Students

---

## 3. Department Report Generation

Generates a comprehensive report containing:

- Department Statistics
- Employment Statistics
- Masters Statistics
- Batch Overview

---

## 4. Employment Statistics

Displays:

- Total Graduates
- Total Employed Alumni
- Employment Rate
- Average Salary

---

## 5. Masters Statistics

Displays:

- Graduates Pursuing Masters
- Masters Rate

---

## 6. View Student Records

HOD can view complete student information without modification privileges.

---

# Data Structures Used

| Data Structure | Purpose |
|--------------|---------|
| Map | Store departments and batches |
| Vector | Store student records |
| Queue | Maintain registration order |
| Stack | Track recently added students |
| Priority Queue (Max Heap) | Top students by CGPA |
| Priority Queue (Min Heap) | Graduates sorted by year |

---

# Input Validations

The system validates:

- Student Names
- Enrollment Numbers
- Email Addresses
- Phone Numbers
- Company Names
- Job Positions
- Masters Information
- Salary Values

Regular Expressions (Regex) are used for email and phone validation.

---

# File Handling

All data is permanently stored using text files.

### Stored Information

- Student Records
- Batch Information
- Admin Credentials
- HOD Credentials

### Automatic Operations

- Load data at startup
- Save data on exit
- Persistent storage across executions

---

# Project Structure

```
AlumniManagementSystem/
│
├── dsa project final last.cpp
├── admin_credentials.txt
├── hod_credentials.txt
├── CS_YYYY_data.txt
├── SE_YYYY_data.txt
├── EE_YYYY_data.txt
├── RIS_YYYY_data.txt
├── AI_YYYY_data.txt
└── README.md
```

---

# Technologies Used

- C++
- Standard Template Library (STL)
- Object-Oriented Programming (OOP)
- File Handling
- Regular Expressions (Regex)

---

#  DSA Concepts Demonstrated

### Searching
- Search by Name
- Search by Enrollment Number

### Priority Queues
- Ranking students by CGPA
- Sorting graduates by graduation year

### Queues
- Registration order management

### Stacks
- Recent student tracking

### Maps
- Department and batch organization

### Vectors
- Dynamic storage of student records


---

# 📖 Example Workflow

1. Login as Admin or HOD
2. Select Department
3. Choose Batch
4. Add/View/Search Students
5. Manage Graduates
6. Generate Reports
7. Save Data Automatically

---

#  Key Highlights

✔ Role-Based Access Control (Admin & HOD)

✔ Multi-Department Support

✔ Alumni Tracking System

✔ Student Academic Records Management

✔ Employment Tracking

✔ Masters Education Tracking

✔ Persistent File Storage

✔ Input Validation & Error Handling

✔ Multiple DSA Concepts Implemented

✔ Console-Based User Friendly Interface

---

##  Developed As

**Data Structures & Algorithms (DSA) Semester Project**

A complete Alumni Management System demonstrating practical implementation of data structures, algorithms, object-oriented programming, and file handling in C++.
