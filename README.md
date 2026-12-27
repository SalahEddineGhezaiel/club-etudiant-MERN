# Student Club

A MERN web app to manage a student club: members, events, workshops and reviews.

- **Website:** https://club-etudiant-mern-three.vercel.app
- **API:** https://club-etudiant-mern-w3eo.onrender.com (free plan: the first request can take about a minute)

## Features

- **Members:** register, log in, get a member card, join or leave events, review the events they joined
- **Admins:** also create, edit and delete events, add and delete workshops, delete any review, see all members

## Tech stack

- **Back-end:** Node.js, Express, MongoDB Atlas with Mongoose, JWT, bcrypt
- **Front-end:** React (Vite), Redux Toolkit, React Router, Axios

## Models

| Model | Relation |
|---|---|
| User | name, email, hashed password, role (`admin` or `member`) |
| MemberCard | 1:1 with User |
| Event | N:N with User (`participants`) |
| Workshop | belongs to one Event (1:N) |
| Review | one per user and per event |

## Run locally

Requires Node.js 22 and a MongoDB database.

1. In `backend/` and in `frontend/`, copy `.env.example` to `.env`. In `backend/.env`, fill in `MONGO_URI` and `JWT_SECRET`.
2. Start the API:

   ```bash
   cd backend
   npm install
   npm run dev
   ```

3. In a second terminal, start the website, then open http://localhost:5173:

   ```bash
   cd frontend
   npm install
   npm run dev
   ```

New accounts are members. To make an admin, change the user's `role` to `admin` in the database.

## Project structure

```
backend/    config, models, controllers, routes, middlewares
frontend/   src/api, store, components, pages, utils
```
