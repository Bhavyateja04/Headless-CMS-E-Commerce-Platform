# 🛒 E-Commerce Platform

> A production-grade e-commerce platform built with **Next.js 14**, **PostgreSQL**, **Prisma**, **Stripe**, **Sanity CMS**, and **Docker**.

---

## 🚀 Features

* Product listing & detail pages
* Shopping cart powered by Zustand
* Secure Stripe Checkout integration
* Order management system
* Sanity CMS for content management
* NextAuth authentication
* SEO optimized
* Dockerized deployment
* ISR & On-Demand Revalidation

---

## 🏗️ Tech Stack

| Layer            | Technology                          |
| ---------------- | ----------------------------------- |
| Frontend         | Next.js 14 App Router               |
| Styling          | Tailwind CSS                        |
| Backend          | Next.js API Routes & Server Actions |
| Database         | PostgreSQL                          |
| ORM              | Prisma                              |
| Authentication   | NextAuth                            |
| CMS              | Sanity CMS                          |
| Payments         | Stripe                              |
| State Management | Zustand                             |
| Containerization | Docker & Docker Compose             |

---

## 📋 Table of Contents

* [Project Overview](#project-overview)
* [Architecture](#architecture)
* [Setup](#setup)
* [Docker Usage](#docker-usage)
* [CMS Integration](#cms-integration)
* [Stripe Integration](#stripe-integration)
* [ISR & Cache Tags](#isr--cache-tags)
* [Revalidation API](#revalidation-api)
* [Test Credentials](#test-credentials)
* [Environment Variables](#environment-variables)
* [Deployment](#deployment)
* [Security](#security)
* [Folder Structure](#folder-structure)
* [Troubleshooting](#troubleshooting)

---

# 📖 Project Overview

This project is a full-featured e-commerce platform designed for:

✅ High Performance
✅ SEO Optimization
✅ Scalability
✅ Secure Payments
✅ Modern Development Workflow

---

# 🏛️ Architecture

```text
Client
   │
   ▼
Next.js App Router
   │
   ├── Server Components
   ├── Client Components
   ├── API Routes
   └── Server Actions
   │
   ▼
Prisma ORM
   │
   ▼
PostgreSQL
   │
   ├── Stripe
   └── Sanity CMS
```

---

# ⚙️ Setup

## 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/ecommerce-platform.git
cd ecommerce-platform
```

## 2️⃣ Install pnpm

```bash
npm install -g pnpm
```

## 3️⃣ Install Dependencies

```bash
pnpm install
```

## 4️⃣ Configure Environment Variables

```bash
cp .env.example .env.local
```

## 5️⃣ Database Setup

```bash
npx prisma migrate deploy
npx prisma db seed
```

## 6️⃣ Run Development Server

```bash
pnpm run dev
```

Application:

```text
http://localhost:3000
```

---

# 🐳 Docker Usage

## Start Containers

```bash
docker compose up --build
```

## Stop Containers

```bash
docker compose down
```

---

# 🎨 CMS Integration

## Product Schema

```js
{
  name: string,
  description: text,
  price: number,
  stock: number,
  images: image[],
  variants: object[],
  slug: slug
}
```

---

# 💳 Stripe Integration

### Checkout Flow

```text
Cart
 ↓
Checkout API
 ↓
Stripe Checkout
 ↓
Payment Success
 ↓
Webhook
 ↓
Order Creation
 ↓
Stock Update
```

---

# ⚡ ISR & Cache Tags

| Feature        | Value      |
| -------------- | ---------- |
| ISR Revalidate | 60 seconds |
| Cache Tag      | products   |
| Revalidation   | On Demand  |

---

# 🔄 Revalidation API

### Endpoint

```http
POST /api/revalidate
```

### Request Body

```json
{
  "secret": "ecommerce-secret",
  "tag": "products"
}
```

---

# 🧪 Test Credentials

```text
Email:    test.user@example.com
Password: Password123!
```

---

# 🔐 Environment Variables

```env
DATABASE_URL=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
CMS_API_URL=
CMS_API_KEY=
CMS_WEBHOOK_SECRET=
NEXTAUTH_SECRET=
NEXTAUTH_URL=
```

---

# 🚀 Deployment

1. Configure PostgreSQL
2. Configure Sanity CMS
3. Configure Stripe
4. Set Environment Variables
5. Build Project

```bash
pnpm run build
```

6. Start Production

```bash
pnpm start
```

7. Configure Stripe & Sanity Webhooks

---

# 🛡️ Security

* Environment variable protection
* Password hashing using bcrypt
* Stripe webhook verification
* Revalidation secret validation
* Security headers enabled
* Input validation

---

# 📂 Folder Structure

```text
ecommerce-platform/
├── app/
├── components/
├── lib/
├── prisma/
├── services/
├── store/
├── public/
├── Dockerfile
├── docker-compose.yml
└── README.md
```

---

# 🔧 Troubleshooting

## Database Issues

* Verify PostgreSQL is running
* Check DATABASE_URL
* Ensure Docker containers are healthy

## Prisma Issues

```bash
npx prisma migrate dev --name migration-name
```

## Stripe Issues

* Verify webhook endpoint
* Check webhook secret
* Review Stripe dashboard logs

## Sanity Issues

* Verify CMS_API_URL
* Verify CMS_API_KEY
* Check schema deployment

## NextAuth Issues

* Verify NEXTAUTH_SECRET
* Verify seeded test user

---

## ⭐ Production Ready

Built with:

**Next.js 14 • Prisma • PostgreSQL • Stripe • Sanity CMS • Docker**
