# 🎬 Video Platform Backend

A production-style REST backend for a video-sharing platform (think a lean YouTube), built with **Node.js, Express 5 and MongoDB**.
It covers the user and channel layer end to end: secure auth with rotating tokens, media uploads to the cloud, subscriptions and watch history, all powered by MongoDB aggregation pipelines.

![Node.js](https://img.shields.io/badge/Node.js-0f172a?style=flat-square&logo=nodedotjs&logoColor=5FA04E)
![Express](https://img.shields.io/badge/Express_5-0f172a?style=flat-square&logo=express&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-0f172a?style=flat-square&logo=mongodb&logoColor=47A248)
![JWT](https://img.shields.io/badge/JWT-0f172a?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-0f172a?style=flat-square&logo=cloudinary&logoColor=3448C5)

---

## ✨ Highlights

- **Access + refresh token auth.** Short-lived JWT access tokens and long-lived refresh tokens, sent as `httpOnly` + `secure` cookies. The refresh token is stored on the user and checked on rotation, so logout really revokes it.
- **Passwords done right.** bcrypt hashing in a Mongoose `pre("save")` hook that only re-hashes when the password changes, plus `isPasswordCorrect()`, `generateAccessToken()` and `generateRefreshToken()` as model methods.
- **Media pipeline.** Multer saves avatar and cover uploads to a temp folder, they're pushed to **Cloudinary**, and the local file is deleted whether the upload succeeds or fails.
- **Channel profile in one query.** A MongoDB aggregation (`$lookup` → `$addFields` → `$project`) returns subscriber count, channels subscribed to, and whether *you* are subscribed (`$in`), in a single round trip.
- **Watch history with nested lookups.** Videos and each video's owner are resolved in one pipeline, using a sub-pipeline `$lookup` inside a `$lookup`.
- **Clean error handling.** An `asyncHandler` wrapper, a typed `ApiError` and a consistent `ApiResponse` shape on every route.
- **Ready for feeds.** The Video model ships with `mongoose-aggregate-paginate-v2` for paginated listings.

## 🗺️ API: `/api/v1/users`

| Method | Endpoint | Auth | What it does |
|---|---|:--:|---|
| `POST` | `/register` | – | Create an account with avatar + optional cover image (multipart) |
| `POST` | `/login` | – | Log in with username or email; sets access + refresh cookies |
| `POST` | `/logout` | ✅ | Clear cookies and revoke the stored refresh token |
| `POST` | `/refresh` | – | Rotate tokens using the refresh token |
| `POST` | `/changepassword` | ✅ | Change password after verifying the old one |
| `GET` | `/current-user` | ✅ | Return the logged-in user |
| `PATCH` | `/update-account-details` | ✅ | Update full name and email |
| `PATCH` | `/update-avatar` | ✅ | Replace avatar (Cloudinary) |
| `PATCH` | `/update-cover-image` | ✅ | Replace cover image (Cloudinary) |
| `GET` | `/channel/:username` | ✅ | Channel profile, subscriber counts, `isSubscribed` |
| `GET` | `/watch-history` | ✅ | Watched videos with owner details |

## 🧱 Data model

```
User ──< Subscription >── User (channel)
 │
 └── watchHistory ──> Video ──> owner (User)
```

- **User:** username, email, fullname, avatar, coverImage, watchHistory[], password (hashed), refreshToken
- **Video:** videoFile, thumbnail, title, description, duration, views, isPublished, owner
- **Subscription:** subscriber → channel

## 📁 Project structure

```
src/
├── app.js               Express app: CORS, JSON limits, cookies, routes
├── index.js             Loads env, connects MongoDB, starts the server
├── constants.js
├── db/                  MongoDB connection
├── models/              User, Video, Subscription
├── controllers/         User and channel logic
├── routes/              /api/v1/users
├── middlewares/         verifyJWT, Multer upload
└── utils/               ApiError, ApiResponse, asyncHandler, Cloudinary
```

## 🚀 Run it locally

```bash
git clone https://github.com/architjoke/Javascript-Backend-Learning-Project.git
cd Javascript-Backend-Learning-Project
npm install
cp .env.example .env     # then fill in MongoDB, JWT secrets and Cloudinary keys
npm run dev
```

The server starts on `http://localhost:8000`. Try `POST /api/v1/users/register` from Postman.

## 🛣️ Roadmap

- [x] Users, auth, tokens, uploads, channels, subscriptions, watch history
- [ ] Video upload, publish toggle and paginated feed
- [ ] Comments, likes, playlists and tweets
- [ ] Tests and API docs (Postman collection / OpenAPI)

---

Built by **[Archit Gupta](https://github.com/architjoke)** while going deep on backend fundamentals: auth, data modeling and aggregation pipelines.
