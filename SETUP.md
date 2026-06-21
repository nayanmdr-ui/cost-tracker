# Kharch — Cost Tracker Setup Guide

## What you get
- Full PWA (installable on phone/desktop)
- Expense tracking with 8 categories
- Budget limits per category + total monthly budget
- Visual alerts when you're 80%+ or over budget
- 3 charts: category breakdown, daily spending, 6-month trend
- Firebase sync across all your devices
- Works offline after first load

---

## Step 1 — Set up Firebase (5 minutes, free)

1. Go to https://console.firebase.google.com
2. Click **"Add project"** → name it (e.g. `kharch-tracker`) → Continue
3. Disable Google Analytics (not needed) → **Create project**

### Enable Authentication
1. In the left sidebar → **Build → Authentication**
2. Click **"Get started"**
3. Under **Sign-in providers** → click **Email/Password** → Enable → Save

### Enable Firestore
1. In the left sidebar → **Build → Firestore Database**
2. Click **"Create database"**
3. Choose **"Start in test mode"** → Next → pick any location → **Enable**

### Firestore Security Rules (important!)
Go to Firestore → **Rules** tab → paste this and **Publish**:

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /users/{userId}/{document=**} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
  }
}
```

### Get your config
1. In Firebase console → Project Settings (gear icon) → **General** tab
2. Scroll to **"Your apps"** → click **Web** (`</>` icon)
3. Register app name → **Register app**
4. Copy the `firebaseConfig` object values

---

## Step 2 — Host the app (free)

### Option A: Firebase Hosting (recommended)
```bash
npm install -g firebase-tools
firebase login
firebase init hosting   # select your project, public dir = "."
firebase deploy
```
Your app will be live at `https://your-project.web.app`

### Option B: Netlify (drag & drop)
1. Go to https://netlify.com
2. Drag the entire `expense-tracker` folder onto the deploy zone
3. Done — live in seconds

### Option C: GitHub Pages
1. Push the files to a GitHub repo
2. Settings → Pages → Source: main branch, root folder
3. Live at `https://yourusername.github.io/repo-name`

---

## Step 3 — First login

1. Open the app URL
2. Click the ⚙️ **Firebase configuration** section at the bottom
3. Enter your Firebase **API Key**, **Auth Domain**, **Project ID**
4. Click **Save & Connect**
5. Switch to **Sign up** tab → create your account
6. You're in!

---

## Step 4 — Install as PWA

### Android (Chrome)
- Open the app → tap **⋮ menu → "Add to Home screen"**

### iPhone (Safari)
- Open the app → tap **Share → "Add to Home Screen"**

### Desktop (Chrome/Edge)
- Look for the install icon (⊕) in the address bar → click Install

---

## Tips

- Set your **monthly budget** first under the Budget tab
- The dashboard auto-alerts at 80% usage and when over budget
- Charts show the last 6 months of trends
- All data is private — only your Firebase account can access it
- The app saves your Firebase config locally so you only enter it once
