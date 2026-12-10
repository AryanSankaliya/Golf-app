# Golf Charity Platform

A full-stack platform connecting golf score tracking with charitable causes and number draws. Users can create an account, record golf scores, choose a charity, and view draw results.

## Features

- Sign up and sign in to a user account.
- Record and review recent golf scores.
- Select a charity to support.
- View draw results and score matches.
- Use admin pages for platform management.
- Preview the dashboard through a demo mode.

> **Demo mode:** The demo page shows sample scores and draw results. Score entry and other controls are disabled there.

## Tech stack

- **Frontend:** React, Vite, React Router, Tailwind CSS
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens and bcrypt

## Run locally

### Backend

Create a ".env" file in the repository root:

```dotenv
MONGO_URI=your-mongodb-connection-string
JWT_SECRET=your-secret-key
```

Install dependencies and start the API:

```bash
cd server
npm install
npm run dev
```

The API uses port `5000` by default.

### Frontend

In a second terminal:

```bash
cd client
npm install
```

Create `client/.env` with the API URL:

```dotenv
VITE_API_URL=http://localhost:5000/api
```

Then start the frontend:

```bash
npm run dev
```

## Live demo

[Open Golf](https://golf-appvercel.vercel.app/)

## Repository

[AryanSankaliya/Golf-app](https://github.com/AryanSankaliya/Golf-app)
