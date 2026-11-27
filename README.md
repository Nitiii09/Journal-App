# Daymark – Journal App

A full-stack journaling application designed to help users document their thoughts, maintain personal journal entries, connect with friends, and communicate through chat.

## Features

- **User Authentication:** Secure user authentication using JWT and password hashing.
- **Personal Journaling:** Create and manage personal journal entries.
- **Friend System:** Send and manage friend requests.
- **Real-Time Chat:** Communicate with friends through real-time messaging.
- **Full-Stack Architecture:** Separate frontend and backend applications.

## Tech Stack

**Frontend**
- React
- Vite
- JavaScript
- CSS

**Backend**
- Node.js
- Express.js
- MongoDB
- Mongoose
- Socket.IO
- JSON Web Tokens (JWT)
- bcryptjs

## Project Structure

```text
Journal-App/
├── backend/
│   ├── src/
│   ├── package.json
│   └── API_DOCUMENTATION.md
├── frontend/
│   ├── src/
│   ├── package.json
│   └── ...
├── Daymark.postman_collection.json
└── README.md
```

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database
- Git

### 1. Clone the repository

```bash
git clone https://github.com/Nitiii09/Journal-App.git
cd Journal-App
```

### 2. Setup the Backend

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=your_token_expiry
```

Start the backend:

```bash
npm run dev
```

### 3. Setup the Frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed by Vite in your browser.

## API Documentation

Refer to `backend/API_DOCUMENTATION.md` for backend API details.

A Postman collection is also included in the repository.

## Security

- Keep environment variables and credentials private.
- Never commit `.env` files or database credentials.
- Use `.env.example` to document required environment variables without exposing secrets.

## Author

**Nitish**

GitHub: [@Nitiii09](https://github.com/Nitiii09)

Project Repository: [Journal-App](https://github.com/Nitiii09/Journal-App)
## Screenshots

### Login
![Daymark Login](Screenshots/login.png)

### Sign Up
![Daymark Signup](Screenshots/signup.png)



