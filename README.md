# Hive — Social Media Platform

A full-stack social media platform built with **Next.js, React, Prisma and PostgreSQL**. Users can register, post, comment, like, follow each other and browse a personalized feed. A live statistics dashboard summarizes engagement across the platform.

Built by a team of four for the **Web Development** course at Qatar University (March–May 2026).

## Features

- **Accounts:** registration and login with session handling
- **Posts and comments:** create, view and delete posts, with comment threads under each post
- **Likes and follows:** composite primary keys prevent duplicate likes or follows at the database level
- **Personalized feed:** posts from the people you follow, plus a "discover users" view
- **Profiles:** each user's posts, followers and following lists
- **Dark mode**
- **Platform statistics dashboard** (`/statistics`):
  - totals for users, posts, likes, comments and follows
  - averages per user and per post
  - leaderboards for the most-followed and most active users
  - bar charts of the most-liked and most-commented posts
  - word-frequency clouds for post and comment text

## Architecture

```
public/            Static HTML/CSS/JS client (feed, post, profile, login, register)
src/app/api/       Next.js route handlers (REST API)
  auth/            register, login
  posts/           CRUD, per-user posts, nested comments
  comments/  likes/  follow/  feed/
  users/           profile, followers, following, discover
  statistics/      aggregated platform metrics
src/app/statistics Next.js + React statistics dashboard
src/repos/         Repository layer: all Prisma queries, kept separate from routes
prisma/            Schema, migrations and seed script
```

The data model has five entities: `User`, `Post`, `Comment`, `Like` and `Follow`, with cascading deletes. All database access goes through a repository layer, so the API routes stay thin.

## Running locally

Requirements: Node.js (or Bun) and a PostgreSQL database.

```bash
cd cmps350-team5
npm install
echo 'DATABASE_URL="postgresql://USER:PASSWORD@localhost:5432/hive"' > .env
npx prisma generate
npx prisma migrate deploy
npx prisma db seed     # optional: generates sample users, posts, likes and follows
npm run dev
```

Then open http://localhost:3000.

## My contributions (Ali Saleh)

- Built the **statistics feature** end to end: the statistics repository and aggregation queries, the `/api/statistics` route, and the React dashboard page
- Built the **profile page** and its navigation
- Redesigned the **feed and post pages**, added **dark mode** and improved delete flows
- Fixed client-side bugs (session checks, navigation, like-button behavior) and Prisma issues

## Team

Wael (Vael) Fazelrahman · Ali Saleh · Laith · Mohammed

## Possible improvements

- Hash passwords (for example with bcrypt) instead of storing them as plain text
- Add automated tests for the API routes
- Deploy the app with a hosted PostgreSQL database
