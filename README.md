# Quran School Management System

> Portfolio documentation only. The source code is proprietary and is not published. Client names, data and configuration are intentionally omitted.

## 1. Project Overview

A web-based academic management system for a Quran school, with separate experiences for administrators, teachers and students.

## 2. Business Purpose

Replace manual records with structured tracking of attendance, marks and memorization progress.

## 3. Main Features

- Academic years, classes, subjects and enrolment
- Configurable assessment fields and mark entry
- Attendance management
- Quran memorization progress by surah
- Notes delivered to students as notifications
- Excel and PDF output

## 4. Technical Architecture

- Server-rendered Laravel MVC application
- Role-specific home pages and views
- Validation shared through reusable controller concerns

## 5. Technologies Used

PHP 8.1, Laravel 10, Laravel UI authentication, Yajra DataTables, Laravel Excel, DomPDF / mPDF, Bootstrap 5, Sass, Vite, S3-compatible storage, MySQL

## 6. Backend Responsibilities

- Academic data model and business rules
- Assessment calculation and attendance logic
- Database notifications

## 7. Frontend Responsibilities

- Blade and Bootstrap interfaces with Arabic RTL

## 8. Admin Dashboard

- Management of admins, teachers, students, classes, subjects and years

## 9. API Integration

- Server-rendered application; no public API
- Cloud object storage for uploaded files

## 10. Key Technical Challenges & Solutions

| Challenge | Solution |
|---|---|
| Subjects are graded differently | Configurable assessment fields per subject |
| Different needs for each role | Separate role-based views |
| Arabic reports | PDF generation with Arabic text support |

## 11. My Role & Responsibilities

Full-stack developer:

- Backend design and implementation in Laravel
- Database modelling
- Admin dashboard development
- Frontend implementation and integration

## 12. Key Engineering Achievements

- Full academic workflow in one system
- Flexible assessment structure
- Arabic-first interface
