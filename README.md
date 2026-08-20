# Labesni — Second-hand marketplace

> C2C second-hand clothing marketplace for the Tunisian market.

![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white) ![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![Stripe](https://img.shields.io/badge/Stripe-635BFF?logo=stripe&logoColor=white)

## My role
Solo full-stack/mobile developer across the Next.js web experience, Capacitor Android wrapper, NestJS backend, real-time features, payments, and operations dashboard.

## Tech stack
Next.js 16 · React 19 · TypeScript · Tailwind · Redux Toolkit · Framer Motion · Capacitor · Socket.io · NestJS 11 · TypeORM · PostgreSQL · Redis · Bull · Stripe · Cloudinary · SendGrid · JWT

## Key features
- Email/social/OTP authentication, listings, search, filters, and reviews
- Real-time chat, offers, negotiation, wallet payments, and checkout
- Media delivery, notifications, admin controls, and Android packaging

## System architecture
```mermaid
flowchart LR
 W[Next.js web / Capacitor app] --> API[NestJS API]
 API --> DB[(PostgreSQL)]
 API --> R[(Redis + Bull)]
 API --> RT[Socket.io]
 API --> Pay[Stripe]
 API --> Media[Cloudinary]
```

> **Disclaimer:** Documentation-only showcase. The codebase is proprietary and client/employer-owned; no source code or runnable implementation is included.

[Profile](https://github.com/bahaayadi02) · [Portfolio](https://bahaayadi.netlify.app)
