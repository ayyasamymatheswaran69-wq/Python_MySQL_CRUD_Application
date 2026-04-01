📌 Python MySQL CRUD Application

A simple command-line based CRUD (Create, Read, Update, Delete) application built using Python and MySQL. This project demonstrates how to interact with a MySQL database using mysql-connector-python and display data in a formatted table using tabulate.

🚀 Features

➕ Insert new records into the database
📄 View all records in a tabular format
✏️ Update specific fields of existing records
❌ Delete records by ID
🖥️ Interactive command-line interface

🛠️ Technologies Used

Python 3.x
MySQL
mysql-connector-python
tabulate

📦 Installation

1. Clone the repository

git clone https://github.com/ayyasamymatheswaran69-wq/Python_MySQL_CRUD_Application.git

cd Python_MySQL_CRUD_Application

2. Install required packages

pip install mysql-connector-python
pip install tabulate

🗄️ Database Setup

Open MySQL and create a database:

```
CREATE DATABASE mydatabase;
Use the database:
USE mydatabase;
Create the required table:
CREATE TABLE data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    address VARCHAR(255),
    contact VARCHAR(15),
    mail VARCHAR(100)
);
```

⚙️ Configuration

Update the database connection in the script if needed:

```
con = mysql.connector.connect(
    host="localhost",
    user="root",
    password="your_password",
    database="mydatabase"
)
```

▶️ How to Run

python your_script_name.py

🧭 Menu Options

When you run the program, you’ll see:

1. Insert Record
2. Select Record
3. Update Record
4. Delete Record
5. Exit

Functionality:

Insert Record → Add new user details
Select Record → Display all records in table format
Update Record → Modify specific fields (Name, Age, Address, Contact, Mail)
Delete Record → Remove a record by ID
Exit → Close the application

📊 Sample Output
```
+----+--------+-----+----------+-----------+------------------+
| ID | NAME   | AGE | ADDRESS  | CONTACT   | MAIL             |
+----+--------+-----+----------+-----------+------------------+
| 1  | John   | 25  | Chennai  | 987654321 | john@email.com   |
+----+--------+-----+----------+-----------+------------------+
```

⚠️ Notes

Ensure MySQL server is running before executing the script
Use correct database credentials
Input validation is minimal (can be improved)

🔮 Future Improvements

Add input validation and error handling
Implement search functionality
Add GUI (Tkinter / Web app)
Use environment variables for credentials
Add logging

📄 License

This project is open-source and free to use.