# JWT Authentication Demo

A minimal Node.js demo showing JWT-based authentication using Express, jsonwebtoken and express-jwt.

This repository contains a small server (`server.js`) that exposes a login endpoint which issues a short-lived JWT and several protected API routes that require a valid token.

## Quick facts

- Server: `server.js`
- Port: `3000`
- Secret (for demo only): `My super secret key` (hard-coded)
- Token expiry: 180 seconds
- Example users (in-memory):
  - username: `fabio`, password: `123`
  - username: `nolasco`, password: `456`

## Requirements

- Node.js (14+ recommended)
- npm (to install dependencies)

## Install

Open a terminal in the project folder and run:

```cmd
npm install
```

## Run

Start the server with:

```cmd
node server.js
```

You should see:

```
Server is running on http://localhost:3000
```

## API (short)

- POST /api/login
  - Body (JSON): {"username": "<username>", "password": "<password>"}
  - Success: 200 JSON { success: true, token: "<JWT>" }
  - Failure: 401 JSON { success: false, token: null, err: "Username or password is incorrect" }

- GET /api/dashboard (protected)
- GET /api/prices (protected)
- GET /api/settings (protected)

Protected routes require the header:

Authorization: Bearer <TOKEN>

Note: The server returns JSON with `success: true` and `myContent` on protected routes.

## Example (using curl on Windows cmd.exe)

1) Login and receive a token:

```cmd
curl -H "Content-Type: application/json" -d "{\"username\":\"fabio\",\"password\":\"123\"}" http://localhost:3000/api/login
```

Response (example):

```json
{ "success": true, "err": null, "token": "eyJhbGciOiJI..." }
```

2) Use the token to call a protected endpoint:

```cmd
curl -H "Authorization: Bearer eyJhbGciOiJI..." http://localhost:3000/api/dashboard
```

Replace `eyJhbGciOiJI...` with the token you received from the login request.

## Notes & caveats

- This project is for learning/demonstration only. It is not secure for production:
  - Secret key is hard-coded.
  - Passwords are stored in plain-text in memory.
  - No rate limiting, no HTTPS, no user management, no refresh tokens.
- JWT expiration is short (180s) — intended to show token expiry handling.
- CORS: the server sets `Access-Control-Allow-Origin` to `http://localhost:3000`.

## Next steps (suggested)

- Move secret to environment variables (process.env.SECRET_KEY).
- Use a persistent user store and hashed passwords (bcrypt).
- Add refresh tokens or longer-lived sessions if needed.
- Add proper CORS configuration, HTTPS and input validation.

## License

MIT (this README only)