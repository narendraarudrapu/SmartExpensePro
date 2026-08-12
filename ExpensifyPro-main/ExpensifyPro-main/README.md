# ExpensifyPro (Prototype)

Minimal prototype for ExpensifyPro: an Express + SQLite backend and a small static frontend.

Quick start (requires Node.js 18+):

1. Backend

```bash
cd backend
npm install
npm start
```

Server runs on http://localhost:4000 and serves the frontend.

2. Frontend

Open http://localhost:4000/ in your browser.

Notes:
- This is a minimal prototype for demonstration: auth is simplified (backend trusts `X-User-Id` header after login). Do not use as-is in production.
- Uploaded receipts are stored in `backend/uploads/`.

Auth & usage notes:
- API now uses JWT. After login/register the server returns `{ user, token }`.
- The frontend stores the token in `localStorage` and sends `Authorization: Bearer <token>`.
- For production, set `JWT_SECRET` environment variable before starting the server.

Production notes
- Set `JWT_SECRET` to a strong secret: `set JWT_SECRET=your_secret` (Windows PowerShell) or `export JWT_SECRET=your_secret` (Linux/macOS).
- Optionally set `PORT` to change the server port before running: `set PORT=8080`.
- Use `npm run start:prod` to start the server in production mode.
