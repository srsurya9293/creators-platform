# Product Requirements Document

## 1. Product overview

Creator Platform is a web app for creators to register, sign in, and manage their own text posts. The implemented product supports drafts and published status labels, five categories, and a paginated dashboard. Public post browsing and audience features are not present in the implementation.

## 2. Evidence and requirement status

The repository contains no product brief or formally approved requirements document. The only existing README is a generic React/Vite template. Therefore:

- **Implemented behavior** below is confirmed by routes, components, controllers, schemas, and configuration.
- **Repository-stated copy** is limited to claims and labels displayed in the UI; it is not treated as proof that the capability exists.
- **Inferred requirements** are reasonable descriptions of implemented behavior, not confirmed product commitments.
- **Unverified** means the repository does not provide enough evidence to make a claim.

## 3. Problem statement

The application presents itself as a place to share creator stories, and its working flows let an account holder create and manage their own posts. A formal user problem, audience research, and business rationale are not documented. The narrower product need inferred from the implementation is a simple authenticated interface for storing and maintaining creator-authored posts.

## 4. Objectives

### Evident from implementation

- Let visitors register and log in.
- Let authenticated users create, list, edit, and delete their own posts.
- Allow each post to have a category and draft/published status.
- Provide a paginated dashboard for a user's posts.
- Protect private operations using bearer-token authentication and ownership checks on post mutations/read-by-ID.

### Statements shown in UI, not verified product capabilities

The home page says creators can “publish, connect, and grow” and advertises “Build Audience” and “Rich Editor.” No follower system, audience analytics, or rich formatting editor is implemented. These statements should not be interpreted as confirmed objectives or delivered behavior.

## 5. Target users and use cases

| User | Evidence / use case |
|---|---|
| Visitor | Can view home page and register or log in. |
| Registered creator / authenticated user | Can access dashboard, create posts, edit/delete own posts, and use the authenticated user API. |
| Administrator or moderator | No role, admin workflow, or elevated authorization is implemented. |

## 6. Core implemented features

1. **Account registration:** name, email, and password submitted to `/api/users/register`; password hashed before persistence.
2. **Login:** credentials checked against stored hash; successful login returns a JWT and safe user profile data.
3. **Session restoration:** browser stores token and user in `localStorage`; app reads them at initialization.
4. **Post management:** authenticated creation, paginated own-post list, owner-checked detail lookup, update, and delete.
5. **Post metadata:** title, content, category (`Technology`, `Lifestyle`, `Travel`, `Food`, `Other`) and status (`draft`, `published`).
6. **Navigation and feedback:** route guards, loading/error states, confirmation before deletion, and toast feedback.
7. **Backend connectivity check:** home page button calls `/api/health`.

## 7. Functional requirements

The statements below are inferred from existing behavior, not from an approved product specification.

| ID | Requirement inferred from implementation | Acceptance criteria observable in code/UI |
|---|---|---|
| FR-01 | A visitor can register with name, email, password, and matching confirmation. | Client validates name length 2–50, basic email format, password length ≥6, and matching confirmation; successful API response shows success and navigates to login after a delay. |
| FR-02 | A visitor can sign in with email and password. | Successful `POST /api/auth/login` stores returned user/token and navigates to the intended protected route or dashboard. Invalid credentials produce an error response and visible message. |
| FR-03 | A returning browser session is restored from local storage. | `AuthProvider` reads `token` and `user`; malformed user JSON clears both values; protected routes display loading while restoration runs. |
| FR-04 | An unauthenticated visitor cannot use protected client pages or API routes. | Client route guard redirects to login; server `protect` returns 401 for absent/invalid bearer token. |
| FR-05 | An authenticated user can create a post. | Form accepts title, content, category, status; client and server require title/content, content minimum 10; API sets author from authenticated user. |
| FR-06 | An authenticated user can see their own posts in a dashboard. | `GET /api/posts` filters on `req.user._id`, newest first, defaults to page 1 / 10 items, and returns pagination metadata. |
| FR-07 | A user can edit or delete their own post. | API checks ownership; UI offers edit and delete actions; delete requires browser confirmation. |
| FR-08 | Users can set post status to draft or published and choose one of five categories. | Mongoose enum constraints enforce supported values; create/edit forms provide matching select options. |
| FR-09 | An authenticated user can update or delete their own profile. | User endpoints compare `:id` with authenticated ID and reject a different ID with 403. |
| FR-10 | A user can test backend reachability from the home page. | Button requests `/api/health` and renders response message or fetch error. |

## 8. User workflows

### Registration and login

1. Visitor selects Register and submits the form.
2. Client checks fields; API checks required values, rejects an already registered email, hashes password, and stores a user.
3. The UI confirms account creation and moves the user to Login.
4. On valid credentials, API responds with token/user; frontend saves both and redirects to `/dashboard` or the originally requested protected route.

### Create and manage posts

1. Authenticated user opens `/create`, enters title/content and selects category/status.
2. The client validates required text and content length and posts JSON with its bearer token.
3. Server validates authentication and required fields, assigns the current user as author, and persists the post.
4. Dashboard loads the user's posts, newest first, 10 per page; user can move pages, edit a post, or confirm deletion.

## 9. Non-functional requirements and constraints

Only the following implementation qualities can be stated from repository evidence; no formal service-level targets are documented.

- **Security behavior:** passwords are hashed with bcrypt; password field is excluded from normal user queries; JWT protects private endpoints; post operations and profile writes check ownership as described above.
- **Persistence:** MongoDB is accessed with Mongoose; local fallback database URI is configured.
- **Client/API behavior:** Axios timeout is 10 seconds; CORS allows configured client origin and credentials.
- **Usability behavior:** forms expose validation/error/loading states; dashboard supports empty state, pagination, and delete confirmation.
- **Runtime constraint:** local Vite proxy points to port 5000 while API fallback port is 5173. Running the provided scripts without a `PORT` override can cause a port collision and proxy mismatch.
- **No measurable NFRs:** throughput, availability, recovery, accessibility conformance, browser support, data retention, privacy policy, and uptime targets are unspecified.

## 10. Dependencies

- A reachable MongoDB instance and `MONGODB_URI` (or local default).
- `JWT_SECRET` configured for signing and verification; optional `JWT_EXPIRE`.
- Browser frontend reachable at the `CLIENT_URL` allowed by API CORS.
- Client API URL (`VITE_API_URL`) or local development proxy.
- Node/npm and package dependencies listed in root, `client/package.json`, and `server/package.json`.

The repository does not document production deployment, database provisioning, backup strategy, or secret management.

## 11. Out of scope in the current implementation

These are not implemented or verifiable and must not be treated as shipped requirements:

- Public feed, public post pages, search, discovery, or audience-facing publication pages.
- Followers, comments, likes, sharing, analytics, or creator growth tools.
- Rich-text editing, media/image uploads, drafts autosave, scheduling, or notifications.
- Password reset, email verification, social login, multi-factor authentication, or role-based administration.
- Real-time collaboration or Socket.IO business events.
- Mobile application or production deployment platform.

## 12. Future improvements (proposals only)

The following are possible product/design improvements, not committed requirements and not implemented features:

- Clarify whether “published” posts should be accessible to the public; currently all post routes require authentication and reads are owner-scoped.
- Align the landing-page audience/rich-editor messaging with delivered functionality or define requirements and implementation for those capabilities.
- Add verified API schema/documentation, formal product requirements, environment examples, and deployment guidance.
- Define measurable security, availability, accessibility, and performance requirements.
- Consider bounds validation for pagination and consistent API error responses.

## 13. Assumptions and items that could not be verified

- No approved product requirements, target market, personas, success metrics, or acceptance test suite is included.
- “Creator” is inferred from product naming and UI copy; user roles are not represented in the data model.
- `published` is a stored status label only. Public visibility or distribution is not demonstrated.
- The home page's advertised “Build Audience” and “Rich Editor” functions are not present in source behavior.
- A `ViewPost` placeholder component exists but is not routed; post detail is used by the edit page only.
- The Socket.IO connection has no defined product-level outcome beyond connection logging.
