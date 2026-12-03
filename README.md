# Track B — Fullstack Blog Management System

A Sprint project demonstrating persistent cloud storage and Object Data Modeling with **MongoDB Atlas, Mongoose, Express, and Next.js**.

## 1. Features

- MongoDB Atlas connection using a private environment variable.
- Mongoose `User` and `Post` models.
- `POST /users` creates an author.
- `POST /posts` persists a post with an author reference using `Post.create()`.
- `GET /posts` retrieves posts using `Post.find()` and hydrates authors with `.populate()`.
- `DELETE /posts/:id` deletes a post using `Post.findByIdAndDelete()`.
- `GET /posts/recent` sorts newest first and returns at most three posts.
- Next.js UI for creating users and posts, viewing posts, and deleting posts.
- Postman collection included in `postman/`.

## 2. Requirements

- Node.js 18.17+ (Node.js 20 LTS recommended)
- npm
- MongoDB Atlas account and a free cluster
- Postman (for QA)

## 3. MongoDB Atlas setup

1. Sign in to https://www.mongodb.com/atlas and create a free shared cluster.
2. Under **Database Access**, create a database user and password.
3. Under **Network Access**, add your current public IP address. For a temporary learning setup only, `0.0.0.0/0` allows access from anywhere; avoid this for production.
4. Open **Connect → Drivers → Node.js** and copy the connection string.
5. Replace the username, password, and cluster host placeholders. URL-encode special characters in the password.
6. The database name used by this project is `track_b_blog`.

## 4. Configure and start the backend

Open a terminal in the project root:

```bash
cd backend
npm install
```

Copy `backend/.env.example` to `backend/.env` and set your actual URI:

```env
PORT=5000
MONGODB_URI=mongodb+srv://YOUR_USER:YOUR_PASSWORD@YOUR_CLUSTER/track_b_blog?retryWrites=true&w=majority
CLIENT_URL=http://localhost:3000
```

Start the API:

```bash
npm run dev
```

Expected terminal message: `Connected to MongoDB` and `API listening on http://localhost:5000`.

Test `http://localhost:5000/health` in your browser.

## 5. Start the Next.js frontend

Open a second terminal from the project root:

```bash
cd frontend
npm install
```

Copy `frontend/.env.local.example` to `frontend/.env.local` (default URL works for local development), then run:

```bash
npm run dev
```

Open http://localhost:3000.

## 6. API reference

Base URL: `http://localhost:5000`

### Create user
`POST /users`

```json
{
  "name": "Sagar Singh",
  "email": "sagar@example.com"
}
```

Save the returned `_id`; use it as `authorId` when creating a post.

### List users
`GET /users`

### Create post
`POST /posts`

```json
{
  "title": "My First Post",
  "content": "This is saved in MongoDB Atlas.",
  "authorId": "REPLACE_WITH_USER_OBJECT_ID"
}
```

### List posts with author details
`GET /posts`

### Delete a post
`DELETE /posts/REPLACE_WITH_POST_OBJECT_ID`

### Top 3 most recent posts
`GET /posts/recent`

## 7. Postman QA sequence

Import `postman/Track-B-Blog-API.postman_collection.json` into Postman.

1. Run **Health check**.
2. Run **Create user**. Copy `_id` from its response.
3. Open collection variables and replace `authorId` with that ID.
4. Run **Create post**.
5. Run **Get all posts** and verify `authorId` is an object containing the author's name and email. This proves `.populate()` is working.
6. Copy a post `_id`, set collection variable `postId`, and run **Delete post**.
7. Run **Top 3 recent posts** after creating at least four posts; verify at most three results are returned.

## 8. Verify persistence in MongoDB Atlas

In Atlas, open **Database → Browse Collections → track_b_blog**. Check the `users` and `posts` collections. Create a post using Postman, refresh the collections, and confirm the document exists. Restart the backend and query `GET /posts` again to prove that the data is not held only in an in-memory array.

## 9. Three-minute demo plan

- **0:00–0:25** — Introduce the Track B architecture and show the backend running.
- **0:25–1:35** — In Postman create a user, create a post, fetch posts, and show the populated author.
- **1:35–2:10** — Show the recent-posts route and delete a post.
- **2:10–2:40** — Open MongoDB Atlas and show the saved documents in `users` and `posts`.
- **2:40–3:00** — Show the Next.js interface and explain that data loads from the API.

## 10. GitHub safety and deployment

- Commit `.env.example`, never `.env` or `.env.local`.
- Keep database credentials private. If a credential is accidentally pushed, rotate it in Atlas immediately.
- For deployment, set `MONGODB_URI`, `PORT` (if required by host), and `CLIENT_URL` in the backend hosting provider's environment settings. Set `NEXT_PUBLIC_API_URL` in the frontend hosting provider to the deployed backend URL and redeploy.
- Update backend CORS to allow your exact deployed frontend origin.
- This starter is a learning/demo project. Before production, add authentication/authorization, rate limiting, stricter validation, logging, and secure deployment configuration.

## 11. Project structure

```text
track_b_fullstack_blog/
├── backend/
│   ├── src/
│   │   ├── models/
│   │   │   ├── Post.js
│   │   │   └── User.js
│   │   └── routes/
│   │       ├── posts.js
│   │       └── users.js
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/
│   ├── app/
│   │   ├── globals.css
│   │   ├── layout.js
│   │   └── page.js
│   ├── .env.local.example
│   ├── next.config.mjs
│   └── package.json
├── postman/
│   └── Track-B-Blog-API.postman_collection.json
├── Prompts.md
└── README.md
```
