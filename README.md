
---

# 📚 StudyNotion – MERN Stack EdTech Platform

> 🎓 My Major Project from my First MERN Stack Course

StudyNotion is a fully functional **EdTech platform** built using the **MERN Stack** that allows users to create, consume, manage, and rate educational content.

This project helped me understand real-world full-stack development including authentication, REST APIs, state management, cloud storage, and deployment.

---

## 🚀 Tech Stack

### 🔹 Frontend

* React.js
* Redux Toolkit
* Tailwind CSS
* Axios
* React Router DOM

### 🔹 Backend

* Node.js
* Express.js
* MongoDB
* Mongoose
* JWT Authentication
* Bcrypt

### 🔹 Cloud & Integrations

* Cloudinary (Media Storage)
* Razorpay (Payment Gateway)
* MongoDB Atlas (Database Hosting)
* Vercel (Frontend Deployment)
* Render/Railway (Backend Deployment)

---

## 🏗️ System Architecture

The platform follows a **Client–Server Architecture**:

```
SRC (React Frontend)
        ↓
REST API (Node + Express Backend)
        ↓
MongoDB Database
        ↓
Cloudinary (Media Storage)
```

* Frontend communicates with backend via REST APIs.
* Backend handles authentication, course management, and payments.
* MongoDB stores user and course data.
* Cloudinary stores media files (images, videos).

---

## ✨ Features

### 👨‍🎓 For Students

* User Registration & Login (JWT + OTP verification)
* Browse and Search Courses
* Add to Wishlist
* Add to Cart & Checkout
* Razorpay Payment Integration
* Enroll in Courses
* Watch Course Content
* Rate and Review Courses
* Edit Profile

### 👩‍🏫 For Instructors

* Instructor Dashboard
* Create / Update / Delete Courses
* Upload Course Content
* View Insights (Students, Revenue)
* Manage Profile

### 🔐 Authentication & Security

* JWT-based Authentication
* Password Hashing using Bcrypt
* Role-Based Access Control (Student / Instructor)
* OTP Verification & Forgot Password Flow

---

## 📂 Project Structure

```
StudyNotion/
│
├── src/              # React Frontend
│
├── server/              # Node.js Backend
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   └── config/
│
└── README.md
```

---

## 🔌 REST API Overview

### 🔐 Authentication Routes

* `POST /api/auth/signup`
* `POST /api/auth/login`
* `POST /api/auth/verify-otp`
* `POST /api/auth/forgot-password`

### 📚 Course Routes

* `GET /api/courses`
* `GET /api/courses/:id`
* `POST /api/courses`
* `PUT /api/courses/:id`
* `DELETE /api/courses/:id`
* `POST /api/courses/:id/rate`

---

## 💳 Payment Flow

1. User adds course to cart
2. Backend creates Razorpay order
3. User completes payment
4. Payment verification happens on backend
5. Student is enrolled in course

---

## 🛠️ Installation & Setup

### 1️⃣ Clone Repository

```bash
git clone https://github.com/Rahul-J2133/studynotion.git
cd studynotion
```

---

### 2️⃣ Backend Setup

```bash
cd server
npm install
```

Create a `.env` file inside `server` folder:

```
PORT=4000
MONGODB_URL=your_mongodb_connection
JWT_SECRET=your_secret_key
CLOUDINARY_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_SECRET=your_secret
RAZORPAY_KEY=your_key
RAZORPAY_SECRET=your_secret
```

Run backend:

```bash
npm run dev
```

---

### 3️⃣ Frontend Setup

```bash
cd src
npm install
npm start
```

---

## 🌍 Deployment

* Frontend deployed on **Vercel**
* Backend deployed on **Render / Railway**
* Database hosted on **MongoDB Atlas**
* Media hosted on **Cloudinary**

---

## 📈 Future Improvements

* 🎯 Personalized Course Recommendations
* 📱 Mobile Application
* 🏆 Gamification (Badges, Leaderboards)
* 💬 Real-time Chat & Discussions
* 🤖 AI-Based Course Suggestions

---

## 🎓 What I Learned

* Full-stack application architecture
* REST API design
* Authentication & Authorization
* Payment gateway integration
* Cloud media management
* Production deployment
* State management using Redux
* Real-world debugging & optimization

---

## 🏁 Conclusion

StudyNotion was my **first major MERN stack project**, and it helped me build a strong foundation in full-stack development.

It simulates a real-world EdTech platform with scalable architecture and production-ready features.

---
