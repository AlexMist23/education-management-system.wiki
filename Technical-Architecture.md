# Technical Architecture

## Tech Stack

### Frontend
- Core Technologies
  - TypeScript
  - Next.js
  - Node.js
- State Management & Data Fetching
  - Zustand
  - TanStack Query (React Query)
  - TanStack Table
- UI Framework
  - Tailwind CSS
  - Shadcn/UI components

### Backend
- Framework
  - Next.js API routes
  - TypeScript
- Authentication
  - Auth.js (NextAuth.js)
- API Development
  - RESTful API architecture
  - API route handlers in Next.js

### Database
- Primary Database
  - PostgreSQL on Vercel Postgres (Neon)
- ORM
  - Prisma ORM

### Infrastructure
- Hosting
  - Primary: Vercel (Production)
  - Alternative: Local deployment with Cloudflare tunneling
- Database Hosting
  - Vercel Postgres