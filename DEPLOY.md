# Deploying avenuelabs.ai

The site is hosted on **Cloudflare Workers** (static assets), built by **Cloudflare Workers Builds** from this GitHub repository (`github.com/fayz123/avenue-labs-site`).

> Verified from the repo: Cloudflare's bot opened the branch `cloudflare/workers-autoconfig` on 31 Mar 2026 with a `wrangler.jsonc` (worker name `avenue-labs-site`, SPA not-found handling). That branch is **not merged** into `main`.
> Not verifiable from the repo: the exact build settings in the Cloudflare dashboard. Confirm them once (step 0) and correct this file if they differ.

## 0. One-time check in the Cloudflare dashboard

Workers & Pages → `avenue-labs-site` → Settings → Build:

- Git repository: `fayz123/avenue-labs-site`, production branch `main`
- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Variables (build): `VITE_WEB3FORMS_KEY`, `VITE_RECAPTCHA_SITE_KEY`
- Custom domain: `avenuelabs.ai` (Settings → Domains & Routes)

## 1. Normal deploy (push to main)

```bash
npm install
npm run lint
npm run build          # must pass; fix errors before pushing
npm run preview        # check http://localhost:4173 and /contact
git checkout -b site/<change>
git add -A && git commit -m "Site: <change>"
git push -u origin site/<change>
# open a PR, review the preview build Cloudflare posts on it, then merge to main
```

Merging to `main` triggers a production build and deploy. Watch it under Workers & Pages → `avenue-labs-site` → Deployments.

## 2. Check the live site

- https://avenuelabs.ai and https://avenuelabs.ai/contact load (a direct load of `/contact` must not 404)
- Send a test message through the contact form and confirm it arrives
- Paste the URL into a LinkedIn or Slack message: the preview should show the title and description

## 3. Roll back

Workers & Pages → `avenue-labs-site` → Deployments → pick the last good deployment → Rollback. Then revert the bad commit on `main` so the next build does not redeploy it.

## 4. Manual deploy (fallback, if the Git build is broken)

Needs `wrangler.jsonc` in the repo root. Take it from the bot's branch:

```bash
git checkout origin/cloudflare/workers-autoconfig -- wrangler.jsonc
npm run build
npx wrangler login
npx wrangler deploy
```

`wrangler.jsonc` sets `assets.not_found_handling` to `single-page-application`, which is what makes `/contact` work on a direct load.
