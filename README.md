# Bookstore API

A beginner-friendly RESTful API for managing books in a bookstore. This project demonstrates CRUD operations using **Node.js**, **Express.js**, and **MongoDB (Mongoose)**.

## Project Overview

This API allows clients to:
- Create a new book
- Fetch all books
- Fetch a single book by ID
- Update a book by ID
- Delete a book by ID

Each book includes:
- `title`
- `author`
- `price`
- `isbn` (unique)
- `publishedDate`

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- dotenv
- nodemon (development)

## Folder Structure

```text
bookstore-api/
├── app.js
├── config/
│   └── db.js
├── controllers/
│   └── bookController.js
├── models/
│   └── Book.js
├── routes/
│   └── bookRoutes.js
├── .env
├── .env.example
├── package.json
└── README.md
```

## Setup and Run Locally

1. Clone the repository and navigate into it.
2. Install dependencies:
   ```bash
   npm install
   ```
3. Create environment file:
   ```bash
   cp .env.example .env
   ```
4. Update `MONGO_URI` in `.env`.
5. Run the server:
   ```bash
   npm run dev
   ```

The API starts on `http://localhost:5000` by default.

## Environment Variables

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/bookstore
```

## API Endpoints

Base URL: `http://localhost:5000`

### 1) Create a Book
- **Method:** `POST`
- **Endpoint:** `/books`
- **Body:**
  ```json
  {
    "title": "Atomic Habits",
    "author": "James Clear",
    "price": 20,
    "isbn": "1234567890",
    "publishedDate": "2018-10-16"
  }
  ```
- **Success Response:** `201 Created`

### 2) Get All Books
- **Method:** `GET`
- **Endpoint:** `/books`
- **Success Response:** `200 OK`

### 3) Get Book by ID
- **Method:** `GET`
- **Endpoint:** `/books/:id`
- **Success Response:** `200 OK`
- **Not Found:** `404 Not Found`

### 4) Update Book by ID
- **Method:** `PUT`
- **Endpoint:** `/books/:id`
- **Body (example):**
  ```json
  {
    "price": 25
  }
  ```
- **Success Response:** `200 OK`

### 5) Delete Book by ID
- **Method:** `DELETE`
- **Endpoint:** `/books/:id`
- **Success Response:** `200 OK`

## Sample Responses

### Create Book (201)
```json
{
  "_id": "67cdff1af97c0f2895c8b32e",
  "title": "Atomic Habits",
  "author": "James Clear",
  "price": 20,
  "isbn": "1234567890",
  "publishedDate": "2018-10-16T00:00:00.000Z",
  "createdAt": "2026-03-09T10:30:18.323Z",
  "updatedAt": "2026-03-09T10:30:18.323Z",
  "__v": 0
}
```

### Validation Error (400)
```json
{
  "message": "ISBN must be unique"
}
```

## Testing with Postman

Import these requests into Postman and test using the endpoint list above:
- `POST /books`
- `GET /books`
- `GET /books/:id`
- `PUT /books/:id`
- `DELETE /books/:id`

## Notes

- Ensure MongoDB is running locally or use MongoDB Atlas.
- `isbn` is unique by schema design.
- The project is structured using route-controller-model separation for readability.
