USER AUTHENTICATION SYSTEM - TASK 2

PROJECT OVERVIEW
This is a Full-Stack Python Flask application that allows users to register, log in, and access a protected dashboard.

AUTHENTICATION FLOW
1. Registration: User details are collected and the password is securely hashed using werkzeug.security. Data is stored in a SQLite database (database.db).
2. Database: The "users" table is automatically generated on startup if it does not exist.
3. Login: The system verifies the entered username and compares the hashed password.
4. Session Management: Upon successful login, a secure session is created to grant access to the Dashboard.
5. Logout: The session is cleared to ensure security.

TECH STACK
- Backend: Python, Flask
- Database: SQLite
- Frontend: HTML, CSS
