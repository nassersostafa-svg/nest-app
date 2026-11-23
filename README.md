# E-Commerce API (NestJS)

A REST API for an e-commerce platform built with NestJS and MongoDB, covering the full store flow: authentication, product catalog, cart, coupons, orders and online payment.

## Features

- **Authentication & authorization**: JWT access + refresh tokens, email signup with verification, Google OAuth login, role-based access control (custom guards and decorators)
- **Catalog**: categories, brands and products with image uploads (AWS S3) and slug generation
- **Cart & orders**: cart management, coupons/discounts, checkout, Stripe payments with webhook handling (raw-body endpoint), order status flow
- **Users**: profile management and image uploads
- **Real-time**: WebSocket gateway (Socket.IO)
- **Performance & reliability**: Redis caching (cache-manager), request logging interceptor, validation with class-validator and zod
- **Testing**: unit tests (Jest) and e2e tests (Supertest)

## Tech stack

NestJS 11 · TypeScript · MongoDB (Mongoose) · JWT + Passport (Google OAuth 2.0) · Stripe · Redis · AWS S3 · Socket.IO · Jest · Docker-free local setup

## Project structure

```
src/
  common/       # guards, decorators, interceptors, middleware, utils
  modules/
    auth/       # signup, login, Google OAuth, tokens
    user/
    category/
    brand/
    product/
    cart/
    coupon/
    order/      # checkout, Stripe, webhook
    gateway/    # WebSockets
```

## Getting started

```bash
npm install
npm run start:dev
```

Create a `.env` file in the project root:

```env
PORT=5000
MONGO_URI=<your MongoDB connection string>
JWT_SECRET=...
JWT_REFRESH_SECRET=...
JWT_EXPIRES_IN=3600
JWT_REFRESH_EXPIRES_IN=604800
BCRYPT_SALT_ROUNDS=10
EMAIL=<gmail address>
EMAIL_PASSWORD=<gmail app password>
WEB_CLIENT_IDS=<Google OAuth client id>
AWS_REGION=...
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_BUCKET_NAME=...
STRIPE_SECRET=...
STRIPE_WEBHOOK_SECRET=...
SUCCESS_URL=...
CANCEL_URL=...
```

## Tests

```bash
npm run test        # unit tests
npm run test:e2e    # end-to-end tests
```
