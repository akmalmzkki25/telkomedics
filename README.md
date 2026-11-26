# telkomedics

Desktop clinic appointment application written in Java with a Swing GUI, an MVC structure and JDBC access to a MySQL database. Students sign up, log in and register for a visit to the general or dental clinic, while an administrator manages the doctors' schedules.

## Features

- Sign up and log in for students (identified by student number) and for an administrator.
- Patient dashboard: view the general and dental doctors' schedules, register for a visit to the general clinic (`Poli Umum`) or dental clinic (`Poli Gigi`) on a chosen date, and view or cancel one's own reservations. Duplicate registrations for the same date and clinic are rejected.
- Admin dashboard: view registered patients per clinic, delete a registration (queue numbers are renumbered afterwards), list users and edit the schedules of general and dental doctors.
- Database access through DAO classes that use prepared statements.

## Structure

The code follows MVC with a DAO layer; the package is `telkomedics`.

- `Telkomedics.java`: entry point, opens the login window
- `view/`: Swing frames (`Login`, `Signup`, `PasienDashboard`, `AdminDashboard`, doctor edit frames) with their NetBeans `.form` files
- `controller/`: login, signup, patient and admin dashboard controllers, and the doctor edit controllers
- `dao/`: data access for login, signup, doctor schedules, reservations, online registration and patient data
- `models/`: `Pengguna`, `Admin`, `Mahasiswa`, `Pasien`, `Dokter`, `DokterUmum`, `DokterGigi`
- `helper/`: `Database` (JDBC connection), `TelkomedicsException`, and `database.sql` with the table definitions and seed data

## Tech stack

- Java, Swing (NetBeans GUI builder forms)
- JDBC with MySQL

## Setup

1. Create the MySQL schema by running `helper/database.sql`.
2. Check the connection settings in `helper/Database.java` (host, port and database name) and adjust them to your local MySQL setup. The MySQL JDBC driver must be on the classpath.
3. Open the project in NetBeans, or compile it with a JDK, and run `telkomedics.Telkomedics`.

The repository has no build file, so dependency management is manual.
