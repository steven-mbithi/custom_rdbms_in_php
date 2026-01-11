
1. Running the CLI (REPL)
1.1 Open a Terminal
Navigate to the project directory:
cd C:\xampp\htdocs\simpledb
1.2 Start the CLI
Run:
php cli.php
You should see:
SimpleDB REPL (type EXIT)
db>
This confirms the RDBMS CLI is running.
2. Sample CLI Commands
2.1 Create a Table
CREATE TABLE users
2.2 Insert Records
INSERT INTO users VALUES (1,'Alice','alice@example.com')
INSERT INTO users VALUES (2,'Bob','bob@example.com')
2.3 Select All Records
SELECT * FROM users
2.4 Select with WHERE Clause
SELECT * FROM users WHERE id=1
2.5 Update Records
UPDATE users SET name='Alicia' WHERE id=1
2.6 Delete Records
DELETE FROM users WHERE id=2
2.7 Exit the CLI
EXIT
3. Database Persistence
•	Data is stored in data/db.json
•	The file is created automatically after the first successful write
•	Both CLI and web app read and write to the same file
If the file becomes corrupted, it can be safely deleted and recreated.
4. Running the Web Application
4.1 Place Project in Web Root
For XAMPP:
C:\xampp\htdocs\simpledb
4.2 Start Apache
Start Apache using the XAMPP control panel.
4.3 Open in Browser
Navigate to:
http://localhost/simpledb/web/index.php
5. Using the Web Application
The web application demonstrates CRUD functionality:
•	Create users via the form
•	Read all users in a list
•	Update user records
•	Delete user records
All operations are executed using the custom PHP RDBMS engine.
No external database is used.
6. Relationship Between CLI and Web App
•	Both interfaces use the same database engine (engine/)
•	Both share the same persistence file (data/db.json)
•	Changes made in the CLI are visible in the web app and vice versa
•	No query optimization



