# Personal Developer Portfolio

Personal portfolio website built with **Next.js**, **TypeScript**, **Tailwind CSS**, **ShadCN UI**, **Framer Motion**, and **MongoDB / Mongoose**.

**Live Site:** [pranavportfolio-nine.vercel.app](https://pranavportfolio-nine.vercel.app)

---

## Overview

Showcases my featured projects, technical skills, and resume alongside a functional contact form persisted to MongoDB via a Next.js API route.

## Key Features

- **Project Showcase & Tabbed Views** — Interactive sections powered by Radix Tabs and Framer Motion animations
- **Contact Form with Persistence** — Submits messages through `app/api/contact` stored with Mongoose (`models/ContactForm.ts`)
- **Responsive Design** — Built with Tailwind CSS and ShadCN / Radix UI components
- **Type-Safe Codebase** — Written in TypeScript (`tsconfig.json`, `next.config.ts`)

## Tech Stack

- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS, ShadCN / Radix UI, Framer Motion, Lucide Icons
- **Backend & Database:** Next.js API Routes, MongoDB, Mongoose

## Getting Started

```bash
git clone https://github.com/PranavJAIN12/new_next_portfolio.git
cd new_next_portfolio
npm install
```

Create `.env.local`:

```env
MONGO_URI=
```

Run locally:

```bash
npm run dev
```

## Available Scripts

- `npm run dev` — Start development server (`next dev --turbopack`)
- `npm run build` — Build for production
- `npm run start` — Start production server
- `npm run lint` — Run ESLint
