# 🌐 ConnectHub — Social Network Platform
### Internship Task 4 | Blueprint & Project Plan

---

## 📌 Project Overview

**Project Name:** ConnectHub  
**Stack:** HTML, CSS, JavaScript (Vanilla) — No backend  
**Data Storage:** localStorage (simulates a real database)  
**Real-time Simulation:** setInterval + event-driven JS  
**Theme:** Dark — Deep navy + electric blue + white  

---

## 🎯 Goal

Build a **clean, working, multi-page social network** that demonstrates:
- UI/UX skill
- JavaScript logic (CRUD, state management)
- Real-time simulation
- localStorage as a "database"

---

## 📁 File Structure

```
ConnectHub/
│
├── index.html          → Login / Register page
├── feed.html           → Main news feed (posts, stories)
├── profile.html        → User profile page
├── friends.html        → Friend requests & friend list
├── notifications.html  → Notification center
│
├── css/
│   └── style.css       → Global styles (shared across all pages)
│
├── js/
│   ├── auth.js         → Login, register, session management
│   ├── feed.js         → Posts, comments, likes logic
│   ├── profile.js      → Profile data, edit profile
│   ├── friends.js      → Friend request logic
│   └── notifications.js→ Notification system
│
└── assets/
    └── (placeholder avatar images via UI Avatars API)
```

---

## 📄 Pages — What Each Page Does

### 1. `index.html` — Auth Page
- Login form (username + password)
- Register form (name, username, password)
- Data saved to localStorage
- Redirects to `feed.html` after login

### 2. `feed.html` — News Feed ⭐ (Main Page)
- Navbar with logo, search bar, notification bell, profile icon
- Create post box (text only — no file upload, keeps it clean)
- Posts list (from localStorage)
- Each post has: avatar, name, time, text, Like ❤️ button, Comment 💬 section
- Fake "real-time" new post notification every 30 seconds via setInterval
- Stories bar at top (static but styled)

### 3. `profile.html` — User Profile
- Cover photo (CSS gradient)
- Avatar + Name + Bio
- Edit Profile button → inline edit form
- User's own posts listed below
- Friends count, Posts count, Likes count (stats bar)

### 4. `friends.html` — Friends
- Pending Friend Requests section (Accept ✅ / Reject ❌)
- People You May Know section (Send Request button)
- My Friends list
- All state managed via localStorage

### 5. `notifications.html` — Notifications
- List of notifications (likes, comments, friend requests)
- Mark as Read feature
- Clear All button
- Simulated new notifications via setInterval

---

## ⚙️ Features Checklist

| Feature | Status | Method |
|---|---|---|
| User Registration | ✅ Planned | localStorage |
| User Login / Logout | ✅ Planned | localStorage session |
| Create Post | ✅ Planned | localStorage |
| Like Post | ✅ Planned | JS toggle |
| Comment on Post | ✅ Planned | localStorage |
| Friend Request Send | ✅ Planned | localStorage |
| Accept / Reject Request | ✅ Planned | localStorage |
| Notifications | ✅ Planned | JS + setInterval |
| Real-time Simulation | ✅ Planned | setInterval |
| Edit Profile | ✅ Planned | localStorage |
| Privacy Settings | ⚠️ Skipped | Out of scope |
| Multimedia Upload | ⚠️ Skipped | Out of scope |
| Real WebSockets | ⚠️ Skipped | No backend |

---

## 🎨 Design System

| Token | Value |
|---|---|
| Background | `#0d1117` (deep dark) |
| Card Background | `#161b22` |
| Primary Accent | `#2f81f7` (electric blue) |
| Text Primary | `#e6edf3` |
| Text Secondary | `#8b949e` |
| Border | `#30363d` |
| Success Green | `#3fb950` |
| Danger Red | `#f85149` |
| Font | `Inter` (Google Fonts) |
| Border Radius | `12px` cards, `8px` inputs |

---

## 🗓️ Build Order

1. `style.css` → Global styles, navbar, cards, buttons
2. `index.html` + `auth.js` → Login/Register working
3. `feed.html` + `feed.js` → Posts, likes, comments
4. `profile.html` + `profile.js` → Profile page
5. `friends.html` + `friends.js` → Friend system
6. `notifications.html` + `notifications.js` → Notifications

---

## 💡 Key Technical Decisions

- **No backend** → localStorage acts as database
- **Session** → `localStorage.setItem('currentUser', ...)` on login
- **Auth guard** → Every page checks if user is logged in, redirects to index.html if not
- **Fake real-time** → `setInterval` every 20-30 seconds adds a new notification or post
- **Avatars** → `https://ui-avatars.com/api/?name=Name` (free, no signup)

---

*Blueprint version 1.0 — ConnectHub Internship Task 4*
