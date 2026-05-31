<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This repo runs **Next.js 16.2.6** with **React 19.2.4** and **Tailwind CSS v4**. APIs, conventions, and file structure may differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Stack at a glance

- **Framework**: Next.js 16 (App Router), React 19, TypeScript 5 (ES modules, `type: "module"`)
- **Styling**: Tailwind CSS v4 with PostCSS (`@tailwindcss/postcss`), `tw-animate-css`, CSS variables in `oklch()`
- **UI**: shadcn/ui (radix-nova style, RSC, icons via `lucide-react`), Radix UI primitives
- **Database**: PostgreSQL via Prisma 7.8 (`@prisma/adapter-pg`, `pg`), client generated to `./generated/prisma`
- **Node**: v24.16.0, npm 11.13.0

## Daily commands

| Task | Command |
|------|---------|
| Dev server | `npm run dev` |
| Production build | `npm run build` |
| Lint | `npm run lint` |

No test runner, typecheck, or formatter scripts are configured yet. `eslint` is the only verification step.

## Project structure

```
src/
  app/           # Next.js App Router (page.tsx, layout.tsx, globals.css)
  components/ui/ # shadcn/ui components (e.g. button.tsx)
  lib/utils.ts   # `cn()` helper: clsx + tailwind-merge
prisma/
  schema.prisma  # Prisma schema (output = "../generated/prisma")
  migrations/    # Migration history
```

- Path alias: `@/*` maps to `./src/*`
- No `tailwind.config.*` file — Tailwind v4 is config-less; theme tokens live in `src/app/globals.css` via `@theme inline`

## Prisma workflow

- Schema: `prisma/schema.prisma`
- Client output: `../generated/prisma` (relative to schema)
- Env: `DATABASE_URL` in `.env` points to local PostgreSQL
- Typical flow:
  1. Edit `schema.prisma`
  2. `npx prisma migrate dev --name <name>`
  3. `npx prisma generate` (or let migrate dev run it)
- Import Prisma client from the generated path, e.g. `import { PrismaClient } from "../generated/prisma"` (or alias if configured)

## shadcn/ui conventions

- Registry style: `radix-nova`
- Base color: `neutral`
- Aliases defined in `components.json`:
  - `@/components/ui` for UI components
  - `@/lib/utils` for utilities
  - `@/hooks` for custom hooks
- Add components with: `npx shadcn add <component>`

## Linting

- ESLint 9 with flat config (`eslint.config.mjs`)
- Extends `eslint-config-next/core-web-vitals` and `eslint-config-next/typescript`
- Explicitly ignores `.next/`, `out/`, `build/`, `next-env.d.ts`

## Gotchas

- **Tailwind v4**: No `tailwind.config.js`. Custom theme tokens are defined in `globals.css` with `@theme inline` and CSS variables. `@import "tailwindcss"` replaces the old directive.
- **Prisma client path**: The client is generated outside `node_modules` into `./generated/prisma`. Make sure imports point there after generation.
- **TypeScript `ignoreDeprecations`**: Set to `"6.0"` in `tsconfig.json` — do not remove unless upgrading TS config intentionally.
- **No CI workflows or pre-commit hooks** are present yet.
