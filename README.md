# SpeakUp Interview Academy (v2)

English learning and formal mock-interview practice platform designed for **Cloudflare Pages + Pages Functions + D1 (SQLite)**.

## Cloudflare Deployment Guide

### 1. Create the D1 database
```bash
npx wrangler d1 create speakup-db
```
Copy the printed `database_id` into `wrangler.toml` (`REPLACE_WITH_YOUR_D1_DATABASE_ID`).

### 2. Apply `schema.sql`
```bash
npx wrangler d1 execute speakup-db --remote --file=./schema.sql
```

### 3. Build & deploy to Cloudflare Pages
```bash
npm install
npm run build
npx wrangler pages deploy dist --project-name=speakup-interview-academy
```

### 4. Set encrypted secrets (never commit keys)
```bash
npx wrangler pages secret put GEMINI_API_KEY --project-name=speakup-interview-academy
npx wrangler pages secret put AUTH_SECRET --project-name=speakup-interview-academy
npx wrangler pages secret put ADMIN_PASSCODE --project-name=speakup-interview-academy
```
Generate a strong `AUTH_SECRET` with:
```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### 5. Bind D1 in Pages Dashboard
In **Cloudflare Dashboard → Pages → speakup-interview-academy → Settings → Functions → D1 database bindings**, confirm binding name **`DB`** points to **`speakup-db`**, then trigger a redeploy.

Camera and microphone work seamlessly on your HTTPS `*.pages.dev` URL thanks to `public/_headers` (`Permissions-Policy: camera=(self), microphone=(self)`).

## Automated Persistence Test (Local Preview)
While the app is running on `http://localhost:3000`:
```bash
node tests/test-persistence.mjs
```
