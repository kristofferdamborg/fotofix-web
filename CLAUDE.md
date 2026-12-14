# Foto Fix web

Nuxt 4 / Vue 3 web client for Foto Fix, deployed as a Cloudflare Worker (`nitro.preset: cloudflare_module`, `wrangler.jsonc`). Backend: `foto-fix-backend` in `~/Development` (Hono Worker, `npm run dev` on http://localhost:8787). Mobile sibling: `foto-fix-app`.

## Commands

- `npm run dev`: `nuxt dev --dotenv .env.development` on http://localhost:3000 (the origin the backend's CORS allows).
- `npm run lint` / `npm run lint:fix`. There is no test suite or typecheck script.
- `npm run preview`: build and run in `wrangler dev`. `npm run deploy`: build and deploy.
- `npm run cf-typegen`: regenerate `worker-configuration.d.ts` after changing `wrangler.jsonc`.

## Wiring

- `NUXT_API_URL` (backend base URL) and `NUXT_APP_URL` come from `.env.development` / `.env` (gitignored) into `runtimeConfig.public.API_URL` / `APP_URL`.
- `app/clients/api.ts` is the `$fetch` client for backend calls (`credentials: "include"`, so cookies carry the session).
- `app/plugins/auth.ts` provides the Better Auth Vue client as `$auth`, pointed at the same backend (`/api/auth/*`). Pages: `login`, `signup`, `forgot-password`, `reset-password`.
