# ChatFusion 🤖💬

A full-stack chat web application built with React (Vite) on the frontend and Node.js/Express on the backend, with MongoDB for persisting conversation history. ChatFusion currently uses a rule-based response engine (keyword/phrase matching) rather than a third-party LLM API — the architecture is built so a real AI provider (OpenAI, Gemini, etc.) can be dropped in later with minimal changes.

---

## ✨ Features

- **Chat UI** — Clean, dark-themed single-page chat interface built with React + Tailwind CSS
- **REST API** — Single Express endpoint (`POST /bot/v1/message`) handles the request/response cycle
- **Persistent History** — Every user message and bot reply is saved to MongoDB (`User` and `Bot` collections)
- **Async Requests** — Axios handles communication between frontend and backend
- **Loading State** — "Bot is typing…" indicator while awaiting a response
- **Keyword-Based Responses** — ~50 pre-written Q&A pairs (greetings, tech definitions, interview-prep answers) matched via normalized string lookup, with a graceful fallback message for unrecognized input

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, Tailwind CSS, react-icons |
| Backend | Node.js, Express 5 |
| Database | MongoDB (Mongoose) |
| HTTP Client | Axios |
| Deployment | Render (backend) |

---

## 🏗️ Architecture

```
┌──────────────┐   POST /bot/v1/message   ┌──────────────┐   Mongoose    ┌───────────┐
│    React     │ ───────── Axios ───────► │   Express    │ ────────────► │  MongoDB  │
│  (Bot.jsx)   │ ◄──── JSON response ───  │  index.js    │ ◄──────────── │           │
└──────────────┘                          └──────────────┘               └───────────┘
                                                  │
                                                  ▼
                                        botResponses lookup table
                                     (keyword match → canned reply)
```

**Flow:**
1. User types a message in `Bot.jsx` and hits Send/Enter.
2. Frontend POSTs `{ text }` to `/bot/v1/message`.
3. Backend's `Message` controller normalizes the text (lowercase, trim), saves it as a `User` document, looks it up in a static `botResponses` object, saves the matched (or fallback) reply as a `Bot` document, and returns both.
4. Frontend appends the user message and bot reply to the chat window.

---

## 📂 Project Structure

```
chatfusion/
├── backend/
│   ├── controllers/
│   │   └── chatbot.message.js   # Core logic: normalize input, match response, save to DB
│   ├── models/
│   │   ├── user.model.js        # Schema for user messages
│   │   └── bot.model.js         # Schema for bot replies
│   ├── routes/
│   │   └── chatbot.route.js     # POST /message
│   ├── index.js                 # App entry: Express setup, MongoDB connection, CORS
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── component/
│   │   │   └── Bot.jsx          # Chat UI: message list, input, Axios calls
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- A MongoDB connection string (local instance or MongoDB Atlas)

### 1. Clone the repository
```bash
git clone https://github.com/ujjavalmishra718-cell/chatfusion.git
cd chatfusion
```

### 2. Backend setup
```bash
cd backend
npm install
```

Create a `.env` file in `backend/` 
PORT=3000
MONGO_URI=your_mongodb_connection_string
```

Run the server:
```bash
npm start
```

### 3. Frontend setup
```bash
cd ../frontend
npm install
npm run dev
```

Update the API URL in `src/component/Bot.jsx` to point to your local backend (`http://localhost:3000/bot/v1/message`) or your deployed one.

### 4. Open the app
Visit the URL Vite prints (typically `http://localhost:5173`).

---

## 🧠 Key Engineering Decisions

- **Why MongoDB?** Chat messages are simple, schema-light documents (sender, text, timestamp) — a good fit for MongoDB's flexible document model over a rigid relational schema.
- **Two collections (`User`, `Bot`) instead of one:** Keeps sender-specific validation simple (e.g. `enum: ["user"]` on the user schema) and makes it easy to query/analyze either side of the conversation independently.
- **Rule-based matching first:** Starting with a static lookup table kept the initial version dependency-free and fast to ship, while the request/response contract (`{ text } → { userMessage, botMessage }`) is already shaped so a real LLM call can replace the lookup without changing the frontend.

---

## 🔮 Planned Improvements

- [ ] Replace keyword matching with a real LLM API (OpenAI/Gemini) for open-ended conversation
- [ ] Fuzzy/partial matching instead of exact-string lookup, so typos and rephrasing still get a relevant reply
- [ ] Per-user chat history (currently all messages are stored globally, with no user/session association)
- [ ] Authentication (JWT)

---

## 👤 Author

**Ujjaval Mishra**
[GitHub](https://github.com/ujjavalmishra718-cell)
