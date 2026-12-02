# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager is npm (`package-lock.json`).

- `npm run dev` — Next.js dev server (Turbopack) at http://localhost:3000
- `npm run build` — production build
- `npm run start` — serve the production build (run `build` first)
- `npm run lint` — ESLint flat config (`eslint.config.mjs`, Next core-web-vitals + TypeScript rules)
- `npx tsc --noEmit` — type-check (no script defined; `strict` is on in `tsconfig.json`)

There is no test runner configured, so there is no way to run a single test yet. If you add one, document its command here.

## Architecture

- Next.js 16 with the App Router (`app/`). There are no `pages/` routes, no API routes, and no data layer yet. The app is still the `create-next-app` scaffold: `app/page.tsx` is the boilerplate home page and `app/layout.tsx` sets Geist fonts and placeholder metadata.
- Styling is Tailwind CSS v4. `app/globals.css` imports `tailwindcss` and maps CSS variables to theme colors via `@theme inline`. Dark mode follows `prefers-color-scheme`. Tailwind is wired through `@tailwindcss/turbopack` in `next.config.ts`, not PostCSS.
- `next.config.ts` enables several experimental or non-default flags: `experimental.agentFeedback`, `cacheComponents`, and `partialPrefetching`. Account for them when changing data fetching or caching.
- Path alias `@/*` maps to the repository root (`tsconfig.json`).

## Project intent

The README (in Spanish) describes Arcade Vault as a platform for playing online and competing for the highest number of points. The gameplay and points features do not exist yet.

The README says the project uses spec-driven design based on `/spec` and `/spec-impl`. Neither directory exists yet. Check for them before assuming they hold specs. The README also points to the `Klerith/fernando-skills` skill set.

## Working in this repo

- `AGENTS.md` says this Next.js version has breaking changes from training data. Before writing app code, read the relevant guide in `node_modules/next/dist/docs/` and heed deprecation notices.
- `AGENTS.md` is managed by `next dev`. Leave its auto-generated block as it is and do not strip it from diffs.
