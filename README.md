# Products REST API (Week 5)

A RESTful API built with Node.js, Express, and MongoDB for managing products, connected to the Week 4 React frontend.

## Setup & Run Instructions

1. Install dependencies:
   ```bash
   npm install
   ```
2. Create a `.env` file in the root directory and add your MongoDB connection string:
   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   ```
3. Start the server:
   ```bash
   npm run dev
   ```
   *(or `node server.js`)*

## API Routes

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/products` | Get all products |
| `GET` | `/products/:id` | Get a single product by ID |
| `POST` | `/products` | Create a new product |
| `PUT` | `/products/:id` | Update a product by ID |
| `DELETE` | `/products/:id` | Delete a product by ID |