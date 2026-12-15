# Todo App

A simple full-stack todo application built with **Express**, **React**, and **SQLite**.

## Tech Stack

- **Backend:** Express.js + better-sqlite3
- **Frontend:** React + Vite + Tailwind CSS + Lucide icons
- **Database:** SQLite

## Prerequisites

- **Node.js 20.x, 22.x, 24.x, 25.x, or 26.x** — all supported, including Node 26. No need to downgrade or switch version managers.
- **npm 10 or newer** (comes bundled with the Node versions above)

Node 18 and older are no longer supported, and Node 27+ is not supported yet (`better-sqlite3` needs to add prebuilds for it first).

No C++/Python build toolchain is required: `better-sqlite3` installs a prebuilt binary for the supported Node versions above on macOS, Linux, and Windows.

> Switching Node versions on the same checkout (e.g. with nvm/asdf/fnm)? Native modules are built per Node version, so reinstall after switching:
>
> ```bash
> rm -rf node_modules client/node_modules
> npm run install:all
> ```
>
> Skip this and the server will fail with a `NODE_MODULE_VERSION` mismatch error.

## Getting Started

```bash
# Install all dependencies (server + client)
npm run install:all

# Start both server and client
npm run dev
```

- Backend runs on `http://localhost:3001`
- Frontend runs on `http://localhost:5173`

Verify the backend is up:

```bash
curl http://localhost:3001/api/todos
```
