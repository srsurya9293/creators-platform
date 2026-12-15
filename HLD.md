# High-Level Design

## 1. Overview

Creator Platform is a web application for account registration and login, plus author-owned creation and management of text posts. The implementation supports draft and published post states, categories, and a paginated personal dashboard. The home page presents broader creator-oriented messaging, but features such as public discovery, followers, and rich text editing are not implemented in the inspected code.

## 2. System architecture

The project is a client/server application. A React single-page application communicates with an Express JSON API. The API stores users and posts in MongoDB through Mongoose. JWT bearer tokens protect private API operations. Socket.IO is initialized for connection lifecycle logging; no application events or real-time product behavior are implemented.

```mermaid
flowchart LR
  Browser[Browser: React SPA]
  Vite[Vite development server :5173]
  API[Express API and Socket.IO HTTP server]
  Auth[JWT authentication middleware]
  Controllers[Route controllers]
  Mongo[(MongoDB: User and Post collections)]
  Browser -->|loads SPA| Vite
  Browser -->|Axios JSON API requests| API
  Browser -. Socket.IO connection .-> API
  Vite -. proxies relative /api health check .-> API
  API --> Auth
  Auth --> Controllers
  Controllers --> Mongo
```

Axios uses an absolute default base URL of `http://localhost:5000`, so those calls do not pass through Vite's proxy. The relative `/api/health` fetch from `ConnectionTest.jsx` does use that proxy in development. The dotted Socket.IO line represents the dashboard connection used only to log connect/disconnect status; no server-side business messages are defined.

## 3. Major components

| Component | Responsibility |
|---|---|
| `client/src` | React UI, routing, local authentication state, API client, and forms |
| `server/server.js` | Express app, HTTP server, CORS, JSON parsing, route mounting, Socket.IO, health and error routes |
| `server/routes` | Maps API paths and HTTP methods to controllers and `protect` middleware |
| `server/controllers` | Registration/login, user CRUD, post CRUD, ownership checks, and response construction |
| `server/models` | Mongoose schemas for users and posts |
| `server/middleware/auth.js` | Reads and verifies bearer JWTs, loads the user, attaches `req.user` |
| `server/middleware/errorHandler.js` and `server/utils/AppError.js` | Standardizes errors passed through Express middleware |
| `server/config/database.js` | Connects to MongoDB using `MONGODB_URI` or a local default |

## 4. Frontend architecture

`client/src/main.jsx` mounts `App` under React Strict Mode. `App.jsx` configures React Router, wraps routes in `AuthProvider`, and renders shared header/footer and toast notifications. `/` is public; `/login` and `/register` redirect authenticated users to `/dashboard`; `/dashboard`, `/create`, and `/edit/:id` are guarded by `ProtectedRoute`.

`AuthContext.jsx` restores `token` and `user` from browser `localStorage`, exposes login/logout helpers, and provides a loading state. `services/api.js` configures Axios, attaches a bearer token to requests, and clears stored credentials on HTTP 401. Pages call this shared API client. The dashboard uses the Socket.IO client for connect/disconnect logging.

## 5. Backend architecture

`server/server.js` loads dotenv, starts the MongoDB connection, creates an Express app and Node HTTP server, attaches Socket.IO, then installs CORS and JSON parsing before mounting `/api/users`, `/api/auth`, and `/api/posts`. A health route and intentional error route follow the API routes; unmatched requests become `AppError(404)`, followed by the global error handler.

Routes delegate to controller functions. `protect` guards private user and all post routes. Controllers use Mongoose models directly; there is no separate service layer or repository layer in this implementation.

## 6. Data and persistence

MongoDB is the persistent store. `User` documents contain name, email, password hash, and Mongoose timestamps. `Post` documents contain title, content, author reference, category, status, and timestamps. `Post.author` is an ObjectId reference to `User`; there is no explicit cascade delete when a user is removed. Password is excluded from query results by default. Post listing is filtered to the authenticated author, sorted newest first, and paginated.

## 7. Integrations and external services

| Integration | Use in code |
|---|---|
| MongoDB / Mongoose | User and post persistence |
| Socket.IO | Connection lifecycle; no domain events currently |
| Axios | Browser-to-API HTTP requests |
| bcrypt | Password hashing and comparison |
| jsonwebtoken | Login token creation and bearer token verification |

No other third-party API, hosted storage, analytics, mail, or payment integration is present. The code does not identify a production MongoDB provider or hosting platform.

## 8. High-level data flow

1. A user submits a registration or login form in the browser.
2. The frontend sends JSON to the corresponding `/api` endpoint.
3. The controller validates required fields, calls Mongoose, and returns JSON. Registration hashes the password with bcrypt; login compares the submitted password and signs a JWT.
4. Login data is kept in React context and browser `localStorage`. Later API calls add `Authorization: Bearer <token>`.
5. `protect` verifies the token, loads its user, and assigns `req.user`; controllers then scope reads and mutations to that user where appropriate.
6. Mongoose persists changes and API responses return the result or an error.

## 9. Authentication and authorization

Authentication uses JWTs signed with `JWT_SECRET`, with expiry set by `JWT_EXPIRE` or `7d`. The token payload carries `userId`. The client stores the token in `localStorage` and sends it as a bearer token. `protect` rejects missing/invalid tokens and missing users. User profile update/delete and post get/update/delete enforce ownership in controller code. `GET /api/users` and `GET /api/users/:id` require authentication but do not restrict which authenticated user records are visible.

## 10. Deployment and runtime configuration

The repository defines local development scripts only. The root `dev` script starts client and server using `concurrently`; Vite is configured on port 5173 and proxies `/api` to `http://localhost:5000`. The API uses `PORT` when set, otherwise `5173`, which differs from the proxy target and collides with Vite if both defaults are used. `VITE_API_URL` configures the browser Axios and Socket.IO URL. The API reads `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRE`, and `CLIENT_URL`; no environment example or production deployment configuration is present.

## 11. Technology stack

| Area | Technologies found in package/config/source |
|---|---|
| Frontend | React 19, React DOM, React Router 7, Vite 8, Axios, `react-hot-toast`, `socket.io-client` |
| Backend | Node.js ES modules, Express 5, Socket.IO 4, Mongoose 9, MongoDB |
| Security/utilities | bcrypt 6, jsonwebtoken 9, cors, dotenv |
| Development | npm, concurrently, nodemon, ESLint |

## 12. Verified gaps and assumptions

- No deployment target, production topology, CI pipeline, or production environment configuration can be verified.
- The connection test reports a database status string, but `/api/health` returns the literal `database: 'Connected'`; it does not inspect live database readiness.
- The server invokes `connectDB()` without awaiting it before listening. Startup/readiness behavior is therefore not exposed as a deployment contract.
- The landing page describes audience growth and a rich editor, but no follower model or rich editor is implemented.
- `ViewPost.jsx` exists as a placeholder but is not registered as a route.
