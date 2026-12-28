# Zener ID web

Landing page and auth pages for Zener ID. Next.js (App Router) and Tailwind CSS v4.

```bash
npm install
npm run dev
npm run build
```

## Structure

- `src/app/page.tsx`: landing page (hero with the verification reel, benefits, checks, how it works, platform, industries, security, FAQ, closing call to action)
- `src/components/header.tsx`: full-width header with dropdown menus
- `src/components/footer.tsx`: closing call to action and the full footer
- `src/components/verification-reel/`: the hero animation. Faces and countries are in `people.ts` (Unsplash photos, made-up names).
- `src/lib/site.ts`: product name, URLs, contact email
- `src/lib/session.ts`, `src/lib/auth-form.ts`: session cookie and backend calls

Brand tokens are in `src/app/globals.css`. Headings use Manrope, body text uses Inter.

## Connecting the backend

Set these in `.env.local`:

- `NEXT_PUBLIC_DASHBOARD_URL`: where people log in and sign up (default `https://dashboard.zenerid.com`)

## Deploy

`npm run build` leaves plain files in `out/`. Cloudflare publishes them on every merge to `main`
with `npx wrangler deploy` (settings in `wrangler.jsonc`).
