# 🛒 E-Commerce REST API

[![Node.js](https://img.shields.io/badge/Node.js-18-green)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-black)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-green)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)

# 🛒 E-Commerce REST API

A production-ready **RESTful E-Commerce Backend API** built with **Node.js, Express.js, and MongoDB**. This project demonstrates authentication, authorization, secure API development, and scalable backend architecture.

## 🚀 Live Demo

🌐 https://e-commerceapi-8q7r.onrender.com/

## 📖 API Documentation

📄 https://e-commerceapi-8q7r.onrender.com/

---

# ✨ Features

- 🔐 JWT Authentication
- 🍪 HTTP-only Cookie Authentication
- 👥 Role-Based Authorization (Admin/User)
- 🛍 Product CRUD Operations
- 📦 Order Management
- ⭐ Product Reviews & Ratings
- 🔒 Password Hashing using bcrypt
- 📤 Image Upload Support
- ✅ Input Validation
- ⚠️ Centralized Error Handling
- 📊 Request Logging using Morgan
- 🗂 MongoDB with Mongoose ODM

---

# 🛠 Tech Stack

### Backend

- Node.js
- Express.js

### Database

- MongoDB
- Mongoose

### Authentication

- JWT
- bcrypt

### Middleware

- cookie-parser
- express-async-errors
- morgan
- cors
- helmet
- express-rate-limit
- express-fileupload

---

# 📂 Project Structure

```text
E-CommerceAPI
│
├── controllers
├── db
├── middleware
├── models
├── routes
├── utils
├── public
├── errors
│
├── app.js
├── package.json
└── README.md
```

---

# 🔑 Core Modules

### Authentication

- Register User
- Login User
- Logout User

### Users

- Get Current User
- Update Profile
- Update Password
- Admin User Management

### Products

- Create Product
- Update Product
- Delete Product
- Product Listing
- Product Details

### Orders

- Create Order
- View Orders
- Update Order Status
- Cancel Orders

### Reviews

- Create Review
- Update Review
- Delete Review
- View Reviews

---

# 🔐 Authentication Flow

1. User registers.
2. Password is encrypted using bcrypt.
3. User logs in.
4. JWT token is generated.
5. Token is stored in an HTTP-only cookie.
6. Protected routes verify the JWT before granting access.

---

# ⚙ Environment Variables

Create a `.env` file.

```env
PORT=5000

MONGO_URI=YOUR_MONGODB_URI

JWT_SECRET=YOUR_SECRET

JWT_LIFETIME=7d

NODE_ENV=development
```

---

# 🚀 Installation

Clone the repository

```bash
git clone https://github.com/Sinehandev/E-CommerceAPI.git
```

Go inside the project

```bash
cd E-CommerceAPI
```

Install dependencies

```bash
npm install
```

Run development server

```bash
npm run dev
```

Production

```bash
npm start
```

---

# 📸 API Documentation

The project includes interactive API documentation generated using **docgen**.

Features include:

- Endpoint descriptions
- Request examples
- Response examples
- Required headers
- Authentication details

---

# 🌍 Deployment

Hosted on **Render**

Live API

https://e-commerceapi-8q7r.onrender.com/

---

# 📈 What I Learned

During this project I gained practical experience with:

- REST API Design
- MVC Architecture
- Authentication & Authorization
- MongoDB Data Modeling
- Error Handling
- Security Best Practices
- HTTP-only Cookies
- API Documentation
- Backend Deployment
- Git & GitHub Workflow

---

# 📌 Future Improvements

- PostgreSQL Support
- Docker Containerization
- Redis Caching
- AWS Deployment
- CI/CD using GitHub Actions
- Unit & Integration Testing

---

# 👨‍💻 Author

**Sinehan A**

GitHub:
https://github.com/Sinehandev

---

# ⭐ If you found this project useful, consider giving it a star!
