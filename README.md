# ACLUB — College Club Management System

**Type:** Full-Stack Mobile App (Flutter + Node.js/Express + MongoDB)

ACLUB is a campus club discovery and event coordination platform built for student organizations at Aditya University. It pairs a **Flutter** mobile client with an **Express + MongoDB** REST API covering clubs, events, registrations, users, and feedback.

> [!IMPORTANT]
> **Security Note:** A legacy `Backend/.env` file previously committed to this public repository was untracked on the `upgrade` branch and replaced with [`Backend/.env.example`](Backend/.env.example). Any database credentials present in prior git history should be rotated immediately.

## Participating Club Marks (Repository Assets)

| GDG | LEO | NSS | RED | ROT | SAC |
| :-: | :-: | :-: | :-: | :-: | :-: |
| <img src="clublogo/GDG.png" alt="GDG" width="56" /> | <img src="clublogo/LEO.png" alt="LEO" width="56" /> | <img src="clublogo/NSS.png" alt="NSS" width="56" /> | <img src="clublogo/RED.png" alt="RED" width="56" /> | <img src="clublogo/ROT.png" alt="ROT" width="56" /> | <img src="clublogo/SAC.png" alt="SAC" width="56" /> |

## Architecture

```mermaid
flowchart LR
    App["Flutter Mobile Client\n(lib/, clublogo/, assets/)"] -->|REST JSON| API["Express.js Server\n(Backend/index.js)"]
    API --> ClubRouter["club_router.js\n(/create-club, /get-all-clubs, ...)"]
    API --> EventRouter["event_router.js\n(/create-event, /register-event, ...)"]
    API --> UserRouter["user_router.js\n(/add-user, /user-details, ...)"]
    ClubRouter --> DB[(MongoDB via Mongoose)]
    EventRouter --> DB
    UserRouter --> DB
```

## Backend API Endpoints

Source routers live under `Backend/routers/`. Note that `Backend/index.js` mounts `clubRouter` at `/`; `event_router.js` and `user_router.js` are also defined in `Backend/routers/`.

| Router | Method | Route | Handler |
| :--- | :---: | :--- | :--- |
| `club_router.js` | `POST` | `/create-club` | `handleCreateClub` (with `uploadImage`) |
| `club_router.js` | `PATCH` | `/update-club` | `handleUpdateClub` |
| `club_router.js` | `DELETE` | `/delete-club` | `handleDeleteClub` |
| `club_router.js` | `GET` | `/get-all-clubs` | `handleGetAllClubs` |
| `event_router.js` | `POST` | `/create-event` | `handleCreateEvent` |
| `event_router.js` | `PATCH` | `/update-event` | `handleUpdateEvent` |
| `event_router.js` | `DELETE` | `/delete-event` | `handleDeleteEvent` |
| `event_router.js` | `GET` | `/registered-users` | `handleRegisteredUsers` |
| `event_router.js` | `GET` | `/event-feedback` | `handleGetEventFeedback` |
| `event_router.js` | `POST` | `/register-event` | `handleRegisterEvent` |
| `event_router.js` | `POST` | `/add-feedback` | `handleAddFeedback` |
| `user_router.js` | `POST` | `/add-user` | `handleAddUser` |
| `user_router.js` | `GET` | `/user-details` | `handleUserDetials` |
| `user_router.js` | `PATCH` | `/update-user` | `handleUpdateUser` |
| `user_router.js` | `DELETE` | `/delete-user` | `handleDeleteUser` |
| `user_router.js` | `GET` | `/all-users` | `handleGetAllUsers` |

## Tech Stack

- **Mobile:** Flutter / Dart (`pubspec.yaml`, `lib/`, `android/`, `ios/`)
- **Backend:** Node.js, Express, CORS, dotenv, Mongoose (`Backend/`)
- **Database:** MongoDB (configured via `MONGO_DB_URL` environment variable)

## Project Structure

```text
ACLUB/
├── Backend/
│   ├── index.js            # Express entrypoint (default port 5001)
│   ├── connections.js      # MongoDB connection helper
│   ├── controllers/        # Business logic handlers
│   ├── models/             # Mongoose schemas
│   ├── routers/            # club_router.js, event_router.js, user_router.js
│   ├── .env.example        # Safe environment variable template
│   └── .gitignore          # Excludes node_modules/ and .env files
├── clublogo/               # GDG, LEO, NSS, RED, ROT, SAC club logos
├── lib/                    # Flutter application source
├── assets/                 # In-app media assets
└── pubspec.yaml            # Flutter package manifest
```

## Setup & Local Run

### 1. Backend API

```bash
cd Backend
cp .env.example .env
# Edit .env and set your own MONGO_DB_URL and PORT
npm install
node index.js
```

### 2. Flutter Client

```bash
flutter pub get
flutter run
```

Point the Flutter API client to your local backend URL when testing on an emulator or device.

## Known Notes & Limitations

- Root directory contains earlier prototype `.dart` and `.js` scratch files alongside the organized `lib/` and `Backend/` folders; those remain untouched for historical reference (original snapshot tagged `original-before-upgrade`).
- `Backend/index.js` mounts `clubRouter` directly; wire `event_router.js` and `user_router.js` into `index.js` if you want all event and user routes active simultaneously on a single server.
- `Backend/index.js` includes a keep-alive `fetch` interval targeting a Render deployment URL; disable or configure it for local offline development.
