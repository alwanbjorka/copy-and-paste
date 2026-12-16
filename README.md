[-- Jalankan ini di phpMyAdmin (http://localhost/phpmyadmin) -> tab SQL
CREATE DATABASE IF NOT EXISTS demo_sqli;
USE demo_sqli;

CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    password VARCHAR(255) NOT NULL,
    role VARCHAR(20) DEFAULT 'user'
);

INSERT INTO users (username, password, role) VALUES
('admin', 'admin123', 'administrator'),
('budi', 'budi2024', 'user'),
('siti', 'siti2024', 'user');
]
http://IP_VM/sqli/login_vulnerable.php
http://IP_VM/sqli/login_secure.php
