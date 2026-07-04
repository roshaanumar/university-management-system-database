# University Management System – Database

A relational database designed in MySQL (via XAMPP/phpMyAdmin) as a university project, built to centralize student, course, faculty, and enrollment records that would otherwise be scattered across spreadsheets. Modeled using ER and EER diagrams, with tables structured around real academic workflows: enrollment, grading, attendance, and prerequisites.

## ER Diagram
![ER Diagram](ER.png)

## EER Diagram
![EER Diagram](EER.png)

## Core Entities
- **Student** — student records with department linkage
- **Faculty** — faculty records linked to departments
- **Department** — academic departments
- **Course** — course catalog, including regular courses and prerequisites
- **Section** — specific course offerings per semester, linked to faculty and enrollment
- **Enrollment** — student-to-section registration with final grades
- **Grade** — individual assessment scores per enrollment
- **Attendance** — per-student attendance tracking per section

## Key Relationships
- Departments → Students / Faculty (one-to-many)
- Courses → Sections (one-to-many)
- Students → Enrollments → Grades (one-to-many chains)
- Courses → Prerequisites (many-to-many)

## Design Highlights
- Primary and foreign key constraints enforced across all relational tables
- Schema modeled with ER and EER diagrams before implementation
- Structured to reduce data redundancy and support real academic queries (grades, attendance, teaching load, enrollment counts)

## Tech Stack
MySQL (via XAMPP), phpMyAdmin, ERD/EERD Modeling, Database Normalization (3NF)

## How to Use
1. Create a database named `university_management_system` in phpMyAdmin
2. Import `university_management_system.sql` into that database
3. This creates the full schema with all tables, keys, and constraints
