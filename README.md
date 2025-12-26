Spring Boot + React + WebSocket (STOMP)

A real-time chat application that enables users to communicate instantly using WebSockets.
The backend is built with Spring Boot, while the frontend is developed using React.
Messages are delivered instantly using STOMP over WebSocket, with optional persistence using MongoDB.
This project demonstrates how to build a scalable real-time messaging system using modern web technologies.
Unlike traditional REST APIs, this application uses persistent WebSocket connections to enable bi-directional, low-latency communication.

It supports:

Real-time message delivery

Chat rooms

Multiple users

Backend message handling and optional storage
Key Features
👤 User Features

Join chat rooms

Send and receive messages in real time

View live updates without page refresh

Simple and responsive UI

⚙️ System Features

Real-time communication using WebSockets

Publish–Subscribe messaging model

Room-based message broadcasting

Backend message processing

Optional database persistence

🛠️ Tech Stack
Backend
Java
Spring Boot
Spring WebSocket
STOMP Protocol
SockJS (fallback support)
Spring Data MongoDB (optional)
Frontend
React
JavaScript
HTML
CSS
Database (Optional)

MongoDB (Local or Atlas)

🧠 How It Works (Architecture)
React Client
   ↓ (WebSocket + STOMP)
Spring Boot WebSocket Server
   ↓
Message Broker (/topic)
   ↓
Subscribed Clients


Client connects using WebSocket

Subscribes to a topic (chat room)

Messages are published to the broker

All subscribed users receive messages instantly
🔐 WebSocket Flow
Client connects to /ws
Client subscribes to /topic/chat/{roomId}
Client sends message to /app/chat/{roomId}
Server processes & broadcasts message
All users receive the message in real time

⚙️ Backend Setup (Spring Boot)
1️⃣ Clone Repository
git clone https://github.com/your-username/realtime-chat-app.git
cd backend

2️⃣ Configure Application

application.properties
server.port=8080
spring.data.mongodb.uri=mongodb://localhost:27017/chatdb
3️⃣ Run Backend
mvn spring-boot:run
Backend will start at:

http://localhost:8080

⚙️ Frontend Setup (React)
1️⃣ Navigate to Frontend
cd frontend

2️⃣ Install Dependencies
npm install

3️⃣ Start React App
npm start


Frontend will start at:

http://localhost:3000

📂 Project Structure
Backend
backend/
 ├── config/        # WebSocket configuration
 ├── controller/    # Chat controllers
 ├── model/         # Message & Room models
 ├── repository/    # MongoDB repositories
 └── service/       # Business logic

Frontend
frontend/
 ├── components/    # Chat UI components
 ├── services/      # WebSocket service
 ├── App.js
 └── index.js
