<p align="center">
  <img src="assets/hero-banner.svg" alt="ACLUB — Campus Club Management System" width="100%" />
</p>

<p align="center">
  <strong>Campus Club Discovery &amp; Event Platform · Flutter + Node.js/Express + MongoDB</strong><br />
  <sub>
    <a href="#what-it-is">What It Is</a> ·
    <a href="#club-marks-repo-assets">Club Marks</a> ·
    <a href="#what-it-has">What It Has</a> ·
    <a href="#what-it-does-api-routes">API Routes</a> ·
    <a href="#how-it-works">How It Works</a> ·
    <a href="#run-locally">Run Locally</a>
  </sub>
</p>

> [!IMPORTANT]
> **Security Note:** A legacy `Backend/.env` file previously committed to this public repo was untracked from `main` (verified HTTP 404 on GitHub) and replaced with [`Backend/.env.example`](Backend/.env.example) + updated [`.gitignore`](Backend/.gitignore). Any credentials present in prior git history should be rotated immediately.

---

## What It Is

**ACLUB** is a student club discovery, event registration, and campus organization management platform built for **Aditya University**. It connects a **Flutter** mobile application with a **Node.js / Express / MongoDB** API designed around six campus clubs (`GDG`, `LEO`, `NSS`, `RED`, `ROT`, `SAC`).

## Club Marks (Repo Assets)

| ACLUB | University | GDG | LEO | NSS | RED | ROT | SAC |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="assets/logo/ACLUB.png" alt="ACLUB Logo" width="48" /> | <img src="assets/logo/university_logo.png" alt="University Logo" width="48" /> | <img src="clublogo/GDG.png" alt="GDG" width="48" /> | <img src="clublogo/LEO.png" alt="LEO" width="48" /> | <img src="clublogo/NSS.png" alt="NSS" width="48" /> | <img src="clublogo/RED.png" alt="RED" width="48" /> | <img src="clublogo/ROT.png" alt="ROT" width="48" /> | <img src="clublogo/SAC.png" alt="SAC" width="48" /> |

## What It Has

- **Flutter Mobile Client (`lib/`, `android/`, `ios/`):** Club browsing, events, registration screens, onboarding, and dashboards.
- **Express Backend (`Backend/`):** Modular `controllers/`, `models/`, `routers/` (`club_router.js`, `event_router.js`, `user_router.js`), `connections.js`, and safe `.env.example`.
- **Six Participating Club Marks (`clublogo/`):** Original PNG assets for `GDG`, `LEO`, `NSS`, `RED`, `ROT`, and `SAC`.

## What It Does (API Routes)

| Router | Method | Route | Handler |
| :--- | :---: | :--- | :--- |
| `club_router.js` | `POST` | `/create-club` | `handleCreateClub` (with `uploadImage`) |
| `club_router.js` | `PATCH` | `/update-club` | `handleUpdateClub` |
| `club_router.js` | `DELETE` | `/delete-club` | `handleDeleteClub` |
| `club_router.js` | `GET` | `/get-all-clubs` | `handleGetAllClubs` |
| `event_router.js` | `POST` | `/create-event`, `/register-event`, `/add-feedback` | Event creation, registration & feedback |
| `event_router.js` | `PATCH` / `DELETE` | `/update-event`, `/delete-event` | Event maintenance |
| `event_router.js` | `GET` | `/registered-users`, `/event-feedback` | Roster & feedback inspection |
| `user_router.js` | `POST` / `PATCH` / `DELETE` | `/add-user`, `/update-user`, `/delete-user` | User management |
| `user_router.js` | `GET` | `/user-details`, `/all-users` | User directory |

## How It Works

```mermaid
flowchart LR
    App["Flutter Client\n(lib/ · clublogo/)"] -->|REST JSON| Server["Express API\n(Backend/index.js :5001)"]
    Server --> Clubs["club_router.js"]
    Server -. defined in routers/ .-> Events["event_router.js"]
    Server -. defined in routers/ .-> Users["user_router.js"]
    Clubs --> Mongo[(MongoDB via Mongoose)]
    Events --> Mongo
    Users --> Mongo
```

## Run Locally

```bash
# 1. Backend
cd Backend
cp .env.example .env
# Edit .env with your own MONGO_DB_URL and PORT
npm install
node index.js

# 2. Flutter Client
cd ..
flutter pub get
flutter run
```

## Known Notes & Limitations

- `Backend/index.js` mounts `clubRouter` directly; mount `event_router.js` and `user_router.js` if you want all endpoints served on one process.
- `Backend/index.js` contains a keep-alive `fetch` interval for a Render deployment URL; disable for offline local work.
- Root contains earlier prototype `.dart`/`.js` scratch files alongside the organized `lib/` and `Backend/` directories; preserved for history under tag `original-before-upgrade`.
