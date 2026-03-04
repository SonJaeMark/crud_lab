# CRUD Lab

This is a simple PHP-based CRUD (Create, Read, Update, Delete) application intended for learning and demonstration purposes. The project uses plain PHP files with minimal dependencies and a MySQL database connection handled through `db.php`.

## Files

- `index.php` – displays a list of records and serves as the application's homepage.
- `create.php` – form and logic for inserting new records into the database.
- `edit.php` – form and logic for updating existing records.
- `delete.php` – handles removal of records from the database.
- `db.php` – database connection script shared by other files.

## Requirements

- PHP 7.4 or newer
- MySQL or MariaDB
- A web server such as Apache (XAMPP, WAMP, etc.)

## Usage

1. Place the project folder inside your web server's document root (e.g., `htdocs` for XAMPP).
2. Create a database and table using the provided sample schema (see below).
3. Update the connection details in `db.php`.
4. Open `index.php` in your browser to start managing records.

### Sample SQL Schema
```sql
CREATE DATABASE crud_lab;
USE crud_lab;

CREATE TABLE students (
    id INT AUTO INCREMENT PRIMARY KEY,
    student_number VARCHAR(20) NOT NULL,
    first_name VARCHAR(100) NOT NULL,
    last_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) NOT NULL,
    course VARCHAR(100),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## License

This project is provided for educational use and is released under the [MIT License](LICENSE).
