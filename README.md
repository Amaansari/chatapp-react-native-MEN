
# 📱 Real-Time Chat App (React Native + Node.js + Socket.IO)

This is a simple **1:1 real-time chat application** built with:
- **Frontend:** React Native (Expo)
- **Backend:** Node.js (Express + Socket.IO)
- **Database:** MongoDB (Atlas)

Deployed backend on **Render.com**.

---

## 🚀 Features (MVP)
- ✅ JWT Authentication (Register & Login)
- ✅ User list (with online/offline status)
- ✅ Real-time 1:1 messaging (Socket.IO)
- ✅ Messages stored in MongoDB
- ✅ Typing indicator
- ✅ Read receipts (✓)
- ✅ Home shows users (last message + unread count)
- ✅ Chat screen (scrollable, typing indicator, ticks)

---

## 📂 Project Structure
```
/server
  ├── index.js        # Backend entry point
  ├── package.json
  ├── .env            # MongoDB URI + JWT secret

/mobile
  ├── App.js          # React Native frontend
  ├── package.json
```

---

## ⚙️ Backend Setup (Node.js + Express + Socket.IO)
1. Clone repo:
   ```bash
   git clone https://github.com/your-username/chat-app.git
   cd chat-app/server
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create **.env** file in `/server`:
   ```env
   MONGO_URI=your-mongodb-atlas-url
   JWT_SECRET=your-secret-key
   PORT=5000
   ```

4. Run server locally:
   ```bash
   node index.js
   ```

5. Or deploy backend to **Render.com** (already deployed in this project).

---

## 📱 Frontend Setup (React Native with Expo)
1. Navigate to mobile project:
   ```bash
   cd ../mobile
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Update backend URL inside `App.js`:
   ```js
   const API_URL = "https://your-render-backend.onrender.com";
   ```

4. Start Expo project:
   ```bash
   npx expo start
   ```

5. Scan QR code in Expo Go app on your device.

---

## 🔌 API Endpoints
### Auth
- `POST /auth/register` → Register new user
- `POST /auth/login` → Login user, returns JWT

### Users
- `GET /users` → Get all users with online/offline status

### Messages
- `GET /conversations/:id/messages?userId=123` → Get chat history

---

## 🔌 Socket.IO Events
| Event            | Payload                  | Description                |
|------------------|--------------------------|----------------------------|
| `message:send`   | `{from,to,text}`         | Send new message           |
| `message:new`    | `{message}`              | Receive new message        |
| `typing:start`   | `{from,to}`              | Show typing indicator      |
| `typing:stop`    | `{from,to}`              | Stop typing indicator      |
| `message:read`   | `{msgId}`                | Mark message as read       |
| `user:online`    | `{userId}`               | User came online           |
| `user:offline`   | `{userId}`               | User went offline          |

---

## 👥 Sample Users
You can register new accounts, or use these test accounts (if pre-seeded):

```
username: Amaan Ansari
password: 123456

username: John Doe
password: 123456
```

---

## 📝 License
MIT License © 2025 Amaan Ansari
