MERN Task Manager Application

Project Overview: 
TaskFlow is a full stack task management web application built using the MERN stack. It allows users to register, log in securely, and manage daily tasks with add, edit, and delete functionality. The application uses JWT authentication and MongoDB Atlas for data storage. The frontend is developed using React and the backend is built with Node.js and Express.
Features:
-User registration and login with JWT authentication
-Secure password hashing using bcrypt
-Add, edit, and delete personal tasks
-Protected API routes using middleware
-Tasks stored in MongoDB Atlas
-Modern responsive user interface
-Deployed backend on Render and frontend on Vercel

Technologies Used:
-Frontend
-React
-Vite
-Axios
-React Router DOM
-CSS

Backend
-Node.js
-Express.js
-MongoDB Atlas
-Mongoose
-JWT
-bcryptjs

How to Run the Project Locally
Step 1: Clone the repository
-git clone <your-repo-link>
Step 2: Setup Backend
-cd server
-npm install
-Create a .env file inside server folder and add
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
-Run the backend
-pm run dev
-Server will run on http://localhost:5000
Step 3: Setup Frontend
-Open new terminal
-cd client
-npm install
-Create a .env file inside client folder and add
VITE_API_URL=http://localhost:5000/api
-Run the frontend
-npm run dev
-Frontend will run on http://localhost:5173

API Endpoints
-POST /api/auth/register
-POST /api/auth/login
-GET /api/tasks
-POST /api/tasks
-PUT /api/tasks/:id
-DELETE /api/tasks/:id

Deployment Steps:
-Backend Deployment on Render
-Push code to GitHub
-Create new Web Service in Render
-Select server as root directory
-Build command npm install
-Start command node server.js
-Add environment variables MONGO_URI, JWT_SECRET, PORT
-Deploy and copy the Render URL

Frontend Deployment on Vercel
-Push client code to GitHub
-Create new project in Vercel
-Add environment variable
-VITE_API_URL=https://your-render-backend-url/api
-Deploy project

Usage:
-Register a new account
-Login using registered credentials
-Add tasks using the plus button
-Edit or delete tasks from the dashboard
-Logout when finished
