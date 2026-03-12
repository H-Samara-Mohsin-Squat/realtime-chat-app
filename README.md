# Real-Time Chat Application

A full-stack real-time messaging application that enables users to communicate instantly using WebSockets.  
Built with modern technologies including Next.js, TypeScript, Node.js, Socket.IO, and MongoDB.

---

## Features

- Real-time messaging using WebSockets
- User authentication with JWT
- Online users presence tracking
- Message history stored in MongoDB
- Typing indicators
- Responsive UI
- Secure backend APIs
- Scalable project architecture

---

## Tech Stack

### Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- Socket.IO Client
- Axios

### Backend
- Node.js
- Express.js
- Socket.IO
- MongoDB
- JWT Authentication
- Bcrypt

---

## Architecture

```
Client (Next.js)
       |
       | REST APIs
       |
Backend (Node.js + Express)
       |
       | WebSockets (Socket.IO)
       |
MongoDB Database
```

---

## Project Structure

### Backend

```
chat-backend
│
├── config
├── controllers
├── middleware
├── models
├── routes
├── socket
└── server.js
```

### Frontend

```
chat-frontend
│
├── app
├── components
├── hooks
├── services
├── store
└── utils
```

---

## Installation

### Clone the repository

```
git clone https://github.com/yourusername/realtime-chat-app.git
```

---

### Backend Setup

```
cd chat-backend
npm install
```

Create `.env`

```
PORT=5000
MONGO_URI=your_mongodb_connection
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:3000
```

Run server

```
npm run dev
```

---

### Frontend Setup

```
cd chat-frontend
npm install
```

Create `.env.local`

```
NEXT_PUBLIC_API_URL=http://localhost:5000
NEXT_PUBLIC_SOCKET_URL=http://localhost:5000
```

Run frontend

```
npm run dev
```

---

## Future Improvements

- Message reactions
- File sharing
- Group chats
- Message read receipts
- Push notifications

---

## Author

**Samara Mohsin**

Software Engineer | Frontend Developer  
React | Next.js | TypeScript | Web Development
