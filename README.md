# UniMate Frontend 💻

Frontend interface for the UniMate AI-powered University Assistant

---

## 📌 Overview

This is the frontend of **UniMate**, a chatbot-based system that helps students access university information like attendance, results, faculty location, and more through a simple chat interface.

It communicates with a FastAPI backend to fetch real-time data.

---

## ⚙️ Tech Stack

- **Next.js**
- **React**
- **JavaScript**
- REST API integration

---

## 🚀 Features

- 💬 Chat-based interface
- 📊 View attendance (OTP-based)
- 📚 Subject-wise attendance
- 📈 View results
- 🏫 Free classroom detection
- 👨‍🏫 Faculty tracking
- 📅 Holiday information

---

## 🛠️ Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/ISAAC3shaze/FRONTEND-UNIMATE.git
cd FRONTEND-UNIMATE
```

---

### 2. Install dependencies

```bash
npm install
```

---

### 3. Configure environment

Create a `.env.local` file:

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

---

### 4. Run the development server

```bash
npm run dev
```

Open in browser:

```text
http://localhost:3000
```

---

## 🔗 Backend Repository

👉 https://github.com/ISAAC3shaze/unimate

---

## 📂 Project Structure

```
frontend/
│
├── app/                # Pages & routing
├── components/         # UI components
├── public/             # Static assets
├── styles/             # Styling
│
├── package.json
└── README.md
```

---

## ⚠️ Notes

- Backend must be running before using the frontend
- Make sure API URL is correctly set in `.env.local`
- Uses REST APIs to communicate with backend

---

## 🚀 Future Improvements

- 🤖 LLM-based conversational interface
- 🎨 UI/UX enhancements
- 📱 Mobile responsiveness
- 🔔 Notifications & alerts

---

## 👨‍💻 Author

**Isaac**

---

## ⭐ If you like this project, give it a star!
