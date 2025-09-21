# Repository Guidelines

slidey delivers stunning Markdown slides with AI assistance using Astro + MDX, with data persisted via Drizzle ORM on Cloudflare D1. Keep diffs small, focused, and aligned with this structure.

## Project Structure & Modules

- `src/pages/` — Routes (landing at `index.astro`).
- `src/components/` — Reusable UI (`PascalCase.astro/tsx`).
- `slides/` — Markdown/MDX decks with frontmatter (`title`, `theme`, `tags`, `ai`).
- `public/` — Static assets and themes (`/themes/*.css`).
- `astro.config.mjs` — Astro config; MDX enabled.

## Dev, Build, Preview

- `pnpm dev` — Start dev server with HMR.
- `pnpm build` — Production build to `dist/`.
- `pnpm preview` — Serve the built site.
- Deploy target: Cloudflare Pages (Functions) with a D1 binding.

## Database: Drizzle + Cloudflare D1

- Use Drizzle ORM targeting SQLite with Cloudflare D1. No Convex is used in this repo.
- Packages to add:
  - Runtime: `drizzle-orm`, `@cloudflare/workers-types` (types), `wrangler` (CLI), `@astrojs/cloudflare` (adapter).
  - Migrations: `drizzle-kit`.

### Setup

1) Install and configure adapter: `pnpm add -D @astrojs/cloudflare wrangler drizzle-kit && pnpm add drizzle-orm`
2) Update `astro.config.mjs` to use the Cloudflare adapter.
3) Create a D1 DB and binding:
   - `wrangler d1 create slidey_db`
   - Add to `wrangler.toml`:
     `[vars]
     NODE_ENV = "production"
     [[d1_databases]]
     binding = "DB"
     database_name = "slidey_db"
     database_id = "<id from create>"`
4) Define schema `src/lib/schema.ts` and client `src/lib/db.ts`:

```ts
// src/lib/db.ts (Cloudflare Pages Functions / Workers)
import { drizzle } from 'drizzle-orm/d1';
export const getDb = (env: { DB: D1Database }) => drizzle(env.DB);
```

5) Migrations: add `drizzle.config.ts` with `out: 'drizzle'` and `schema: 'src/lib/schema.ts'`, then run:
   - `pnpm drizzle-kit generate`
   - `wrangler d1 migrations apply slidey_db --local` (dev) / without `--local` for prod.

### Using in Astro Routes

- For Cloudflare Pages Functions (`src/pages/api/*.ts`), export `onRequest` and access the binding via `context.env.DB`:

```ts
// src/pages/api/tasks.ts
import { getDb } from '../../lib/db';
export const onRequest: PagesFunction = async (ctx) => {
  const db = getDb(ctx.env as any);
  const rows = await db.select().from(/* table */);
  return new Response(JSON.stringify(rows), { headers: { 'content-type': 'application/json' } });
};
```

## Style & Conventions

- 2-space indent; ESM imports; pages kebab-case, components PascalCase; Prettier defaults.

## PRs & Commits

- Conventional Commits (`feat:`, `fix:`, `chore:`). PRs must include a description, screenshots for UI changes, and “How to test”.
