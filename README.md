# Cache Components YT

A [Next.js 16](https://nextjs.org) blog app with PostgreSQL (via Prisma) demonstrating caching and server components.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+)
- [pnpm](https://pnpm.io/)
- [PostgreSQL](https://www.postgresql.org/) running locally or remotely

## Getting Started

### 1. Install dependencies

```bash
pnpm install
```

### 2. Set up environment variables

Create a `.env` file in the project root:

```env
DATABASE_URL="postgresql://USERNAME:PASSWORD@localhost:5432/YOUR_DATABASE_NAME"
```

Replace `USERNAME`, `PASSWORD`, and `YOUR_DATABASE_NAME` with your PostgreSQL credentials and desired database name.

> **Note:** The database must already exist. Create it if needed:
>
> ```bash
> psql -U postgres -c "CREATE DATABASE YOUR_DATABASE_NAME;"
> ```

### 3. Run Prisma migrations

```bash
pnpm prisma migrate dev
```

### 4. Generate the Prisma client

```bash
pnpm prisma generate
```

### 5. Start the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Scripts

| Command      | Description             |
| ------------ | ----------------------- |
| `pnpm dev`   | Start dev server        |
| `pnpm build` | Build for production    |
| `pnpm start` | Start production server |
| `pnpm lint`  | Run ESLint              |

## Tech Stack

- **Next.js 16** — React framework with App Router & Server Actions
- **Prisma** — ORM for PostgreSQL
- **Tailwind CSS 4** — Utility-first CSS
- **React Hook Form + Zod** — Form handling & validation
- **Radix UI** — Accessible UI primitives
