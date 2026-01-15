# 🎬 Movie / Theatre Ticket Booking System (CLI-Based)

A **console-based Movie/Theatre Ticket Booking System** developed using **Java (JDBC)** and **MySQL**.  
This project allows **Admin** to manage movies, halls, screens, and shows, and demonstrates database-driven operations through a Command Line Interface.

---

## 📌 Project Overview

Manual ticket booking systems are time-consuming and error-prone.  
This project automates the movie ticket booking process using Java and MySQL, providing a structured and efficient way to manage movies, shows, and bookings.

The system follows a **DAO (Data Access Object) architecture**, separating business logic from database operations.

---

## ✨ Features

### 🔑 Admin Module
- Admin Login
- Add Movie
- Add Hall
- Add Screen
- Add Show
- View Movies
- View Halls
- View Screens by Hall
- View Shows
- Revenue Dashboard

### 👤 User Module (CLI-Based)
- User Registration
- User Login
- Ticket Booking (Database-driven)

---

## 🛠️ Technologies Used

- **Java (Core + JDBC)**
- **MySQL**
- **VS Code**
- **GitHub**
- **MySQL Connector/J**

--------------------------------------------------------------


## 🧱 Project Structure


Movie-Ticket-Booking-System/
│
├── Source-Code/
│ ├── src/
│ │ └── com/
│ │ └── moviebooking/
│ │ ├── Main.java
│ │ ├── dao/
│ │ ├── model/
│ │ └── util/
│ │ └── DBUtil.java
│ │
│ ├── lib/
│ │ └── mysql-connector-j-9.5.0.jar
│ │
│ └── bin/
│
├── Synopsis/
│ └── Synopsis.pdf
│
├── Project-Report/
│ └── Project_Report.pdf
│
├── Video-Demo/
│ └── Project_Demo_MovieTicketBooking.mp4
│
└── README.md

-----------------------------------------------------------


---

## 🗄️ Database Details

**Database Name:** `movie_db`

### Example Tables Used
- `admin`
- `movies`
- `halls`
- `screens`
- `shows`
- `users`
- `bookings`

The database schema is designed to match DAO queries exactly.

---

## ⚙️ How to Run the Project

### 1️⃣ Prerequisites
- Java JDK installed
- MySQL Server running
- MySQL Connector/J added in `lib` folder

---

### 2️⃣ Configure Database Connection

Update `DBUtil.java`:

java
private static final String URL =
 "jdbc:mysql://localhost:3306/movie_db?useSSL=false&serverTimezone=UTC";
private static final String USER = "root";
private static final String PASSWORD = "your_mysql_password";

----------------------------------------------------------------------------
### 3️⃣ Compile the Project

From the project root directory: javac -cp "lib/mysql-connector-j-9.5.0.jar" -d bin src\com\moviebooking\Main.java src\com\moviebooking\dao\*.java src\com\moviebooking\model\*.java src\com\moviebooking\util\*.java

----------------------------------------------------------------------------
### 4️⃣ Run the Project
java -cp "bin;lib/mysql-connector-j-9.5.0.jar" com.moviebooking.Main
----------------------------------------------------------------------------

## 🧠 Learning Outcomes
Hands-on experience with Java JDBC
Understanding DAO architecture
Real-world database debugging
MySQL schema design
CLI-based application development


-----
## 🎥 Project Demo Video

Due to GitHub file size limitations, the project execution video is hosted on Google Drive.

🔗 **Video Link:**  
https://drive.google.com/file/d/17W3FtPDTfIkznAkrrMILPgVtcB7grzrW/view?usp=drive_link


