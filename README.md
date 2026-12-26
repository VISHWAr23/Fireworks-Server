# Fireworks Storefront — Backend API

REST API powering the Selvaganapathy Traders storefront and admin catalog, built with **NestJS**, **TypeScript**, and **MongoDB**.

- **Live API:** https://fireworks-server-vert.vercel.app
- **Frontend Repository:** [`VISHWAr23/Fireworks`](https://github.com/VISHWAr23/Fireworks)

---

## Modules

- **`ProductsModule`:** Product catalog CRUD endpoints and filtering.
- **`CategoriesModule`:** Category management endpoints.
- **`MailModule`:** Order/inquiry email notifications via `nodemailer`.
- **`seed.ts`:** Database seeding script for initial catalog data.

---

## Tech Stack

- **Framework:** NestJS 11, TypeScript
- **Database:** MongoDB with Mongoose (`@nestjs/mongoose`)
- **Validation & Email:** `class-validator`, `class-transformer`, `nodemailer`
- **Deployment:** Vercel (`@vercel/node`)

---

## Local Development

Configure `MONGODB_URI` (and mail environment variables) in `.env` or `.env.local`, then run:

```bash
npm install
npm run start:dev
```

### Useful Scripts

- `npm run start:dev` — Run NestJS in watch mode
- `npm run build` — Compile the application
- `npm test` / `npm run test:e2e` — Run unit and end-to-end tests
