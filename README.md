# Lost and Found

A lost and found web application where people can post items they have lost or found and browse what others have reported. This is an academic MVP with a separate client and server.

## Features

- View lost items
- View found items
- Post a lost item
- Post a found item
- REST API backed by MongoDB

## Tech stack

- Frontend: React with Vite (in `client/`)
- Backend: Node.js, Express (in `server/`)
- Database: MongoDB

## How it works

The React client calls the Express API to create and list lost and found item records. The server stores those records in MongoDB and serves them back to the client.

## Getting started

Make sure MongoDB is running locally, then start the backend:

```bash
cd server
npm install
npm run dev
```

The server runs on http://localhost:5000.

In another terminal, start the frontend:

```bash
cd client
npm install
npm run dev
```

The frontend runs on http://localhost:5173.
