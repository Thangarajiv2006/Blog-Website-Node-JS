# Fullstack Blog

A simple full-stack blog site with user authentication, posts, and a comments section. This repository contains a minimal Express + MongoDB backend and a small client-side single-page app located in `public/`.

## Features

- User sign up / login (session-based)
- Create, read, update, delete posts (only the author can modify their posts)
- Add and delete comments on posts (only the comment author can delete their comment)
- Simple client UI (vanilla JS) in `public/` that consumes the API

## Tech stack

- Node.js + Express
- MongoDB (Mongoose)
- express-session + connect-mongo for session storage
- Client: static `index.html`, `app.js`, `styles.css`

## Project structure

- `server.js` - Express server and route mounting
- `routes/` - API route handlers (`auth.js`, `posts.js`, `comments.js`)
- `models/` - Mongoose models (`User.js`, `Post.js`, `Comment.js`)
- `public/` - Static frontend (served from `/`)
- `package.json` - dependencies and scripts

## Prerequisites

- Node.js (v14+ recommended)
- npm
- A running MongoDB instance (local or remote)

## Environment variables

Create a `.env` file at the project root (not checked into source) with the following values as needed:

- `MONGODB_URI` - MongoDB connection string (default: `mongodb://localhost:27017/blog`)
- `SESSION_SECRET` - secret used to sign session cookies
- `PORT` - port to run the server (default: `5000`)

Example `.env`:

MONGODB_URI=mongodb://localhost:27017/blog
SESSION_SECRET=replace-with-a-secure-secret
PORT=5000

## Install

Open PowerShell in the project root and run:

```powershell
npm install
```

## Run

- Development (with nodemon):

```powershell
npm run dev
```

- Production / normal start:

```powershell
npm start
```

The server listens on `http://localhost:5000` by default and serves the single-page client from `/`.

## API

Base path: `/api`

Auth

- POST `/api/auth/signup` - Create a user

  - body: { username, email, password }
  - response: 201 on success

- POST `/api/auth/login` - Login

  - body: { email, password }
  - response: 200 + user object and session set

- GET `/api/auth/me` - Get current user (returns session user if logged in)

- POST `/api/auth/logout` - Logout (destroys session)

Posts

- GET `/api/posts` - Get all posts (populates author)
- GET `/api/posts/:id` - Get a single post
- POST `/api/posts` - Create a post (requires auth)
  - body: { title, content }
- PUT `/api/posts/:id` - Update a post (requires auth; only author)
  - body: { title?, content? }
- DELETE `/api/posts/:id` - Delete a post (requires auth; only author)

Comments

- GET `/api/comments?postId=<postId>` - Get comments for a post (populates author)
- POST `/api/comments` - Create comment (requires auth)
  - body: { content, postId }
- DELETE `/api/comments/:id` - Delete comment (requires auth; only comment author)

Notes about auth: The app uses cookie-based sessions (`express-session`) stored in MongoDB via `connect-mongo`. The frontend uses fetch calls to endpoints on the same origin and relies on the session cookie for auth.

## Models (summary)

- User

  - username: String, required, unique
  - email: String, required, unique
  - password: String, required (hashed before save)
  - createdAt: Date

- Post

  - title: String, required
  - content: String, required
  - author: ObjectId -> User, required
  - createdAt, updatedAt: Date

- Comment
  - content: String, required
  - author: ObjectId -> User, required
  - post: ObjectId -> Post, required
  - createdAt: Date

## Frontend (public/)

- `public/index.html` - Minimal SPA shell
- `public/app.js` - Vanilla JS client that handles routing, renders pages, and calls the API
- `public/styles.css` - Basic styling

The client expects the API at the same origin and uses the session cookie provided by the server to authenticate requests that require it.

## Troubleshooting

- If you see `MongoDB connection error`, ensure `MONGODB_URI` is correct and MongoDB is running.
- If sessions are not persisting, verify `SESSION_SECRET` is set and the `connect-mongo` store is connecting.

## Security notes

- Passwords are hashed with bcrypt before save.
- For production, ensure `NODE_ENV=production` and `SESSION_SECRET` is a secure secret. Use HTTPS and set `cookie.secure=true` in production.

## Contributing

Contributions are welcome. Open an issue or submit a PR for bug fixes and improvements.

## License

MIT (or choose your preferred license)

---

If you'd like, I can also:

- Add quick API examples (curl or fetch) for each endpoint
- Add a small `.env.example` file and a CONTRIBUTING.md
- Add a tiny health-check route or a README badge

Tell me which of the above you'd like next.
