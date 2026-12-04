<div align="center">

<br/>

<img src="header.svg" alt="Memory Verse" width="800"/>

<br/>

### *Where memories become glowing orbs drifting through an endless universe.*

<br/>

![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js_·_R3F-000000?style=for-the-badge&logo=three.js&logoColor=white)
![Fastify](https://img.shields.io/badge/Fastify-000000?style=for-the-badge&logo=fastify&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Self-hosted](https://img.shields.io/badge/Self--hosted-Private-6ee7b7?style=for-the-badge)

</div>

---

## Overview

**Memory Verse** is a private, self-hosted memory journal for a small, trusted group of people, such as a couple or a family. Memories live on a classic **timeline** and, at the same time, in an interactive **3D universe** where every memory is a glowing orb. Memories with photos float inside tinted glass spheres, as if a moment had been sealed in space.

The app runs on your own computer. A small Node.js server keeps the data in a local SQLite database and a photo folder. Nothing is sent to a third-party cloud. Remote access (for example from a phone) is meant to go through a private network such as [Tailscale](https://tailscale.com/).

> *Every second spent together is a work of art.*

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Running in Production](#running-in-production)
- [Account Management](#account-management)
- [Backups](#backups)
- [Security](#security)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Development](#development)
- [License](#license)

---

## Features

### Timeline
- Create, edit and delete memories with a **date, title, description, category** and up to **12 photos**.
- Photo **carousel** on each card with swipe and arrow navigation, plus a full-screen viewer.
- Photos are kept in their **original quality**: no re-encoding, no downscaling. Odd aspect ratios are shown uncropped over a soft blurred backdrop.
- **Categories and advanced search** with filters across titles, descriptions and categories.
- Long descriptions scroll smoothly; floating-heart animations add a personal touch.

### Memory Universe (3D)
- Built with **React Three Fiber**: every memory is an orb with its own color.
- Photo memories are rendered inside **animated Fresnel glass spheres**. The sphere texture adapts to the number of photos.
- Procedural **nebulae**, thousands of **stars** and GPU-instanced **shooting stars** drawn in a single call.
- Drag to orbit, scroll or pinch to zoom, and click an orb to open its detail panel.
- **Adaptive quality** lowers resolution and effects on weaker devices, and the nebula is pre-rendered ("baked") for smooth frame rates.

### Multi-user and Live Sync
- Accounts for each person, with sign-in and sessions.
- **Real-time sync** over Server-Sent Events (SSE): changes made on one device appear on the others immediately, with in-app notifications.
- **Conflict detection**: if two people edit the same memory at once, the second save is rejected (HTTP 409) instead of silently overwriting the first.

### Mobile
- Dedicated mobile layout for the timeline, the orb panel and the 3D scene, with touch gestures.

### Operations
- **Encrypted, verified backups** (AES-256-GCM) with automatic rotation.
- One-click **Windows scripts** to build, start and back up the app.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, TypeScript, Vite 7 |
| **3D** | Three.js, `@react-three/fiber`, `@react-three/drei`, `@react-three/postprocessing` |
| **Shaders** | Custom GLSL: Fresnel glass, light bands, nebula, meteor trails |
| **Styling** | Plain CSS (glassmorphism, gradients, animations); self-hosted Playfair Display and Poppins fonts |
| **Backend** | Node.js, Fastify 5, Zod validation, `tsx` |
| **Database** | SQLite via `better-sqlite3`, with versioned migrations |
| **Images** | `sharp` (format validation only; files are stored as uploaded) |
| **Testing** | Node's built-in test runner (`node --test`) |

---

## Architecture

```
┌─────────────────────────────┐        ┌───────────────────────────────────────────┐
│  Browser (React + R3F)      │        │  Node.js server (Fastify)                 │
│                             │  HTTPS │                                           │
│  Timeline · 3D Universe     │ ─────► │  /api/auth/*      sign-in, sessions       │
│  Search · Photo viewer      │        │  /api/memories/*  CRUD + photos           │
│                             │ ◄───── │  /api/events      live sync (SSE)         │
│  useAuth · useLiveSync      │   SSE  │  /                serves the built site   │
└─────────────────────────────┘        └───────────────┬───────────────────────────┘
                                                       │
                                         server/data/  ├── SQLite database
                                                       └── photos/ (original files)
```

- In **development**, Vite serves the frontend on `localhost:5173` and proxies `/api` to the server on port `3001`, so the browser sees a single origin.
- In **production**, the server serves the built frontend from `dist/` together with the API, on a single port.

---

## Getting Started

### Prerequisites
- **Node.js** (a current LTS release) and npm
- Git

### Installation

```bash
git clone https://github.com/AhmetSOGUT/Memory-Verse.git
cd Memory-Verse

# Frontend dependencies
npm install

# Backend dependencies
npm --prefix server install
```

### Create the first account

There is no public sign-up. Accounts are created from the command line:

```bash
cd server
npm run user -- create <username> "<Display Name>"
```

You will be asked for the password; it is not shown while you type.

### Run in development

Use two terminals:

```bash
# Terminal 1: API server on http://127.0.0.1:3001
npm run dev:server

# Terminal 2: frontend on http://localhost:5173
npm run dev
```

Open <http://localhost:5173> and sign in.

---

## Configuration

The server reads these environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `HOST` | `127.0.0.1` | Interface to listen on. By default only the local machine can connect. |
| `PORT` | `3001` | Server port. |
| `DATA_DIR` | `server/data` | Database and photo storage. Ignored by Git. |
| `WEB_ROOT` | `dist` | Built frontend served by the server. |
| `ALLOWED_HOSTS` | *(empty)* | Extra accepted `Host` names, comma-separated (for example your Tailscale name). `localhost`, `127.0.0.1` and `[::1]` are always allowed. |
| `TRUST_PROXY` | *(off)* | Set to `1` when a local reverse proxy such as `tailscale serve` is in front. Only `X-Forwarded-*` headers from `127.0.0.1` are trusted. |
| `INSECURE_COOKIES` | *(off)* | Set to `1` to drop the `Secure` cookie flag. **Development only; never in production.** |

---

## Running in Production

```bash
# 1. Build the frontend into dist/
npm run build

# 2. Start the server (serves dist/ and the API)
cd server
ALLOWED_HOSTS=your-pc.tailxxxx.ts.net TRUST_PROXY=1 npm start
```

The recommended setup is to keep the server bound to `127.0.0.1` and expose it to your own devices over HTTPS with `tailscale serve`.

### Windows helper scripts

| Script | What it does |
|--------|--------------|
| `guncelle.bat` | Builds the frontend (`vite build`); offers to rebuild if it fails. |
| `baslat.bat` | Starts the production server with `ALLOWED_HOSTS` and `TRUST_PROXY` set. |
| `yedekle.bat` | Creates an encrypted backup in the configured backup folder. |

The scripts expect Node.js in a Conda environment at `%USERPROFILE%\miniconda3\envs\memoryverse`, and read local settings from `ayarlar.local.bat` (ignored by Git):

```bat
set "MV_HOST=your-pc.tailxxxx.ts.net"
set "MV_BACKUP_DIR=G:\My Drive\MemoryVerse-backup"
```

---

## Account Management

Run these inside the `server/` folder:

```bash
npm run user -- create <username> "<Display Name>"   # create an account (password prompted)
npm run user -- passwd <username>                     # change the password and end all sessions
npm run user -- list                                  # list accounts
npm run user -- delete <username> --yes               # delete an account (memories are kept)
```

Signed-in users can also change their own password from the app.

---

## Backups

Backups are single encrypted `.mvbak` files containing the database and every photo.

```bash
cd server
npm run backup -- create --to <folder> [--keep 10]          # create a backup (password asked twice)
npm run backup -- verify <file.mvbak>                       # decrypt and verify, changes nothing
npm run backup -- restore <file.mvbak> [--into <folder>]    # restore into a NEW folder (default: data-restored)
```

- **Encryption:** AES-256-GCM, with the key derived from your password via scrypt (N = 2¹⁷, r = 8, p = 1). The header is authenticated as well, so any tampering is detected.
- **Verification:** every backup is decrypted and checked right after it is written.
- **Rotation:** only the newest `--keep` backups are kept (default 10).
- **Safe restore:** a restore never overwrites live data. Stop the server, rename `server/data`, then put the restored folder in its place.
- The backup password must be at least **12 characters**. **If you lose it, the backup cannot be opened by anyone.**

---

## Security

Memory Verse is designed to hold personal data, and its defaults reflect that.

- **Passwords** are hashed with **scrypt** and per-user salts; hashes never leave the server.
- **Sessions** use random tokens stored only as SHA-256 hashes. Cookies are `HttpOnly`, `Secure` and `SameSite=Strict`. A session expires after **30 days of inactivity** and after **90 days** at the latest. Changing a password ends all sessions.
- **Brute-force protection:** sign-in is limited to 10 attempts per 5 minutes, and password changes to 5 per 10 minutes.
- **CSRF protection:** every state-changing request must carry a custom `X-MV-Request` header, which other websites cannot send.
- **DNS-rebinding protection:** requests with an unknown `Host` header are rejected.
- **Security headers:** a strict Content-Security-Policy, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, COOP/CORP `same-origin` and HSTS.
- **Upload hardening:** files are checked by their actual content, not by extension or `Content-Type`. Only JPEG, PNG and WebP are accepted (no SVG). Files up to 25 MB are allowed and stored under random names, so user input never reaches a file path.
- **Input validation:** every request body and parameter is validated with Zod.
- **Local only by default:** the server listens on `127.0.0.1` unless configured otherwise. Fonts are served locally, with no third-party CDN.

> **Note:** photos are stored exactly as uploaded, so their **EXIF metadata (orientation, device, date, and possibly location) is kept**. Strip it before uploading if that matters to you.

---

## API Reference

All endpoints are under `/api` and, apart from `health` and `login`, require a valid session. State-changing requests must include the `X-MV-Request: 1` header.

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/health` | Health check (public) |
| `POST` | `/api/auth/login` | Sign in (rate-limited) |
| `GET` | `/api/auth/me` | Current user |
| `POST` | `/api/auth/logout` | Sign out |
| `POST` | `/api/auth/password` | Change password (rate-limited) |
| `GET` | `/api/memories` | List all memories with photo names |
| `POST` | `/api/memories` | Create a memory |
| `PUT` | `/api/memories/:id` | Update a memory (`expectedUpdatedAt` enables conflict detection → `409`) |
| `DELETE` | `/api/memories/:id` | Delete a memory and its photos |
| `POST` | `/api/memories/:id/photos` | Upload photos (multipart, up to 12 per memory) |
| `PUT` | `/api/memories/:id/photos/order` | Reorder photos |
| `DELETE` | `/api/memories/:id/photos/:name` | Remove a photo |
| `GET` | `/api/photos/:name` | Serve a photo (immutable cache) |
| `GET` | `/api/events` | Live update stream (Server-Sent Events) |

**Limits:** title up to 200 characters, description up to 10,000, category up to 60.

---

## Project Structure

```
memory-verse/
├── src/                       # Frontend (React + TypeScript)
│   ├── api/                   # API client, auth and memory calls
│   ├── components/            # Timeline, cards, modals, search, photo viewer…
│   │   └── universe/          # 3D scene wrapper and orb detail panel
│   ├── hooks/                 # useAuth, useLiveSync, useMediaQuery
│   ├── lib/                   # Layout, photo and search helpers
│   ├── universe/              # R3F scene: orbs, stars, meteors, nebula, camera, effects, shaders
│   └── styles/main.css
├── server/                    # Backend (Fastify + SQLite)
│   └── src/
│       ├── app.ts             # App setup, security headers, plugins
│       ├── authRoutes.ts      # Sign-in, sessions, CSRF, rate limits
│       ├── memories.ts        # Memory CRUD and conflict detection
│       ├── photoRoutes.ts     # Photo upload, ordering, serving
│       ├── photoStore.ts      # Validated photo storage
│       ├── live.ts            # SSE live sync
│       ├── backup.ts          # Encrypted backup format
│       ├── migrations.ts      # Database schema migrations
│       ├── cli/               # `user` and `backup` command-line tools
│       └── *.test.ts          # Tests
├── baslat.bat · guncelle.bat · yedekle.bat   # Windows helper scripts
└── header.svg
```

---

## Development

```bash
npm run lint                     # ESLint (frontend)
npm run build                    # Production build of the frontend
npm --prefix server run typecheck   # Type-check the server
npm --prefix server test            # Run server tests
```

The server test suite covers authentication, sessions, memories, photos, live sync, migrations, backups and static site serving.

---

## License

Distributed under the **Apache License 2.0**. See [`LICENSE`](LICENSE) for details.

<br/>

<div align="center">

*Every memory is an orb, shining in an endless universe.* ✦

</div>
