# CodeTesting Platform

A web-based coding platform where users can register, login, view coding problems, and submit solutions in multiple languages.

## Features

- **User Authentication**: Register and Login functionality with JWT.
- **Problem Listing**: Browse coding challenges with difficulty levels and tags.
- **Code Editor**: Integrated Monaco Editor (VS Code style) for writing code.
- **Multiple Languages**: Support for JavaScript, Python, Java, and C++.
- **Submission System**: Submit solutions and get instant feedback (Mock Judge).
- **Security**: Protected routes for authenticated users.

## Tech Stack

### Backend
- Node.js & Express
- MongoDB (Database)
- Mongoose (ODM)
- JSON Web Token (JWT) for authentication
- BCryptJS for password hashing

### Frontend
- React (Vite)
- React Router DOM
- Monaco Editor React

## Prerequisites

- [Node.js](https://nodejs.org/) installed
- [MongoDB](https://www.mongodb.com/try/download/community) installed and running locally OR a MongoDB Atlas URI.

## Installation & Setup

### 1. Clone the repository
```bash
git clone https://github.com/dineshkarthick5025/codetesting.git
cd codetesting
```

### 2. Backend Setup
Navigate to the backend folder and install dependencies:
```bash
cd backend
npm install
```

**Environment Variables:**
Create a `.env` file in the `backend` directory:
```env
PORT=5000
# For Local MongoDB
MONGO_URI=mongodb://127.0.0.1:27017/codetesting
# For MongoDB Atlas (Optional)
# MONGO_URI=your_atlas_connection_string
JWT_SECRET=your_jwt_secret_key
```

**Seed Database (Optional but Recommended):**
To populate the database with initial coding problems:
```bash
npm run data:import
```

**Run the Backend:**
```bash
npm run dev
# Server will start on http://localhost:5000
```

### 3. Frontend Setup
Open a new terminal, navigate to the frontend folder and install dependencies:
```bash
cd frontend
npm install
```

**Run the Frontend:**
```bash
npm run dev
# Frontend will start on http://localhost:5173
```

## Usage

1. Open your browser and go to `http://localhost:5173`.
2. You will be redirected to the **Login** page.
3. Click **Register** to create a new account.
4. After logging in, you will see the list of problems.
5. Click "Solve Problem" to open the editor.
6. Write your solution and click **Submit**.

## Project Structure

```
codetesting/
├── backend/            # Express Server & API
│   ├── config/         # Database connection
│   ├── controllers/    # Route controllers (Auth, Problems, Submissions)
│   ├── models/         # Mongoose models (User, Problem, Submission)
│   ├── routes/         # API routes
│   └── seeder.js       # Data seeding script
│
├── frontend/           # React Application
│   ├── src/
│   │   ├── components/ # Reusable components (ProtectedRoute)
│   │   ├── pages/      # Application pages (Home, Login, Register, SolveProblem)
│   │   └── App.jsx     # Main component with Routes
```

## License

This project is open-source.
