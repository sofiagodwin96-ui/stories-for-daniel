# Stories for Daniel 📖

A full Wattpad-style story sharing platform built with React + Firebase.

---

## Features
- ✅ Sign up / log in with email
- ✅ Multi-chapter stories
- ✅ Cover image upload per story
- ✅ Follow authors
- ✅ Author profile pages with bio & avatar
- ✅ Reading list / personal library
- ✅ Likes on stories
- ✅ Story comments + inline paragraph comments
- ✅ Trending page (sorted by likes)
- ✅ Genre filtering & search
- ✅ Chapter-by-chapter reading with font size control

---

## Setup Guide (Free — no credit card)

### Step 1: Create a Firebase project

1. Go to https://console.firebase.google.com
2. Click **Add project** → name it `stories-for-daniel`
3. Disable Google Analytics (not needed) → **Create project**

### Step 2: Enable Authentication

1. In Firebase Console → **Authentication** → **Get started**
2. Click **Email/Password** → Enable it → **Save**

### Step 3: Create Firestore Database

1. Firebase Console → **Firestore Database** → **Create database**
2. Choose **Start in test mode** (we'll add rules later) → pick any region → **Enable**

### Step 4: Enable Storage

1. Firebase Console → **Storage** → **Get started**
2. Start in test mode → choose region → **Done**

### Step 5: Get your Firebase config

1. Firebase Console → **Project settings** (gear icon)
2. Scroll to **Your apps** → click **Web** icon (`</>`)
3. Register app name → copy the `firebaseConfig` object

### Step 6: Paste config into the project

Open `src/firebase.js` and replace the placeholder values:

```js
const firebaseConfig = {
  apiKey: "AIza...",           // paste your values here
  authDomain: "your-project.firebaseapp.com",
  projectId: "your-project-id",
  storageBucket: "your-project-id.appspot.com",
  messagingSenderId: "123456789",
  appId: "1:123456789:web:abc123"
}
```

### Step 7: Apply security rules

**Firestore rules:**
1. Firebase Console → Firestore → **Rules** tab
2. Copy the contents of `firestore.rules` and paste → **Publish**

**Storage rules:**
1. Firebase Console → Storage → **Rules** tab
2. Copy contents of `storage.rules` and paste → **Publish**

### Step 8: Create Firestore indexes

You may see index errors in the browser console the first time. Firebase will provide a direct link to create the missing index — just click it.

The main index needed is:
- Collection: `stories`
- Fields: `published` (Ascending) + `createdAt` (Descending)

---

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:5173

---

## Deploy to Vercel (free hosting + shareable link)

1. Push this folder to a GitHub repository:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   # Create repo on github.com, then:
   git remote add origin https://github.com/YOUR_USERNAME/stories-for-daniel.git
   git push -u origin main
   ```

2. Go to https://vercel.com → **New Project** → import your GitHub repo

3. Vercel auto-detects Vite → click **Deploy**

4. Your app is live at `https://stories-for-daniel-xxx.vercel.app` 🎉

Every time you push to GitHub, Vercel auto-deploys.

---

## Project Structure

```
src/
  firebase.js          ← Firebase config (fill this in)
  main.jsx             ← App entry point
  App.jsx              ← Routes
  index.css            ← Global styles
  context/
    AuthContext.jsx    ← Login/register/auth state
  components/
    Navbar.jsx         ← Top navigation
    StoryCard.jsx      ← Story preview card
    ProtectedRoute.jsx ← Auth guard
  pages/
    Home.jsx           ← Discover page
    Login.jsx          ← Sign in
    Register.jsx       ← Sign up
    StoryDetail.jsx    ← Story page (chapters, comments, like)
    ReadChapter.jsx    ← Immersive reader + inline comments
    WriteStory.jsx     ← Create story + add chapters
    EditStory.jsx      ← Edit story, manage chapters
    Profile.jsx        ← Author profile page
    Library.jsx        ← User's reading list
    Trending.jsx       ← Trending stories
```

---

## Tech Stack

| Layer | Technology | Cost |
|-------|-----------|------|
| Frontend | React 18 + Vite | Free |
| Auth | Firebase Authentication | Free |
| Database | Firebase Firestore | Free (1GB) |
| Images | Firebase Storage | Free (5GB) |
| Hosting | Vercel | Free |

**Total: $0/month** on the free tier.
