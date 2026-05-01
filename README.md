# 📝 MERN Todo App

A full-stack todo application built with the MERN stack (MongoDB, Express, React, Node.js). Create, read, update, and delete tasks with a clean, responsive interface.

![alt text](image.png)

## ✨ Features

- ✅ Add new tasks
- ✏️ Mark tasks as complete/incomplete  
- 🗑️ Delete tasks
- 💾 Persistent storage with MongoDB
- 📱 Fully responsive design
- ⚡ Real-time updates without page refresh

## 🛠️ Tech Stack

- **Frontend:** React.js, CSS3
- **Backend:** Node.js, Express.js
- **Database:** MongoDB Atlas
- **HTTP Client:** Axios

## 🏃‍♂️ Run Locally

### Prerequisites
- Node.js (v14+)
- MongoDB Atlas account (free tier)

### Backend Setup

# Navigate to backend folder
cd backend

# Install dependencies
npm install

# Create .env file
echo "MONGO_URI=your_mongodb_connection_string" > .env
echo "PORT=5000" >> .env

# Start server
npm run dev

# Navigate to frontend folder
cd frontend

# Install dependencies
npm install

# Start React app
npm start