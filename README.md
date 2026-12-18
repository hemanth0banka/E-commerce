# E-commerce API Practice

A small Express 5 project for practising the structure of an online-shop API, with separate user, product, and cart route modules.

## Current application structure

- `app.js` — configures Express, JSON body parsing, the root response, and route mounting.
- `users.js` / `userControll.js` — user-related files in the repository root.
- `product.js` / `productcontrol.js` — product-related files in the repository root.
- `cart.js` / `cartcontrol.js` — cart-related files in the repository root.

The app is configured to listen on port `2004`.

## Stack

- Node.js
- Express 5
- Nodemon (development dependency)

## Run locally

```bash
npm install
npm start
```

Open `http://localhost:2004/` after the server starts.

## Routes configured by the app

| Method | Path | Purpose |
|---|---|---|
| GET | `/` | Returns a welcome message. |
| Any | `/users` | Delegates to the user router. |
| Any | `/products` | Delegates to the product router. |
| Any | `/cart` | Delegates to the cart router. |

## Important setup note

The current `app.js` imports `./routes/users.js`, `./routes/product.js`, and `./routes/cart.js`, but the tracked files shown in the repository tree are at the root. Align the imports or move the modules before running the app. This README reflects the committed structure and does not claim that the app has been runtime-tested.

## Scope

This repository is an API-structure practice project. The README does not claim database persistence, authentication, payments, or a production-ready checkout flow.
