# Centralized Transcript System

Lets graduates of Benue State University, Makurdi apply for transcripts online.

## Features

- Submit a transcript application and check its status
- Admins manage courses, applications and applicant details

## Built with

- PHP
- MySQL (MySQLi)
- Bootstrap
- jQuery
- DataTables

## Getting started

1. Install [XAMPP](https://www.apachefriends.org/) or another PHP and MySQL server.
2. Clone the repository into your web root (`htdocs` in XAMPP):

   ```bash
   git clone https://github.com/code-preacher/mini_transcript_system.git
   ```
3. Extract each of these archives into the folder that contains it. They hold the CSS, JavaScript, image or other asset files: `extract_here.zip`, `admin/extract_here.zip`.
4. Create a MySQL database named `transcript` and import `sql/bsu_dist.sql` (for example in phpMyAdmin).
5. Set your database host, user and password in `classes/db/db.php`, `inc/config.php`.
6. Start Apache and MySQL, then open `http://localhost/mini_transcript_system/`.

## Database tables

`admin`, `application`, `department`, `feedback`, `learning_content`, `lecturer`, `reference`, `session_log`, `student`, `suggestion`, `syllabus`, `user_login`

## Project structure

| Folder | Contents |
| --- | --- |
| `admin/` | Admin pages |
| `classes/` | Database, CRUD and login classes |
| `config/` | Startup file |
| `inc/` | Shared includes |
| `library/` | Helper functions |
| `sql/` | Database file |
