# DevCollab

Real-time collaborative code editor with sandboxed execution across 10+ languages.

## Stack
- **Frontend:** React, Vite, Monaco Editor, Tailwind CSS
- **Backend:** Node.js, Express, Socket.io
- **Database:** MongoDB
- **Auth:** JWT
- **Execution:** Wandbox API (10+ languages, isolated sandbox)
- **Deploy:** Vercel (frontend), Render (backend)

## Structure
```
client/   # React + Vite frontend (Vercel root)
server/   # Node.js + Express backend (Render root)
```

## Live
- Frontend: https://devcollab-frontend-uwvi.vercel.app
- Backend: https://devcollab-backend-ly1b.onrender.com

## Features
- Concurrent code editing with presence and chat (Socket.io)
- JWT authentication and MongoDB persistence
- Monaco Editor with operational-transform sync
- Sandboxed execution across 10+ languages via Wandbox API
