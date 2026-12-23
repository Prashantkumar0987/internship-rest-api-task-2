# Internship REST API – Task 2

A RESTful API built using **Node.js, Express.js, and SQLite** to manage internship records with persistent database storage.

## Project Overview

This project provides a backend REST API for managing internship listings. It supports creating, retrieving, updating, and deleting internship records.

The API includes input validation, pagination, SQLite database integration, and sample seed data.

## Technologies Used

- Node.js
- Express.js
- SQLite
- Better-SQLite3
- JavaScript
- REST API
- Git & GitHub

## Project Structure

```text
internship-rest-api-task-2/
│
├── database/
│   ├── db.js
│   └── schema.sql
│
├── routes/
│   └── internships.js
│
├── .gitignore
├── package.json
├── package-lock.json
├── seed.js
└── server.js
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/Prashantkumar0987/internship-rest-api-task-2.git
```

### 2. Navigate to the project directory

```bash
cd internship-rest-api-task-2
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
PORT=5000
NODE_ENV=development
DATABASE_PATH=./internships.db
```

### 5. Seed sample data

```bash
npm run seed
```

### 6. Start the server

```bash
npm start
```

Development mode:

```bash
npm run dev
```

Server runs at:

`http://localhost:5000`

## API Endpoints

Base URL: `http://localhost:5000/api/internships`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/internships` | Get all internships |
| GET | `/api/internships/:id` | Get internship by ID |
| POST | `/api/internships` | Create internship |
| PUT | `/api/internships/:id` | Update internship |
| DELETE | `/api/internships/:id` | Delete internship |
| GET | `/api/health` | Check API and database health |

## Pagination

The GET endpoint supports pagination.

Example:

```http
GET /api/internships?page=1&limit=5
```

- `page`: Page number
- `limit`: Number of records per page
- Default page: 1
- Default limit: 10
- Maximum limit: 100

## Sample POST Request

```json
{
  "title": "Frontend Developer Intern",
  "company": "Tech Solutions",
  "domain": "Web Development",
  "location": "Remote",
  "work_mode": "Remote",
  "description": "Work on frontend development projects.",
  "stipend": "5000",
  "duration": "3 Months",
  "skills": "HTML, CSS, JavaScript, React"
}
```

## Validation

- Required fields are validated.
- Optional fields are type-checked.
- Work mode accepts Remote, Hybrid, and On-site.
- Invalid requests return appropriate error responses.

## Database

SQLite is used for persistent storage.

The database schema includes:

- id
- title
- company
- domain
- location
- work_mode
- description
- stipend
- duration
- skills
- created_at
- updated_at

The database is automatically initialized using the SQL schema when the server starts.

## Testing

The API endpoints were tested using Postman, including:

- GET all internships
- GET internship by ID
- POST new internship
- PUT update internship
- DELETE internship
- Pagination
- Input validation

## Health Check

```http
GET http://localhost:5000/api/health
```

Returns the API and database health status.

## Author

**Prashant Kumar**

GitHub: [Prashantkumar0987](https://github.com/Prashantkumar0987)

---

**Task:** EdVyro – Task 2: REST API and Persistent Data
