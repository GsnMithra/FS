<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/hero-dark.svg">
  <img alt="FS: A counter app with Google sign-in, on the MERN stack." src=".github/readme/hero-light.svg">
</picture>

Full-stack practice app: **counterApp**, a per-user counter behind Google sign-in.

## How it works

- `counterApp/Server/App.js`: an Express server that runs the Google OAuth 2.0 / OpenID Connect flow (`/authentication/url`, `/authentication/token`), issues a JWT, and stores users and their counts in MongoDB with Mongoose. `/api/counter` reads the count and `/api/counter/increment` increments it.
- `counterApp/Client/`: a React app with a "Login with Google" page, an OAuth callback page and the counter.

## Configuration

The server reads its settings from environment variables:

`CLIENT_ID`, `PROJECT_ID`, `AUTH_URL`, `TOKEN_URL`, `CLIENT_SECRET`, `REDIRECT_URL`, `CLIENT_URL`, `TOKEN_SECRET`, and `PORT` (default 5001).

## Run

```bash
cd counterApp/Server && npm install && node App.js
cd counterApp/Client && npm install && npm start
```

The client calls a deployed server URL in `src/components/Login.jsx`. Change it to `http://localhost:5001` to run everything locally.
