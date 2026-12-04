<div align="center">

# Senac + Asten Training

[Português](README.md) | English

Project from the Full Stack web development training I taught at Senac on behalf of Asten: a to-do list with authentication, built from scratch with **React** on the frontend and **Node.js + Express** on the backend, both in TypeScript.

![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express_5-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

</div>

## About

The training walks step by step through building a complete web application: creating the API, modeling the database, protecting routes with authentication and roles, and consuming everything in a SPA with public and private routes.

The repository has three parts:

- **`backend/` and `frontend/`**: the code built together with the class during the training.
- **`Backend Instruções.txt` and `Frontend Instruções.txt`**: the script for each step, with install commands, `tsconfig` and Vite settings, and the SQL scripts.
- **`treinamento-senac-original/`**: the reference project, with extras such as an admin-only page, a 404 page, a user service and a Bruno collection with the API requests.

## Features

- Sign up and login with bcrypt-hashed passwords and a JWT valid for 1 hour.
- `/auth/@me` route to get the session user.
- CRUD for the authenticated user's tasks, including marking them as completed.
- User routes restricted to admins (`requireRole('admin')`).
- On the frontend, guest-only routes (login and sign-up) and routes that require login (task list).

## Architecture

```mermaid
flowchart LR
    Front["frontend<br/>React + React Router"] -- "fetch + Bearer token" --> API["backend<br/>Express :3000"]
    API --> MW["Middlewares<br/>requireAuth / requireRole"]
    MW --> Ctrl["Controllers"] --> Svc["Services"] --> DB[("MySQL")]
```

| Method | Route | Access |
|---|---|---|
| POST | `/auth/register` | public |
| POST | `/auth/login` | public |
| GET | `/auth/@me` | authenticated |
| GET, POST | `/users` | admin |
| GET, POST | `/todos` | authenticated |
| GET, PUT, DELETE | `/todos/:id` | authenticated |
| PATCH | `/todos/:id/completed` | authenticated |

## Tech stack and what I practiced

| Technology | What I practiced |
|---|---|
| Node.js + Express 5 + TypeScript | Layered API (routes, controllers, services), global error middleware and a custom `HttpError` |
| mysql2 | Parameterized MySQL queries |
| jsonwebtoken + bcrypt | Issuing and validating JWTs and hashing passwords |
| Custom middlewares | `requireAuth` reads the token and injects the user into the request (typed in `express.d.ts`); `requireRole` checks the role |
| SQL (MySQL) | `users` and `todos` tables with a foreign key, `ON DELETE CASCADE`, indexes and roles via `ENUM` |
| React 19 + Vite + TypeScript | SPA with separate components, pages and services, `@/` alias |
| React Router 7 | Nested routes, main layout and `RequireAuth` and `OnlyGuest` guards |
| Context API + custom hook | `AuthProvider` and `useAuth` to share the session |
| tsx, ESLint | Dev reload and linting |

## Getting started

1. Create the MySQL database with the scripts in `Backend Instruções.txt` and adjust the connection in `backend/src/database.ts`.
2. Start the API (port 3000):

```bash
cd backend
npm install
npm run dev
```

3. Start the frontend:

```bash
cd frontend
npm install
npm run dev
```

## Author

**Gabriel Valentim Xavier de Arruda**, Full Stack software developer and Tech Lead, focused on Frontend.

[![Portfolio](https://img.shields.io/badge/Portfolio-valentim.software-8B6CF0?style=flat-square)](https://valentim.software)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-valentim--gab-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/valentim-gab)
[![GitHub](https://img.shields.io/badge/GitHub-Valentim--Gab-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Valentim-Gab)
