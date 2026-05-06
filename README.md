# Home Key Reality

A full-stack real estate platform built for discovering properties in Bangalore. It features property listings, an admin dashboard, contact forms, and robust API endpoints with built-in security and rate-limiting.

## Project Structure

This repository is divided into logical components:
- `/frontend` - Contains the pure HTML, CSS, and Vanilla JavaScript UI files.
- `/backend` - A robust Express.js / Node.js backend using MongoDB for data persistence.
- `/data` - Static and legacy JSON/CSV data files for reference.

## Tech Stack

*   **Frontend**: HTML5, CSS3 (Custom Design System), Vanilla JS (Fetch API)
*   **Backend**: Node.js, Express.js
*   **Database**: MongoDB (Atlas) + Mongoose
*   **Security**: Helmet, Express Rate Limit, XSS-Clean, Mongo Sanitize
*   **Authentication**: JSON Web Tokens (JWT), bcryptjs

## Running Locally

### 1. Prerequisites
- [Node.js](https://nodejs.org/en/) installed on your machine
- A MongoDB cluster or local MongoDB instance

### 2. Backend Setup
Navigate into the backend directory and install the required packages:
```bash
cd backend
npm install
```

Configure your environment variables by creating a `.env` file in the `/backend` folder:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the application:
```bash
npm start
```

### 3. Frontend
Because the backend serves the frontend statically, simply navigating to `http://localhost:5000` in your browser will display the beautiful Home Key Reality UI natively. No separate frontend build step is required!

## Deployment
This project is configured to be deployed easily on platforms like **Render.com** as a single Web Service. Set your root directory to `backend`, your build command to `npm install`, and your start command to `npm start`.

---
*Developed with ❤️ for the Bangalore Real Estate Market.*
