# ecommerce_clothing_store

# Libaas

An online clothing store for eastern and western wear, built with the MERN stack as a web course semester project.

## Features

- Browse, search, filter and sort products
- Cart saved in the browser
- Register and log in (JWT)
- Checkout with Cash on Delivery (Rs. 200 delivery fee)
- View and cancel your orders
- Admin: manage products and order status

## Tech stack

- **Frontend:** React, Vite, React Router
- **Backend:** Node.js, Express
- **Database:** MongoDB with Mongoose
- **Security:** bcrypt, JWT, Helmet, CORS, login rate limiting

## Folders

```
client/   React app (pages, components, context, hooks, services)
server/   Express API (routes, controllers, models, middleware)
```

## Run locally

You need Node.js 22 or newer (latest LTS recommended) and a MongoDB database.

### 1. Backend

```bash
cd server
npm install
```

Create `server/.env`:

```
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=any_long_random_text
CLIENT_URL=http://localhost:5173
```

```bash
npm run dev
```

### 2. Frontend

In a second terminal:

```bash
cd client
npm install
```

Create `client/.env`:

```
VITE_API_URL=http://localhost:3000
```

```bash
npm run dev
```

Open http://localhost:5173

## Admin account

Register normally, then change that user's `role` from `user` to `admin` in MongoDB and log in again.

## API

| Route | Purpose |
|---|---|
| `/api/health` | Check that the server is running |
| `/api/auth` | Register, login, current user |
| `/api/products` | View products; add, edit, delete (admin) |
| `/api/orders` | Place, view, cancel; manage (admin) |
