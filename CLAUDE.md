# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Lifting Diary — a fitness/weightlifting tracking application built as a course project. Next.js 16 with React 19, TypeScript, and Tailwind CSS 4. Currently in early scaffolding phase.

## Commands

- `npm run dev` — Start dev server at http://localhost:3000
- `npm run build` — Production build
- `npm run start` — Run production server
- `npm run lint` — Run ESLint (flat config with core-web-vitals and TypeScript rules)

No test framework is configured yet.

## Architecture

- **Next.js App Router** using `src/app/` directory structure
- Server components by default (React 19)
- **Path alias**: `@/*` maps to `./src/*` (configured in tsconfig.json)
- **Styling**: Tailwind CSS 4 via PostCSS, with dark mode support via `prefers-color-scheme`
- **Fonts**: Geist and Geist Mono loaded via `next/font`
- **TypeScript**: Strict mode enabled, bundler module resolution
- **Auth**: Clerk (`@clerk/nextjs`) — middleware in `src/proxy.ts`, `<ClerkProvider>` wraps app in `layout.tsx`

## Database (Drizzle + Neon)

- **ORM**: Drizzle ORM with `drizzle-orm/neon-http` driver
- **Database**: Neon serverless Postgres via `@neondatabase/serverless`
- **Schema**: `src/db/schema.ts` — table definitions
- **DB connection**: `src/db/index.ts` — exports `db` instance
- **Drizzle config**: `drizzle.config.ts` — used by drizzle-kit for migrations
- **Migrations folder**: `drizzle/`
- **Environment variable**: `DATABASE_URL` in `.env.local`
- Push schema: `npx drizzle-kit push`
- Generate migrations: `npx drizzle-kit generate`
- Apply migrations: `npx drizzle-kit migrate`

## Clerk Auth

- Middleware: `src/proxy.ts` uses `clerkMiddleware()` from `@clerk/nextjs/server`
- Layout: `src/app/layout.tsx` wraps the app with `<ClerkProvider>` and renders `<SignInButton>`, `<SignUpButton>`, `<UserButton>` in the header
- Server-side auth: use `auth()` from `@clerk/nextjs/server` (async/await)
- Environment variables in `.env.local`: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`
