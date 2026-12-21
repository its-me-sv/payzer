# Payzer

**Send money across borders with just a phone number.** A cross-platform mobile payments app with wallets, cards and instant SMS receipts.

> **Status:** This is the original 2022 build: a React Native app on a Node.js and TypeScript backend. I'm rebuilding the backend for production in **[production-payments](https://github.com/its-me-sv/production-payments)** (in progress, deploying soon). This repo stays up as the first version of the idea.

📝 **Full write-up:** [Everything about Project Payzer](https://surajvijay.hashnode.dev/everything-about-project-payzer-1)

## What it does

- **Wallet:** top up from a bank account or a crypto wallet. Crypto is converted into your currency.
- **Cards:** up to three cards per account, so you can split money across them.
- **Transfers:** send money to anyone by phone number.
- **SMS receipts:** every transaction texts both the sender and the receiver.
- **OTP sign-in** over SMS, with one active device per account.

## How it's built

Payzer is three services:

| Repo | Role |
|---|---|
| **payzer** (this repo) | React Native app for Android and iOS |
| [payzer-v2-rest-api](https://github.com/its-me-sv/payzer-v2-rest-api) | REST API: auth, wallets, cards, transfers |
| [payzer-v2-server](https://github.com/its-me-sv/payzer-v2-server) | File and WebSocket server: profile uploads and SMS |

### Engineering highlights

- **Balances stay consistent in the database.** PostgreSQL triggers on nearly every table. Inserting a transaction updates the user and card balances in the same step. Common queries live in [PL/pgSQL functions](https://github.com/its-me-sv/payzer-v2-rest-api/blob/main/src/configs/psql.config.sql).
- **Event-driven SMS.** A new transaction fires Postgres `NOTIFY`. The REST API `LISTEN`s, forwards the event over a WebSocket, and the file server sends the SMS through Twilio.
- **Rate limiting per user, not per IP.** IP limits break behind shared (NAT) networks, so limits are keyed by user token in Redis, with a TTL as the window. It started as a Postgres table and moved to Redis for speed.
- **Security:** JWT auth, bcrypt hashing, Helmet headers, CORS locked to the app, request validation with Joi, and server-level plus token-level rate limits.

## Tech stack

**App:** React Native, TypeScript, Redux (thunk, persist), React Navigation, styled-components, encrypted storage
**Backend:** Node.js, Express, Socket.IO, Knex.js, Joi, Multer, JWT
**Data and services:** PostgreSQL (triggers, PL/pgSQL, LISTEN/NOTIFY), Redis, Twilio, Cloudinary

## Run it locally

You need the React Native toolchain ([setup guide](https://reactnative.dev/docs/set-up-your-environment)) and both backend services running.

```bash
git clone https://github.com/its-me-sv/payzer.git
cd payzer
npm install
```

Point the app at your backend in `src/context/api.context.tsx` (`REST_API` and `SERVER`), then:

```bash
npm run android   # or: npm run ios
```
