🏡 Project: Home Service System (GruhSeva Clone)A basic web application for booking home services (like plumbing, cleaning, and electrical work). The system provides a platform for users to register, log in, and book services with date and address details, along with an admin section to manage these bookings.
✨ Key FeaturesUser Authentication: Secure Login and Sign-up pages with validation.Service Booking Form: A dedicated form allowing users to select a service, date, and input contact/address details.Service Categories: Supports a fixed set of services: Electrician, Plumbing, and Cleaning.Data Validation: Implements field-level mandatory checks and basic input validation.Admin Access: Backend interface for viewing and managing all submitted service bookings.
🛠️ Technology Stack
  Component        Technology      Version
  Backend Logic    PHP Core        Latest Compatible
  Database         MySQL           Standard
  Server           WAMP Server     Windows Environment 
  Frontend         HTML, CSS,      Standard
                   JavaScript
⚙️ Installation and Setup
Install WAMP: Ensure WAMP Server is installed and running (Apache and MySQL services are green).

Clone Repository: Place the project folder into your WAMP's www directory (e.g., C:\wamp\www\GruhSeva).

Database Setup:

Open phpMyAdmin (http://localhost/phpmyadmin).

Create a new database (e.g., gruh_seva_db) and import the provided SQL file to create tables.

Configuration: Update the database connection credentials in your PHP connection file (e.g., db_connect.php).

Run: Access the application in your browser: http://localhost/GruhSeva/.
  
