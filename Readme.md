<div align="center">

# E-Commerce REST API

**A Node.js and PostgreSQL backend for sign-up, cart, orders, checkout and sales reports.**

![Runtime](https://img.shields.io/badge/Runtime-Node.js-339933?logo=nodedotjs&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-Express-000000?logo=express&logoColor=white)
![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Auth](https://img.shields.io/badge/Auth-JWT-orange)

</div>

## About

This API covers the main steps of an online order:

**Sign up → Log in → Add to cart → Place order → Check out → View orders → Log out**

It uses plain SQL through the `pg` driver, with no ORM, and creates its database tables when the server starts.

## Features

- **User accounts:** sign up and log in, with passwords hashed using bcrypt
- **Protected routes:** JWT accepted from a cookie or a Bearer token
- **Cart and orders:** placing an order works out the total, saves each item and clears the cart
- **Checkout:** marks an order as completed, only for the user who placed it
- **Sales reports:** four SQL queries exposed as endpoints
- **Parameterised queries** for user input

## Tech stack

| Area | Used |
|---|---|
| Runtime | Node.js |
| Framework | Express 4 |
| Database | PostgreSQL with `pg` |
| Authentication | JSON Web Tokens, bcrypt, cookie-parser |
| Tools | nodemon, Prettier, dotenv |

## Getting started

**You need:** Node.js, npm and a running PostgreSQL server.

1. Clone the project and install its packages:

   ```bash
   git clone https://github.com/jaypadmani/E-COMMERCE-TASK.git
   cd E-COMMERCE-TASK
   npm install
   ```

2. Create an empty PostgreSQL database.
3. Copy `.env.sample` to `.env` and fill in your values:

   | Variable | Purpose |
   |---|---|
   | `PORT` | Server port, such as `8000` |
   | `DATABASE_URL` | PostgreSQL address without the database name, such as `postgresql://user:password@localhost:5432` |
   | `DB_NAME` | Name of the database you created |
   | `JWT_TOKEN_SECRET` | Secret used to sign tokens |
   | `JWT_TOKEN_EXPIRY` | Token lifetime, such as `1d` |
   | `CORS_ORIGIN` | Allowed front-end origin |

4. Start the server:

   ```bash
   npm run dev
   ```

## API reference

### Users, cart and orders

| Method | Endpoint | Login needed | Purpose |
|---|---|---|---|
| POST | `/api/user/signup` | No | Create an account |
| POST | `/api/user/login` | No | Log in and receive a token |
| POST | `/api/user/logout` | No | Clear the login cookie |
| POST | `/api/cart/add` | Yes | Add a product to the cart |
| POST | `/api/order/place` | Yes | Turn the cart into an order |
| GET | `/api/order/` | Yes | List your orders |
| POST | `/api/checkout/:orderId` | Yes | Complete an order |

### Reports

| Method | Endpoint | Returns |
|---|---|---|
| GET | `/api/order/second-highest-order` | The order with the second-highest total |
| GET | `/api/order/monthly-order-analysis` | Orders per month in 2024 |
| GET | `/api/order/user-wise-order-summary` | Order summary for each user |
| GET | `/api/order/product-sold-lessthan-3times` | Products in fewer than 3 order lines, March to May 2024 |

### Example requests

Sign up:

```json
{
  "username": "demo",
  "email": "demo@example.com",
  "password": "your-password"
}
```

Add to cart, with the header `Authorization: Bearer <token>`:

```json
{
  "product_id": 101,
  "quantity": 2,
  "price": 499.00
}
```

## Database

| Table | Stores |
|---|---|
| `users` | Accounts and hashed passwords |
| `cart` | Items waiting to be ordered |
| `orders` | Order total, status and date |
| `order_items` | Products in each order |

## Project structure

```text
src/
├── controllers/    Request handling
├── db/             PostgreSQL connection
├── middlewares/    JWT check
├── models/         SQL queries
├── routes/         API routes
├── table/          Table creation
├── utils/          Error, response and async helpers
├── app.js          Express setup
├── index.js        Entry point
└── setup.js        Creates tables at start-up
```

## Contributing

Ideas, bug reports and pull requests are welcome.

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
