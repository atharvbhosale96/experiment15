# Task Management App

A full-stack web application built using React.js, Node.js and Express.js.
Developed for Experiment 15: Web application development, Git/GitHub integration and basic web security.

## Features

- Add a new task
- View all tasks
- Delete a task
- REST API built with Express.js
- Basic security: Helmet, CORS, rate limiting, input validation

## Tech Stack

- Frontend: React.js (Vite), Axios
- Backend: Node.js, Express.js
- Security: helmet, cors, express-rate-limit
- Version control: Git and GitHub

## Project Structure

experiment15/
- frontend/  (React app)
- backend/   (Express server)

## How to Run

### Backend

cd backend
npm install
node server.js

Server runs on http://localhost:5000

### Frontend

cd frontend
npm install
npm run dev

App runs on http://localhost:5173

## API Endpoints

| Method | Endpoint         | Description     |
|--------|------------------|-----------------|
| GET    | /api/tasks       | Get all tasks   |
| POST   | /api/tasks       | Add a new task  |
| DELETE | /api/tasks/:id   | Delete a task   |

## Author

Atharv Bhosale
