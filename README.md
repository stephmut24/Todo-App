# ✅ Fullstack Todo App

![Node.js](https://img.shields.io/badge/Node.js-18.x-green?logo=node.js)  
![Express.js](https://img.shields.io/badge/Express.js-5.x-lightgrey?logo=express)  
![SQLite](https://img.shields.io/badge/SQLite-in--memory-blue?logo=sqlite)  
![License](https://img.shields.io/badge/license-ISC-yellow)

A simple **Todo application** built with **Node.js**, **Express.js**, and an **in-memory SQLite database**.  
Users can register, log in, and manage their personal tasks.

---

## ✨ Features

- 🔐 User authentication with JWT and password hashing (`bcryptjs`)  
- 📝 Task management (CRUD)  
- 👤 User-specific access: each user sees only their tasks  
- ⚡ In-memory SQLite database (fast and lightweight)  
- 🛡️ Secured API with authentication middleware  

---

## 🗄️ Database Schema

### Users Table
| Column   | Type    | Constraints               |
|----------|---------|---------------------------|
| id       | INTEGER | PRIMARY KEY AUTOINCREMENT |
| username | TEXT    | UNIQUE                    |
| password | TEXT    | Hashed with `bcryptjs`    |

### Todos Table
| Column    | Type    | Constraints                          |
|-----------|---------|--------------------------------------|
| id        | INTEGER | PRIMARY KEY AUTOINCREMENT            |
| user_id   | INTEGER | FOREIGN KEY referencing `users(id)`  |
| task      | TEXT    | Task description                     |
| completed | BOOLEAN | Default = 0 (not completed)          |

---

## 📂 Project Structure

chapter3/
│── package.json
│── .env.example
│── README.md
└── src/
├── index.js # Entry point
├── db.js # SQLite database setup
├── routes/ # API routes
├── middleware/ # Middleware (auth, error handling)
└── controllers/ # Business logic


---

## ⚙️ Installation

1. Clone the repo:
```bash
git clone https://github.com/your-username/chapter3.git
cd chapter3


Install dependencies:

npm install


Set environment variables (.env file):

PORT=3000
JWT_SECRET=your_jwt_secret


Start the app:

npm run dev

📡 API Endpoints
Authentication
Method	Endpoint	Description
POST	/register	Create a new user
POST	/login	Login and receive JWT
Todos (JWT required)
Method	Endpoint	Description
GET	/todos	List user tasks
POST	/todos	Create a new task
PUT	/todos/:id	Update a task
DELETE	/todos/:id	Delete a task
🛠️ Main Dependencies

Express
 – Backend framework

bcryptjs
 – Password hashing

jsonwebtoken
 – JWT authentication

SQLite (node:sqlite)
 – Lightweight database

📌 Example Requests
curl -X POST http://localhost:3000/register \
-H "Content-Type: application/json" \
-d '{"username":"john","password":"123456"}'

Login
curl -X POST http://localhost:3000/login \
-H "Content-Type: application/json" \
-d '{"username":"john","password":"123456"}'

Get Todos (JWT required)
curl -X GET http://localhost:3000/todos \
-H "Authorization: Bearer YOUR_JWT_TOKEN"

🤝 Contributing

Fork the project

Create a feature branch (git checkout -b feature/my-feature)

Commit your changes (git commit -m 'Add my feature')

Push to the branch (git push origin feature/my-feature)

Open a Pull Request

📄 License

This project is licensed under the ISC License – see the LICENSE
 file for details.
