# Chatify

Real-time web messaging app built with Node.js, Express, MongoDB, JWT auth, and Socket.IO (`public/` frontend served directly over Express).

## Message Flow (Socket.IO and MongoDB)

```mermaid
sequenceDiagram
    participant Sender
    participant SocketServer as Socket.IO Server
    participant MongoDB
    participant Receiver

    Sender->>SocketServer: join(handle)
    SocketServer-->>Sender: online_users
    Sender->>SocketServer: private message { from, to, message }
    SocketServer->>MongoDB: Message.save()
    SocketServer-->>Sender: message_status (sent)
    SocketServer->>Receiver: private message + dbId
    SocketServer-->>Sender: message_status (delivered)
    Receiver->>SocketServer: mark_read { from, to }
    SocketServer-->>Sender: messages_read
```

## Core Features

- Real-time 1-to-1 messaging, online presence (`online_users`), and typing indicators (`typing`)
- Read receipts (`mark_read` / `messages_read`) and delete-for-everyone support (`delete_message`)
- JWT route authentication, Multer media uploads, and OTP mail setup via Nodemailer (see [`DEPLOY_GUIDE.md`](DEPLOY_GUIDE.md))
- MongoDB schemas (`User`, `Message`) managed with Mongoose

## Local Setup

```bash
git clone https://github.com/hammadrizvi-dev/Chatify.git
cd Chatify
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string_here
PORT=4000
```

Start the server:

```bash
npm run start
```

Open `http://localhost:4000` in your browser.

## Tech Stack

- Node.js and Express 5
- MongoDB and Mongoose
- Socket.IO 4
- JWT (`jsonwebtoken`), `bcrypt`, `multer`, `nodemailer`

## Author

Built by **Hammad Rizvi** ([Portfolio](https://hammadrizvi.tech/) | [Hammadrizvi346@gmail.com](mailto:Hammadrizvi346@gmail.com)).
