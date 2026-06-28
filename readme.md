# Products CRUD REST API

This is a complete CRUD REST API for Products built using Node.js, Express.js, MongoDB, and Mongoose.

## Features

* Create a new product
* Get all products
* Get a single product by ID
* Update a product by ID
* Delete a product by ID
* MongoDB database connection using Mongoose
* Environment variables using dotenv
* Proper folder structure with routes, controllers, and models
* Tested using Postman

## Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* dotenv
* nodemon
* Postman

## Folder Structure

```txt
products-api/
├── controllers/
│   └── productController.js
├── models/
│   └── Product.js
├── routes/
│   └── productRoutes.js
├── .env.example
├── .gitignore
├── package-lock.json
├── package.json
├── README.md
└── server.js
```

## API Endpoints

| Method | Endpoint          | Description          |
| ------ | ----------------- | -------------------- |
| GET    | /api/products     | Get all products     |
| POST   | /api/products     | Create a new product |
| GET    | /api/products/:id | Get a single product |
| PUT    | /api/products/:id | Update a product     |
| DELETE | /api/products/:id | Delete a product     |

## Product Sample JSON

```json
{
  "name": "Laptop",
  "price": 85000,
  "category": "Electronics",
  "stock": 10,
  "description": "Dell business laptop"
}
```

## Environment Variables

Create a `.env` file in the root folder and add:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
```

## Run Project

Install dependencies:

```bash
npm install
```

Start the server:

```bash
npm run dev
```

Server will run on:

```txt
http://localhost:5000
```

## Test Result

All 5 CRUD endpoints were tested successfully using Postman.

## GitHub Repository

This project is created as part of Week 1 Review and Test task for Express.js, MongoDB, and REST API practice.