# 🚀 Express CRUD API Project

A simple and beginner-friendly **Express.js CRUD API** built using Node.js.  
This project helps you understand how backend APIs work in real-world applications.

---

## 📖 What This Project Covers

- 🔹 CRUD Operations (Create, Read, Update, Delete)  
- 🔹 REST API Design  
- 🔹 Routing in Express  
- 🔹 Middleware usage  
- 🔹 API Testing using Postman / Thunder Client  

---

## ✨ Features

✔️ Create a new user  
✔️ Fetch all users (with optional filtering)  
✔️ Get a specific user by ID  
✔️ Update user data (PUT & PATCH)  
✔️ Delete a user  
✔️ Custom logging middleware  
✔️ Clean and easy-to-understand code  

---

## 🛠️ Tech Stack

- **Node.js**
- **Express.js**
- **Nodemon** (for development)

---

## 📂 Project Structure

express-js-tutorial/
│
├── src/
│ └── index.js
│
├── package.json
└── README.md


---

## 🍴 Setup Guide (Fork → Run)

### 1️⃣ Fork the Repository
Click the **Fork** button (top-right of this page).

---

### 2️⃣ Clone Your Repository
```bash
git clone https://github.com/YOUR-USERNAME/express-js-tutorial.git
cd express-js-tutorial
npm init -y
npm install
npm install --save-dev nodemon
npm start
```

## 🧪 API Testing (Postman / Thunder Client)

### 🔹 Option 1: Postman

Download & install Postman  
Open the app  
Click on **New Request**  
Enter the API URL and select the HTTP method  

#### 📌 Example Requests:
GET http://localhost:3000/api/users  
GET http://localhost:3000/api/users/1  
POST http://localhost:3000/api/users  
PUT http://localhost:3000/api/users/1  
PATCH http://localhost:3000/api/users/1  
DELETE http://localhost:3000/api/users/1  
