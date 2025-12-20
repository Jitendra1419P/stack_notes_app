# 📝 Stack Notes App

A **modern full-stack notes application** built using the **MERN stack (MongoDB, Express, React, Node.js)**. The app focuses on simplicity, clean UI, and scalable architecture for managing notes efficiently.

---

## 🧠 Project Overview

The **Stack Notes App** is a CRUD-based full-stack web application that allows users to create, read, update, and delete notes. It follows a clean separation between frontend and backend, making it easy to maintain and extend.

**Use cases:**

-   Personal notes manager
-   CRUD practice project
-   MERN stack portfolio project
-   Base app for productivity tools

---

## ✨ Features

-   📝 Create new notes
-   ✏️ Edit existing notes
-   🗑 Delete notes
-   📄 View all saved notes
-   ⚡ Fast and responsive UI
-   🧩 Clean frontend & backend separation
-   🔁 Reusable React components

---

## 🛠 Tech Stack

| Category        | Technology            |
| --------------- | --------------------- |
| Frontend        | React                 |
| Backend         | Node.js, Express.js   |
| Database        | MongoDB               |
| Language        | JavaScript (ES6+)     |
| Styling         | CSS                   |
| Package Manager | npm                   |

---

## 📁 Project Structure

```
stack_notes_app/
│
├── backend/
│ ├── controllers/
│ ├── models/
│ ├── routes/
│ ├── middleware/
│ ├── config/
│ └── server.js
│
├── client/
│ ├── src/
│ ├── public/
│ └── package.json
│
├── .env
├── package.json
├── package-lock.json
└── README.md
```
---

---

## ⚙️ Getting Started

Follow these steps to run the project locally.

---

### 🔧 Prerequisites

Make sure you have the following installed:

- Node.js (v14 or above)
- npm or yarn
- MongoDB (local or cloud)

---

### 📥 Installation

**Clone the repository**

```bash
git clone https://github.com/Jitendra1419P/stack_notes_app.git
cd stack_notes_app
```

---

Install backend dependencies

```
cd backend
npm install
```

Install frontend dependencies

```
cd ../client
npm install
```

🔐 Environment Variables

Create a .env file inside the backend folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

## 🌐 Default URLs

Frontend: http://localhost:3000

Backend: http://localhost:5000

## 🔌 API Endpoints
Authentication
Method	Endpoint	Description
POST	/api/auth/register	Register new user
POST	/api/auth/login	Login user
Notes
Method	Endpoint	Description
GET	/api/notes	Get all notes
POST	/api/notes	Create note
GET	/api/notes/:id	Get single note
PUT	/api/notes/:id	Update note
DELETE	/api/notes/:id	Delete note

## 🧠 Usage

Register a new account

Login with valid credentials

Create and manage notes

Edit or delete notes as needed

Logout securely

## 🖼 Screenshots

Add screenshots here

![Home Page](./screenshots/home.png)
![Dashboard](./screenshots/dashboard.png)



