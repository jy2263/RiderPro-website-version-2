# RiderPro Login/Registration System Setup Guide

## Project Overview

This is a login/registration system based on SQLite database, using Node.js + Express backend and native JavaScript frontend.

**Important**: The website now requires login to access! Users must register/login before viewing website content.

## System Architecture

- **Frontend**: HTML + JavaScript
  - **index.html** - Login/registration page (website entry point)
  - **home.html** - Home page (requires login)
  - **auth.js** - Login verification middleware
- **Backend**: Node.js + Express (server.js)
- **Database**: SQLite (riderpro.db file)
- **Password Encryption**: bcrypt

---

## Quick Start

### 1. Install Dependencies

First ensure Node.js is installed on your computer. Then run in the project directory:

```bash
cd "riderpro-website-main 2"
npm install
```

### 2. Start Backend Server

```bash
npm start
# or
node server.js
```

You should see:
```
✅ Database initialized successfully
🚀 RiderPro Backend Server is running!
📡 Server: http://localhost:3000
🗄️  Database: riderpro.db
```

### 3. Start Frontend Web Server

Keep the backend server running, and start the frontend in another terminal:

```bash
python -m http.server 8000
```

Then open in browser: http://localhost:8000

**Important**:
- First visit will automatically redirect to login page (index.html)
- Must register an account first, then login
- After successful login, will automatically redirect to home page (home.html)
- All other pages require login to access

### 4. Usage Flow

1. Visit http://localhost:8000 or http://localhost:8000/index.html
2. If new user, click "Register" tab to register account
3. Fill in complete information (name, email, phone, password) and submit
4. After successful registration, switch to "Login" tab
5. Use registered email and password to login
6. After successful login, will automatically redirect to home page
7. Navigation bar will display your name and "Logout" button
8. Click "Logout" to logout

### 5. Security Features

- Non-logged-in users attempting to access any page will be redirected to login page
- Logged-in users accessing login page will automatically redirect to home page
- User information stored in localStorage
- Passwords encrypted with bcrypt for storage

---

## Sharing Database with Team Members

### Option 1: Share Database File (Recommended for Local Development)

1. **Find Database File**:
   - Filename: `riderpro.db`
   - Location: `riderpro-website-main 2/riderpro.db`

2. **Share with Team Members**:
   - Share via Google Drive / OneDrive / Dropbox
   - Or commit via Git (Note: not recommended for production environments)
   - Or transfer via USB / LAN

3. **Team Members Usage**:
   - Place `riderpro.db` file in their `riderpro-website-main 2/` directory
   - Run `node server.js` to start server
   - Now they can see the same user data

### Option 2: LAN Sharing (Same WiFi Network)

If you and team members are on the same network (e.g., same WiFi):

1. **Modify server.js** (line 195):
```javascript
// Change to:
app.listen(PORT, '0.0.0.0', () => {
```

2. **Find Your Local IP Address**:
```bash
# Windows:
ipconfig
# Look for "IPv4 Address", e.g.: 192.168.1.100

# Mac/Linux:
ifconfig
# Look for "inet", e.g.: 192.168.1.100
```

3. **Share with Team Members**:
   - Tell them your IP address, e.g. `192.168.1.100`
   - They modify API address in contact.html:
   ```javascript
   // Lines 503 and 548, change to:
   fetch('http://192.168.1.100:3000/api/login', ...)
   fetch('http://192.168.1.100:3000/api/register', ...)
   ```
   - They visit `http://192.168.1.100:8000` to use your database

### Option 3: Git Collaboration

1. **Create .gitignore** (if not already exists):
```
node_modules/
riderpro.db
```

2. **Commit Code to Git**:
```bash
git add .
git commit -m "Add login/register system"
git push
```

3. **Team Members Clone Code**:
```bash
git clone <your repository address>
cd riderpro-website-main\ 2
npm install
node server.js
```

Note: Each member will have their own independent database. If database sharing is needed, use Option 1 or 2.

---

## API Documentation

### 1. Register New User

**Request**:
```
POST http://localhost:3000/api/register
Content-Type: application/json

{
  "fullname": "John Doe",
  "email": "john@example.com",
  "phone": "1234567890",
  "password": "password123"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Registration successful!"
}
```

### 2. User Login

**Request**:
```
POST http://localhost:3000/api/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response**:
```json
{
  "success": true,
  "message": "Login successful!",
  "user": {
    "id": 1,
    "fullname": "John Doe",
    "email": "john@example.com",
    "phone": "1234567890"
  }
}
```

### 3. View All Users (For Debugging)

**Request**:
```
GET http://localhost:3000/api/users
```

**Response**:
```json
{
  "success": true,
  "users": [
    {
      "id": 1,
      "fullname": "John Doe",
      "email": "john@example.com",
      "phone": "1234567890",
      "created_at": "2025-12-02 08:25:00"
    }
  ]
}
```

---

## Database Structure

### users Table

| Field Name | Type | Description |
|--------|------|------|
| id | INTEGER | Primary key, auto-increment |
| fullname | TEXT | User full name |
| email | TEXT | Email (unique) |
| phone | TEXT | Phone number |
| password | TEXT | Encrypted password |
| created_at | DATETIME | Creation time |

---

## Common Issues

### Q: What if port is already in use when starting server?

Modify port number on line 9 of server.js:
```javascript
const PORT = 3001; // Change to another port
```

Then also need to modify API address in contact.html.

### Q: What if frontend shows "Network error"?

Ensure:
1. Backend server is running (http://localhost:3000)
2. Browser is not blocking cross-origin requests
3. Check specific error message in browser console

### Q: How to reset database?

Delete `riderpro.db` file, then restart server, will automatically create new empty database.

### Q: How to view database content?

Recommended SQLite browser tools:
- DB Browser for SQLite: https://sqlitebrowser.org/
- Or use command line: `sqlite3 riderpro.db "SELECT * FROM users;"`

### Q: Are passwords secure?

Yes, passwords are encrypted with bcrypt for storage. Even if database is leaked, attackers cannot directly obtain plaintext passwords.

---

## Technology Stack

- **Backend Framework**: Express.js
- **Database**: SQLite (using sql.js library)
- **Password Encryption**: bcrypt
- **Cross-Origin Support**: CORS

---

## File Description

- `server.js` - Backend server code
- `package.json` - Project dependency configuration
- `riderpro.db` - SQLite database file
- `contact.html` - Login/registration page
- `README_DATABASE.md` - This documentation

---

## Contact Support

If you have questions, please contact project lead or view project documentation.
