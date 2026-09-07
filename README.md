# Task Manager Web Application

A full-stack task management web application built with the MERN stack (MongoDB, Express, React, Node.js). Supports creating, updating, and deleting tasks, with secure JWT-based user authentication.

## Features

- User authentication with JWT (sign up, log in, protected routes)
- Create, update, and delete tasks
- RESTful API design with resource-based routing
- Secure password hashing with bcrypt

## Tech Stack

**Frontend:** React.js
**Backend:** Node.js, Express.js
**Database:** MongoDB (Mongoose)
**Auth:** JSON Web Tokens (JWT), bcrypt

## Project Structure

```
task-manager/
├── backend/          # Express API, MongoDB models, JWT auth
└── frontend/         # React client (Create React App)
```

## Running Locally

### Backend
```
cd backend
npm install
```
Create a `.env` file in `backend/` with:
```
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=5000
```
Then run:
```
npm run dev
```
The server starts on `http://localhost:5000`.

### Frontend
```
cd frontend
npm install
npm start
```
The app opens on `http://localhost:3000`.

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Log in and receive a JWT |
| GET | `/api/tasks` | Get all tasks for the logged-in user |
| POST | `/api/tasks` | Create a new task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## About this project

Built as a hands-on project to practice full-stack development fundamentals — RESTful API design, JWT authentication, and connecting a React frontend to an Express/MongoDB backend.
