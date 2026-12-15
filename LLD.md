# Low-Level Design

## 1. Repository structure

```text
.
├── package.json                 # Root scripts / concurrently
├── client/
│   ├── package.json             # Vite scripts and browser dependencies
│   ├── vite.config.js           # React plugin, port 5173, /api proxy
│   ├── index.html
│   └── src/
│       ├── main.jsx, App.jsx
│       ├── context/AuthContext.jsx
│       ├── services/api.js, socket.js
│       ├── pages/               # Home, Login, Register, Dashboard, CreatePost, EditPost, ViewPost
│       └── components/          # layout and common UI components
└── server/
    ├── package.json
    ├── server.js
    ├── config/database.js
    ├── models/User.js, Post.js
    ├── routes/authRoutes.js, userRoutes.js, postRoutes.js
    ├── controllers/authController.js, userController.js, postController.js
    ├── middleware/auth.js, errorHandler.js
    └── utils/AppError.js
```

Other relevant root files are `.gitignore` and `client/README.md` (the latter is the default React/Vite template guide). No root README, server README, `.env.example`, or test files are present in the inspected tree.

## 2. Client modules and interactions

| File | Responsibility |
|---|---|
| `client/src/main.jsx` | Mounts `<App />` inside `React.StrictMode` |
| `client/src/App.jsx` | Router, shared `Header`/`Footer`, `AuthProvider`, toast host, route declarations, not-found view |
| `client/src/context/AuthContext.jsx` | `AuthProvider`, `useAuth`, credential restore, `login`, `logout`, `isAuthenticated` |
| `client/src/services/api.js` | Axios base URL, 10-second timeout, JSON content type, bearer request interceptor, 401 storage cleanup |
| `client/src/services/socket.js` | Socket.IO client with `autoConnect: false` and credentials enabled |
| `ProtectedRoute.jsx` / `PublicRoute.jsx` | Show loading state then redirect according to auth state |
| `pages/Login.jsx` / `Register.jsx` | Client-side form validation and auth API submissions |
| `pages/Dashboard.jsx` | Fetches own posts, pagination, delete confirmation and Socket.IO lifecycle logs |
| `pages/CreatePost.jsx` / `EditPost.jsx` | Post creation and editing forms |
| `components/layout/Header.jsx` | Home/authenticated navigation and logout |
| `components/common/ConnectionTest.jsx` | Calls `/api/health` through the Vite `/api` proxy |
| `PostCard.jsx`, `CategoryTag.jsx`, `AuthorBadge.jsx`, `LoadingSpinner.jsx` | Small presentation components; `ViewPost.jsx` is placeholder-only and unused in routing |

## 3. API contract

All routes are mounted under `/api`. Except registration, login, health, and error test, routes listed as protected require `Authorization: Bearer <JWT>`. JSON responses use `success` and `message` fields where shown by the controller. Error shapes vary: errors sent through `errorHandler` are `{ success: false, message }`; some auth/user controller catch blocks also expose an `error` string.

| Method and path | Auth | Request | Success response |
|---|---|---|---|
| `POST /api/users/register` | Public | `{ name, email, password }` | `201 { success, message, data: user }`; password removed from result |
| `POST /api/auth/login` | Public | `{ email, password }` | `200 { success, message, token, user: { id, name, email, createdAt } }` |
| `GET /api/users` | Bearer | None | `200 { success, count, data: users[] }`; password excluded |
| `GET /api/users/:id` | Bearer | Path `id` | `200 { success, data: user }` or 404 |
| `PUT /api/users/:id` | Bearer; self only | Optional `{ name, email }` | `200 { success, message, data: user }` |
| `DELETE /api/users/:id` | Bearer; self only | Path `id` | `200 { success, message }` |
| `POST /api/posts` | Bearer | `{ title, content, category?, status? }` | `201 { success, message, data: post }`; author derived from token |
| `GET /api/posts?page=1&limit=10` | Bearer | Optional pagination query | `200 { success, data: posts[], pagination: { page, limit, total, totalPages, hasNextPage, hasPrevPage } }`; current user's posts only |
| `GET /api/posts/:id` | Bearer; owner only | Path `id` | `200 { success, data: post }`, populated author name/email |
| `PUT /api/posts/:id` | Bearer; owner only | Optional `{ title, content, category, status }` | `200 { success, message, data: post }` |
| `DELETE /api/posts/:id` | Bearer; owner only | Path `id` | `200 { success, message }` |
| `GET /api/health` | Public | None | `200 { message, timestamp, database: 'Connected' }` (literal value) |
| `GET /api/error-test` | Public | None | Intentionally passes a 500 `AppError` to global handler |

Login returns 400 when email/password are absent and 401 for invalid credentials. Registration returns 400 for missing fields or an existing email. Controller validation and Mongoose validation may produce other status behavior; malformed IDs and validation exceptions are caught in controller-specific catch blocks or forwarded according to that controller.

### Route mapping

- `server/routes/authRoutes.js`: `POST /login` → `loginUser`.
- `server/routes/userRoutes.js`: `POST /register` → `registerUser`; other four user routes use `protect`.
- `server/routes/postRoutes.js`: all five routes use `protect`. `GET /:id` dispatches to imported `getPostById`, an alias of `getPost`.

## 4. Persistence models

### `User` (`server/models/User.js`)

| Field | Type | Rules |
|---|---|---|
| `name` | String | Required, trimmed, 2–50 characters |
| `email` | String | Required, unique index, lowercase, trimmed, regex format validation |
| `password` | String | Required, minimum 6 characters, `select: false`; stored as bcrypt hash by registration controller |
| `createdAt`, `updatedAt` | Date | Added by schema timestamps |

### `Post` (`server/models/Post.js`)

| Field | Type | Rules |
|---|---|---|
| `title` | String | Required, trimmed, max 100 characters |
| `content` | String | Required, minimum 10 characters |
| `author` | ObjectId | Required, ref `User` |
| `category` | String | Enum `Technology`, `Lifestyle`, `Travel`, `Food`, `Other`; default `Other` |
| `status` | String | Enum `draft`, `published`; default `draft` |
| `createdAt`, `updatedAt` | Date | Added by schema timestamps |

The relationship is one user to many posts via `Post.author`. There is no modeled reverse collection field or deletion cascade. Post listing populates author `name` and `email`.

## 5. Service and controller behavior

No standalone service module exists; controllers orchestrate model calls directly.

- `registerUser`: checks required values, searches by email, hashes password with `bcrypt.hash(password, 10)`, creates user, removes password from response.
- `loginUser`: validates presence, fetches email with `.select('+password')`, compares using `bcrypt.compare`, signs JWT with `{ userId }`, `JWT_SECRET`, and expiry `JWT_EXPIRE || '7d'`.
- `getPosts`: parses `page` and `limit` with defaults 1 and 10, computes `skip = (page - 1) * limit`, queries by `author`, sorts `{ createdAt: -1 }`, applies skip/limit, populates author and separately counts documents.
- `createPost`: requires title/content and sets author from `req.user._id` rather than trusting request author.
- `getPost` / `getPostById`: loads and populates author, returns 404 if absent, checks owner ID before returning.
- `updatePost`: checks existence and owner, updates only truthy supplied values, then calls `.save()`.
- `deletePost`: checks existence and owner, then removes document.
- User update/delete compare route `id` with authenticated user ID; user read endpoints do not enforce self-only access.

## 6. Middleware and authentication flow

`protect` reads the `Authorization` header only when it starts with `Bearer`, splits on a space, verifies with `jwt.verify(token, process.env.JWT_SECRET)`, and loads the user by `decoded.userId` with password excluded. It assigns the document to `req.user` then calls `next()`. Missing token and missing user yield 401 `AppError`; verification exceptions are logged and converted to 401.

`AppError` stores `statusCode`, string `status` (`fail` for 4xx, `error` otherwise), and `isOperational`. `errorHandler` responds with its status code or 500 and `{ success: false, message }`. An Express not-found middleware passes a 404 `AppError` onward. Auth and user controller catch blocks sometimes respond directly rather than calling the global handler.

```mermaid
sequenceDiagram
  participant U as Browser user
  participant C as React client
  participant A as Express API
  participant P as protect middleware
  participant M as Mongoose / MongoDB
  U->>C: Submit login email and password
  C->>A: POST /api/auth/login (JSON)
  A->>M: Find user including password hash
  M-->>A: User document
  A->>A: bcrypt.compare; sign JWT
  A-->>C: token and safe user data
  C->>C: Store token/user in AuthContext and localStorage
  U->>C: Request private operation
  C->>A: API request with Bearer token
  A->>P: Verify JWT and resolve user
  P->>M: Find user by decoded userId
  M-->>P: User document
  P->>A: Attach req.user and continue
  A->>M: Controller operation scoped/checked by owner
  M-->>A: Result
  A-->>C: JSON response
```

## 7. Post creation workflow

```mermaid
sequenceDiagram
  participant U as User
  participant F as CreatePost.jsx
  participant X as services/api.js
  participant R as postRoutes.js
  participant P as protect
  participant K as postController.js
  participant D as MongoDB
  U->>F: Enter title, content, category, status
  F->>F: Check title/content and 10-character content minimum
  F->>X: POST /api/posts with form JSON
  X->>X: Attach localStorage bearer token
  X->>R: POST /api/posts
  R->>P: Verify token and load user
  P->>K: Set req.user and continue
  K->>K: Require title/content; author = req.user._id
  K->>D: Post.create
  D-->>K: Created post
  K-->>F: 201 success/data
  F-->>U: Show success toast; navigate to dashboard
```

## 8. Validation, errors, and operational behavior

- Client forms validate required fields and selected formats before submission. Registration checks name length 2–50, basic email shape, password length ≥6, and confirmation match. Login checks nonempty email and password plus a basic email shape. Create post checks title/content nonempty and content length ≥10.
- Mongoose schemas enforce model-level required fields, lengths, enum values, email regex, uniqueness, and trimming/lowercase rules. The API also checks required registration/login/post fields.
- The create form limits title input to 100 characters; the edit form does not set that HTML `maxLength`, though the schema enforces the limit on save.
- Axios has a 10-second timeout. Its response interceptor removes local credentials on 401 but does not update React context or navigate directly; some page handlers navigate to login on 401.
- `connectDB` exits the process on connection failure. `server.js` calls it without awaiting before starting the listener.
- `GET /api/health` reports a timestamp and hard-coded database string rather than testing connectivity.
- Pagination query values are parsed with `parseInt` but are not clamped or validated for positive bounds.

## 9. Runtime configuration and known implementation details

| Variable | Read by | Default / behavior |
|---|---|---|
| `MONGODB_URI` | `config/database.js` | `mongodb://localhost:27017/creators-platform` |
| `PORT` | `server.js` | `5173` (Vite proxy targets 5000) |
| `CLIENT_URL` | `server.js` CORS and Socket.IO | `http://localhost:5173` |
| `JWT_SECRET` | login controller and `protect` | No code default; required for signing/verifying |
| `JWT_EXPIRE` | login controller | `7d` |
| `VITE_API_URL` | client API and socket services | `http://localhost:5000` |

The environment variable names can be verified from source, but no environment example, production values, deployment instructions, or secret provisioning process is included.
