# Business Platform

One program (`index.ts`, a Supabase Edge Function) that serves many businesses.

## Layout
- `index.ts` – the Edge Function (server).
- `sql/platform_setup.sql` – run once on a NEW Supabase project.
- `web_hotel/` – web app for the Hotel project (its own `config.js`).
- `web_pharmacy_studio/` – web app for the Pharmacy + Photography project (its own `config.js`).

## Two projects
| Project | Hosts | Secret `ALLOWED_TYPES` |
|---|---|---|
| Hotel | hotel (and shop, rental) | leave unset, or `hotel,shop,rental` |
| Pharmacy + Photography | pharmacy, studio | `pharmacy,studio` |

Each web folder is deployed by its own Vercel project (Settings, General, Root Directory).

## Secrets (Supabase, Edge Functions, Secrets) – never put in Git
`OWNER_KEY`, `ALLOWED_TYPES`, `HOTEL_TZ`, mail secrets. Never commit or share the `service_role` key.
