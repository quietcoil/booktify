# Booktify

> Unravel the secret of books.

A book catalog with a personal **reading log**. Browse books by genre, open their details and keep
track of what you're reading. Admins manage the catalog and users through a protected REST API.

**Status:** work in progress. The API is complete; the front end is partly built.

## Features

- **Catalog:** title, author, synopsis, publisher, language, pages, ISBN-10, cover and genres, across 30+ fiction and non-fiction genres.
- **Reading log:** each user tags books as *Reading*, *Completed*, *Paused*, *Dropped*, *To read* or *Favorites*.
- **Auth:** sign up and log in with hashed passwords (bcrypt) and JWT.
- **Roles:** only admins can create, edit or delete books and users.

## Stack

| | |
|---|---|
| **Front end** | Vue 3 · Vue Router · Tailwind CSS · Axios · Vite |
| **Back end** | Node.js · Express · MongoDB + Mongoose · JWT · bcrypt |

## API

| Method | Route | Access |
|---|---|---|
| `POST` | `/api/auth/signup` · `/api/auth/login` | public |
| `GET` | `/api/books` · `/api/books/:id` | public |
| `POST` `PUT` `DELETE` | `/api/books[/:id]` | admin |
| `GET` `PUT` `DELETE` | `/api/users/profile/:id` | the user |
| `POST` `PUT` | `/api/users/profile/:id/log` | the user (reading log) |
| `GET` `POST` `PUT` `DELETE` | `/api/users[/:id]` | admin |

## Run it locally

You need Node.js and MongoDB running on `localhost:27017`.

```sh
# API → http://localhost:3002
cd back-end && npm install && node config.js

# front end → http://localhost:5173
cd front-end && npm install && npm run dev
```

```
back-end/   api/{controllers, middlewares, models, routes} · database/ · config.js
front-end/  src/{views, components, router, services, data}
```
