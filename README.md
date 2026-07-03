# ⏰ Reminder Application

A modern **Reminder Application** developed using **Python**, **CustomTkinter**, and **MySQL**. The application allows users to securely manage personal reminders through individual accounts, making it easy to organize daily tasks, important events, and deadlines.

This project was built as a practice project to strengthen Python programming, GUI development, database management, and user authentication concepts.

---

# 📖 Overview

The Reminder Application enables users to create and manage reminders after securely logging into their personal accounts. Each user's reminders are stored separately in a MySQL database, ensuring privacy and organized task management.

The project demonstrates how desktop applications can integrate authentication, databases, and an intuitive graphical interface.

---

# ✨ Features

- 🔐 User Registration & Login
- 👤 Individual User Accounts
- 🔒 Password-Protected Access
- ➕ Create New Reminders
- 📝 Update Existing Reminders
- ❌ Delete Reminders
- 📋 View All Saved Reminders
- ⏰ Manage Daily Tasks
- 📅 Organize Personal Schedules
- 💾 Store Reminder Data in MySQL
- 🎨 Modern CustomTkinter GUI

---

# 🛠️ Technologies Used

- Python 3
- CustomTkinter
- MySQL
- mysql-connector-python

---

# 📂 Project Structure

```text
Reminder_app/
│
├── Reminder_app.py        # Main Application
├── Reminder_Db.sql        # MySQL Database
├── README.md              # Project Documentation
```

---

# 🗄️ Database

The project uses a MySQL database to store:

- User Accounts
- Login Credentials
- Reminder Information
- Task Records

Import the provided SQL file before running the application.

```text
Reminder_Db.sql
```

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/reminder-app.git
```

---

## 2. Navigate to the Project Folder

```bash
cd reminder-app
```

---

## 3. Install Required Libraries

```bash
pip install customtkinter
pip install mysql-connector-python
```

---

## 4. Import the Database

Open MySQL Workbench (or any MySQL client) and import:

```text
Reminder_Db.sql
```

---

## 5. Configure Database Credentials

Open:

```text
Reminder_app.py
```

Update the MySQL configuration:

```python
DB_CONFIG = {
    "host": "localhost",
    "user": "your_username",
    "password": "your_password",
    "database": "reminder_db"
}
```

---

## 6. Run the Application

```bash
python Reminder_app.py
```

---

# 🖥️ Application Workflow

1. Register a new account.
2. Log in using your username and password.
3. Create new reminders.
4. Edit existing reminders.
5. Delete completed reminders.
6. View all saved reminders.
7. Log out securely.

---

# 📋 Modules

### 🔐 Authentication

- User Registration
- Secure Login
- Account-Based Access

### ⏰ Reminder Management

- Add Reminder
- Edit Reminder
- Delete Reminder
- View Reminder List

### 🗄️ Database

- Store User Information
- Save Reminder Records
- Retrieve User-Specific Data

---

# 📚 Learning Objectives

This project demonstrates:

- Python Programming
- GUI Development with CustomTkinter
- MySQL Database Connectivity
- CRUD Operations
- User Authentication
- Object-Oriented Programming
- Event Handling
- Desktop Application Development

---

# 🚀 Future Improvements

- 🔔 Desktop Notifications
- 📧 Email Reminder Support
- 📱 SMS Notifications
- 📅 Calendar Integration
- ⏱️ Recurring Reminders
- 📝 Reminder Categories
- 🌙 Dark & Light Theme Support
- ☁️ Cloud Database Synchronization
- 📤 Backup & Restore Data
- 📊 Reminder Statistics Dashboard

---

# 📸 Screenshots

Add screenshots of your application here after uploading images.

```text
Login Window

Registration Window

Dashboard

Reminder Management

Task List
```

---

# 🤝 Contributing

Contributions are welcome!

1. Fork the repository.

2. Create a feature branch.

```bash
git checkout -b feature-name
```

3. Commit your changes.

```bash
git commit -m "Added new feature"
```

4. Push to your branch.

```bash
git push origin feature-name
```

5. Open a Pull Request.

---

# 📄 License

This project is developed for educational and learning purposes.

You are free to use, modify, and improve this project for personal or academic use.

---

# 👨‍💻 Author

**Rahul Kulkarni**

GitHub: https://github.com/GamecraftRahul

---

# ⭐ Support

If you found this project useful:

- ⭐ Star this repository
- 🍴 Fork the project
- 📢 Share it with others

---

# 💡 Project Highlights

- ✅ Secure User Authentication
- ✅ Account-Based Reminder Management
- ✅ Modern CustomTkinter Interface
- ✅ MySQL Database Integration
- ✅ CRUD Operations
- ✅ Organized Task Management
- ✅ Beginner-Friendly Project Structure
- ✅ Real-World Desktop Application

---

## 🌟 Ideal For

- Python Beginners
- GUI Development Practice
- MySQL Database Learning
- Authentication System Projects
- College Mini Projects
- Desktop Application Development

---

**Made with ❤️ using Python, CustomTkinter, and MySQL**
