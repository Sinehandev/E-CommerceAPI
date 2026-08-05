# 🛒 E-Commerce REST API

[![Node.js](https://img.shields.io/badge/Node.js-18-green)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-4-black)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-green)](https://www.mongodb.com/)
[![License](https://img.shields.io/badge/License-MIT-blue)](./LICENSE)

🚀 **Live Demo:** https://e-commerceapi-8q7r.onrender.com/

Short, production-ready e-commerce backend built with Node.js, Express and MongoDB. Implements authentication, role-based authorization, product management, orders and reviews with secure practices and deployment-ready configuration.

---

Highlights

- ✔ JWT Authentication (HTTP-only cookies)
- ✔ Role-based Authorization (admin / user)
- ✔ Product CRUD + image upload
- ✔ Reviews & Ratings
- ✔ Order management
- ✔ MVC-style controllers, models and routes
- ✔ Deployed on Render

Quick stats

- 30+ API endpoints
- 4 major modules: Auth, Products, Orders, Reviews
- Production deployment (Render)

## Architecture

Client → REST API → Express → Controllers → Services/Models → MongoDB

```
Client
  ↓
REST API (Express)
  ↓
Controllers → Middleware → Services
  ↓
Mongoose Models
  ↓
MongoDB
```

## Installation (1–2 minutes)

Prerequisites: Node.js v14+, npm, MongoDB (Atlas or local)

```bash
git clone https://github.com/Sinehandev/E-CommerceAPI.git
cd E-CommerceAPI
npm install
cp .env.example .env
npm run dev
```

Open: http://localhost:5000 (or configured PORT)

## What this project includes (Recruiter-friendly)

- Authentication + secure cookies
- Role-based access control (Admin endpoints)
- Product CRUD with image handling
- Order lifecycle management
- Review system with rating aggregation
- Centralized error handling and input validation
- Logging (morgan) and async error support

## What I learned

- Designing RESTful APIs and resource modeling
- JWT-based authentication and secure, HTTP-only cookies
- Role-based authorization patterns
- MongoDB schema design with Mongoose
- Error handling and input validation in Express
- Deploying a Node.js app on Render

## Quick Usage Examples

Register
```bash
curl -X POST http://localhost:5000/api/v1/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"John","email":"john@example.com","password":"Password123!"}'
```

List Products
```bash
curl http://localhost:5000/api/v1/products
```

Create Product (Admin)
```bash
curl -X POST http://localhost:5000/api/v1/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -d '{"name":"Product","price":99.99,"category":"Electronics"}'
```

For full API reference, see the API Endpoints section below.

## API Endpoints (short)

- Auth: /api/v1/auth (register, login, logout, me)
- Products: /api/v1/products (list, get, create*, update*, delete*)
- Orders: /api/v1/orders (create, list, get)
- Reviews: /api/v1/reviews (create, list, update, delete)

(* = admin only)

## Environment (essential)

Create a `.env` with the following minimal variables:

```
PORT=5000
NODE_ENV=development
MONGO_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/ecommerce
JWT_SECRET=your_secret_key
JWT_LIFETIME=7d
MAX_FILE_SIZE=5242880
```

(Recruiters don't need the parameter descriptions — these are standard.)

## Project structure

```
E-CommerceAPI/
├── config/
├── controllers/
├── models/
├── routes/
├── middleware/
├── server.js
└── README.md
```

## Screenshots / Examples

(Replace these placeholders with real screenshots in `/docs` or `/assets`)

- Postman collection overview: docs/postman.png
- Example API response: docs/response.png
- MongoDB collections snapshot: docs/mongo.png

## Deployment

Deployed on Render: https://e-commerceapi-8q7r.onrender.com/

To deploy yourself: connect repo to Render, set environment variables and use `npm start` as the start command.

## Contributing

Contributions welcome — fork, branch, PR. See CONTRIBUTING.md (or open an issue).

## License

MIT — see LICENSE

---

For full technical details, expanded API documentation, and complete environment descriptions, see the extended README below (kept in the repository for maintainers). If you'd like, I can create a shorter README.md for the repo root and move the long-form documentation to docs/README_FULL.md. 
