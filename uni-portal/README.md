# University Course Registration & Result Management System
Plain PHP (PDO) + MySQL.

## Setup (XAMPP/WAMP/Laragon)
1. Copy this folder into `htdocs` and make it the web root (or run `php -S localhost:8000` inside the folder).
2. Open phpMyAdmin → Import `database/schema.sql`.
3. Edit `config/db.php` if your MySQL user/password differ.
4. Visit `http://localhost:8000`.

## Demo logins
- Admin: admin@uni.edu / admin123
- Student: student@uni.edu / student123

## Features
- Student: register/login, browse courses, register/drop (seat limit enforced), view results + CGPA, profile, dark/light theme
- Admin: dashboard, course CRUD, student list, per-course result entry (auto grade + GPA)
- Security: prepared statements, password_hash, CSRF tokens, session regeneration, output escaping

## Folders
admin/ config/ css/ database/ includes/ js/ + root pages (index, login, register, courses, my-courses, results, profile, logout)

## How to Run The Project
Click on start.bat file and in terminal type ".\start.bat" and press enter to run the website of the university portal.
