# Clothing E-Commerce Platform

A full-stack clothing store with a customer shopping experience and a separate admin dashboard. I built it to practise the systems behind an online store, from authentication and product data to orders and management tools.

## Features
- Browse products by categories and collections
- Customer accounts and shopping/order flows
- Admin pages for products, categories, collections, departments, orders, returns, users, and settings
- Product image handling with Cloudinary
- Dashboard analytics and visualisations
- Validation and server-side business logic

## Tech stack
Next.js, React, TypeScript, Tailwind CSS, Prisma, PostgreSQL, Better Auth and authentication-related integrations, Cloudinary, Framer Motion, and Recharts.

## Run locally
```bash
git clone https://github.com/emmanuelpam03/clothes_store_E-Commerce.git
cd clothes_store_E-Commerce
pnpm install
```
Configure your own PostgreSQL, authentication, Cloudinary, and relevant email credentials locally. Never commit secrets.

```bash
pnpm exec prisma generate
pnpm exec prisma migrate deploy
pnpm dev
```
Open **http://localhost:3000**. Full functionality requires correctly configured integrations.

## Checks
```bash
pnpm lint
pnpm test
pnpm build
```

## What I learned
The admin dashboard helped me understand how the customer-facing experience connects to product management, orders, access control, and other operations.

[Source code](https://github.com/emmanuelpam03/clothes_store_E-Commerce) · [Portfolio](https://emmanuelpam.work)
