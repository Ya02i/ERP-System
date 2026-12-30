# Cloud-Based School ERP System

A web-based School ERP System designed to simplify school administration and provide students with easy access to their academic information through a centralized platform.

## ✨ Project Highlights

- **Role-Based Access:** Separate access for Admin and Student.
- **Student Management:** Manage student records and information.
- **Attendance Management:** Maintain and track student attendance.
- **Fee Management:** Manage student fee records.
- **Result Management:** Maintain and access academic results.
- **Announcements:** Share important school updates.
- **Centralized Database:** Store and manage application data using MongoDB.

## 📸 Application Screenshots

### Landing Page
![Landing Page](screenshots/landing%20page.png)

### Authentication
![Admin Login Page](screenshots/Admin%20Login.png)

### Admin Dashboard
![Admin Dashboard](screenshots/Admin%20Dashboard.png)

### Student Management
![Student Records](screenshots/Admin%20Student%20Records.png)

### Student Sign Up
![Add New Student](screenshots/Student%20Sign%20up.png)

### Student Dashboard
![Student Dashboard](screenshots/Student%20Dashboard.png)

### Student Attendance Dashboard
![Student Attendance Dashboard](screenshots/Student%20Attendance.png)
---

## 🛠️ Technology Stack

- **Frontend:** React.js, Tailwind CSS, Vite
- **Backend:** Node.js, Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Version Control:** Git and GitHub

## 📋 Prerequisites

Make sure you have the following installed:
- Node.js (LTS version)
- npm
- MongoDB Atlas Account or local MongoDB 
- Git

## 🚀 Local Installation & Setup

1. Clone the Repository

git clone YOUR_GITHUB_REPOSITORY_URL
 
cd CBSERP_System-main

2. Configure MongoDB Atlas

- Create an account on MongoDB Atlas.
- Create a cluster.
- Create a database user with a username and password.
- Add your IP address under Network Access.
- Copy your MongoDB connection string.

3. Configure Backend

- Navigate to the backend directory:

cd backend

npm install
- Create a .env file inside the backend folder.
- Add the required environment variables:

PORT=5000

MONGO_URI=your_mongodb_atlas_connection_string

JWT_SECRET=your_secret_key

Replace the placeholder values with your actual configuration. Use the exact variable names expected by the application.

4. Start the Backend

npm start

5. Configure and Start Frontend

- Open a new terminal:

cd frontend
npm install
npm run dev

6. Access the Application

- Open the local URL displayed by Vite in your browser.

The frontend and backend will run locally, while MongoDB Atlas will host the database.

## ☁️ Vercel Deployment

The application is deployed on Vercel using two separate projects connected to the same GitHub repository.

### Backend Deployment
- **Platform:** Vercel
- **Root Directory:** `backend`
- **Framework:** Express
- Environment variables are configured through Vercel Project Settings.
- API health endpoint: `https://your-backend-url.vercel.app/api/health`

### Frontend Deployment
- **Platform:** Vercel
- **Root Directory:** `frontend`
- **Framework:** Vite
- **Build Command:** `npm run build`
- **Output Directory:** `dist`
- The `VITE_API_URL` environment variable connects the frontend to the deployed backend.


## 🔐 Environment Variables

Keep your environment variables and credentials private.
- Configure your own MongoDB Atlas connection string.
- Use a secure JWT secret.
- Refer to .env.example for the required configuration variables.

