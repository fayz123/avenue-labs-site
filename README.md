# avenue-labs-site

Marketing site for Avenue Labs, live at https://avenuelabs.ai.

React 19 + Vite 8 + React Router, Tailwind v4 (components use inline style objects; see `CLAUDE.md`). Two routes: `/` (`src/App.jsx`) and `/contact` (`src/Contact.jsx`, Web3Forms + reCAPTCHA v3).

## Run locally

```bash
npm install
cp .env.example .env   # then fill in the two keys
npm run dev            # http://localhost:5173
npm run build          # production build in dist/
npm run preview        # serve dist/ locally
```

## Environment variables

| Name | Used by | Notes |
|---|---|---|
| `VITE_WEB3FORMS_KEY` | contact form | Web3Forms access key |
| `VITE_RECAPTCHA_SITE_KEY` | contact form | reCAPTCHA v3 site key (public) |

Vite bakes `VITE_*` values into the bundle at build time, so they must also be set in the Cloudflare build settings.

## Deploy

See [`DEPLOY.md`](DEPLOY.md).
