# ForgeX — Task Manager 📝

A full-stack, offline-first task management app: a Flutter mobile client paired with a Node.js/Express + MongoDB REST API. This repository is the project umbrella — the actual app and backend each live in their own folder below, each independently runnable, testable, and deployable.

![Flutter](https://img.shields.io/badge/Flutter-3.44.1-02569B?logo=flutter&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-24-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-green)

## 📱 Preview

| Splash | Login | Home | Add Task |
|---|---|---|---|
| ![](forgex-flutter/screenshots/splash.png) | ![](forgex-flutter/screenshots/login.png) | ![](forgex-flutter/screenshots/home.png) | ![](forgex-flutter/screenshots/addTask.png) |

Full screenshot gallery is in [`forgex-flutter/README.md`](./forgex-flutter/README.md#-screenshots).

## 🏗️ How the two halves fit together

```
┌─────────────────────┐         HTTPS / JSON          ┌──────────────────────┐        ┌─────────────┐
│    forgex-flutter    │ ─────────────────────────────▶ │     forgex-backend    │ ─────▶ │  MongoDB    │
│  (Flutter mobile app) │ ◀───────────────────────────── │  (Node/Express API)   │ ◀───── │  Atlas      │
└─────────────────────┘                                 └──────────────────────┘        └─────────────┘
```

The Flutter app never talks to MongoDB directly — there's no safe client-side driver for that. Every read/write goes through the REST API in `forgex-backend`, which is the only thing that touches the database. This is also why the two live as separate projects here: they're built, versioned, and deployed independently, and either one could be swapped out (a different client, a different backend) without touching the other.

## 📂 Repository structure

```
forgex-task-manager/
├── forgex-flutter/    # The Flutter mobile app — see its README for setup, architecture, and features
├── forgex-backend/    # The Node.js/Express + MongoDB REST API — see its README for setup and routes
└── README.md          # You are here
```

Each folder is a self-contained project with its own dependencies, its own `README.md`, and its own run instructions — this top-level README only covers how they fit together and how to get both running at once for local development.

## 🚀 Running the whole thing locally

You need **two terminals** open at the same time — the backend has to be running before the app can do anything useful.

### 1. Start the backend

```bash
cd forgex-backend
npm install
```

Create a `.env` file in `forgex-backend/`:
```env
NODE_ENV=development
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key_at_least_32_characters
```

```bash
npm run dev
```

You should see:
```
[Server] Running on http://localhost:3000
[MongoDB] Connected successfully
```

Verify it's alive: `curl http://localhost:3000/api/health` → `{"status":"ok"}`

Full API route reference: [`forgex-backend/README.md`](./forgex-backend/README.md).

### 2. Point the app at it

In `forgex-flutter/lib/utils/constants.dart`, set `ApiConfig.baseUrl` depending on how you're running the app:

| Running on... | `baseUrl` |
|---|---|
| Android Emulator | `http://10.0.2.2:3000/api` |
| iOS Simulator | `http://localhost:3000/api` |
| Physical device (same wifi) | `http://<your-machine's-LAN-IP>:3000/api` |
| Deployed backend | the real `https://...` URL |

### 3. Run the app

In a second terminal:
```bash
cd forgex-flutter
flutter pub get
flutter run
```

Full app architecture, features, and screenshots: [`forgex-flutter/README.md`](./forgex-flutter/README.md).

## ✅ Verifying the connection

With both running, sign up in the app and watch the backend terminal — you should see the request logged immediately:
```
POST /api/auth/signup 201
```
If nothing shows up there when you interact with the app, `ApiConfig.baseUrl` doesn't match your setup — recheck the table above. See [`forgex-backend/README.md`](./forgex-backend/README.md) for the full list of routes if you want to test them directly first (via `curl`/Postman/PowerShell's `Invoke-RestMethod`) before testing through the app.

## 🔧 Tech Stack

| | |
|---|---|
| **Mobile app** | Flutter, Provider (state), `http` (networking), `shared_preferences` (offline cache), `image_picker`, `google_fonts` |
| **Backend** | Node.js, Express, Mongoose, JWT (`jsonwebtoken`), `bcrypt`, Zod (validation) |
| **Database** | MongoDB (Atlas) |

## ✨ Features

- Splash screen with session-aware routing
- Auth: sign up, sign in, forgot password
- Bottom navigation: Home, In Progress, Completed, Cancel
- Light/dark theme toggle
- Profile management: username, password, profile picture
- Full task CRUD with priority levels and due dates
- Offline-first: optimistic UI, local caching, background sync on reconnect

See each project's own README for full details on how these are implemented.

## 📌 Roadmap

- [ ] Deploy the backend somewhere persistent (Render/Railway/Fly.io) instead of `localhost`
- [ ] Implement the forgot-password email flow (currently a stubbed endpoint)
- [ ] Real profile picture upload (S3/Cloudinary) — currently local-device-only on the client
- [ ] `connectivity_plus` for automatic reconnect-triggered syncing
- [ ] Push notifications for due-date reminders

## 👥 Contributors

- **Mobile app:** [Sadman](https://github.com/deXT-Sadman)
- **Backend:** [Md. Dipu](https://github.com/Md-Dipu)

## 📄 License

MIT — see each subproject's `LICENSE` for details.
