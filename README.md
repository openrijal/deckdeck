# deckdeck

Landing page and reusable layout scaffolding for AI-assisted Markdown slide decks built with Astro.

## Prerequisites

- Node.js >= 18.20.8 (recommended 20.18.0)
- pnpm (via Corepack or standalone install)

> The project ships with `.node-version` to help tools like `nodenv` and `asdf` pick the compatible runtime.

## Commands

All commands run from the project root:

| Command | Action |
| :-- | :-- |
| `pnpm install` | Install dependencies |
| `pnpm dev` | Start the dev server at `http://localhost:4321` |
| `pnpm build` | Build the production site to `dist/` |
| `pnpm preview` | Preview the production build locally |

## Structure

```
/
├── public/           # Static assets
├── src/
│   ├── components/   # Navbar, footer, and shared UI
│   ├── layouts/      # Site-wide layout with theme
│   ├── pages/        # Route files (landing page)
│   └── styles/       # Global CSS tokens
└── slides/           # Markdown decks (future)
```

## Development

1. Make sure you're using Node 18.20.8+ (`nvm use` or `nodenv install` respects `.node-version`).
2. Install dependencies with `pnpm install`.
3. Start iterating with `pnpm dev`.

## Deploy

Run `pnpm build` and deploy the `dist/` output to your target (Cloudflare Pages recommended).
