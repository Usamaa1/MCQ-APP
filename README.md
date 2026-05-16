# TechQuiz Pro — Setup Guide

## 🚀 Quick Start

1. **Open `index.html`** in your browser to use locally (with file:// URL, firebase won't work but quiz works fully).
2. **Deploy to Netlify/Vercel** for the full experience with Firebase.

---

## 🔥 Firebase Setup (Required for Database)

### Step 1: Create Firebase Project
1. Go to https://console.firebase.google.com
2. Click **Add Project** → name it (e.g. `techquiz-pro`)
3. Disable Google Analytics (optional) → Create Project

### Step 2: Create Firestore Database
1. In Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in test mode** (for development)
3. Select a region → Done

### Step 3: Get Web App Config
1. Firebase Console → Project Settings (gear icon) → **Your apps**
2. Click **Add app** → Web icon `</>`
3. Register app name → Copy the config object

### Step 4: Update `index.html`
Replace the Firebase config section in `index.html`:

```javascript
const firebaseConfig = {
  apiKey: "AIzaSy...",           // ← Your API Key
  authDomain: "myapp.firebaseapp.com",
  projectId: "myapp-12345",
  storageBucket: "myapp.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123:web:abc123"
};
```

### Step 5: Set Firestore Rules
In Firebase Console → Firestore → **Rules** tab, paste:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /quiz_results/{doc} {
      allow read, write: if true;  // Open for testing
    }
  }
}
```

> **Production tip**: Restrict write to authenticated users or use rate limiting.

---

## 📁 File Structure

```
mcq-app/
├── index.html        ← Main app (student + admin in one file)
└── questions.json    ← 100 MCQ questions with answers
```

Both files must be in the **same directory** when deployed.

---

## 🌐 Deploy to Netlify

1. Install Netlify CLI: `npm install -g netlify-cli`
2. In the `mcq-app/` folder: `netlify deploy --prod`
3. Or drag & drop the `mcq-app/` folder to https://app.netlify.com/drop

## 🌐 Deploy to Vercel

1. Install Vercel CLI: `npm install -g vercel`
2. In the `mcq-app/` folder: `vercel --prod`

---

## 🔐 Admin Access

- **URL**: `yoursite.com/#admin` or click "Admin Panel" link
- **Username**: `admin`
- **Password**: `admin123`

---

## 📊 Questions Format (questions.json)

Each question follows this schema:
```json
{
  "id": 1,
  "category": "AI",          // AI | ML | Python | JavaScript
  "question": "Question text here?",
  "options": ["Option A", "Option B", "Option C", "Option D"],
  "correct": 1               // 0-indexed: 0=A, 1=B, 2=C, 3=D
}
```

Add or edit questions directly in `questions.json`.

---

## ✨ Features

| Feature | Status |
|---|---|
| 100 MCQ Questions | ✅ |
| 4 Subjects (AI/ML/Python/JS) | ✅ |
| Student Registration (no login) | ✅ |
| 90-Minute Countdown Timer | ✅ |
| Question Navigation Panel | ✅ |
| Filter by Subject | ✅ |
| Auto-Score Calculation | ✅ |
| Grade & Breakdown Report | ✅ |
| Firebase Firestore Storage | ✅ |
| Admin Panel with Login | ✅ |
| Sortable Results Table | ✅ |
| Fully Responsive | ✅ |
| Deploy-Ready (Netlify/Vercel) | ✅ |
