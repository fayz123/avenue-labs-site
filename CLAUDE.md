# CLAUDE.md — Avenue Labs site

Landing site for Avenue Labs, a boutique, model-agnostic AI engineering firm (agents, retrieval, evaluation, computer vision).

## Stack

React 19 + Vite 8 + Tailwind CSS v4 (`@tailwindcss/vite` plugin). The contact page uses reCAPTCHA v3 and Web3Forms.

## Styling: inline style objects, not Tailwind classes

Tailwind v4 custom theme tokens didn't resolve at component level, so components use **inline React style objects** with the colour constants defined at the top of `App.jsx`. Keep doing that when extending the site. To move to Tailwind classes, first fix the `@theme` block in `index.css`.

Design tokens:
- Primary navy `#1a365d`, dark navy `#0d1b2e`, cyan accent `#22D3EE` (hover/dark-on-light `#0891B2`), slate `#F1F5F9`, white `#FFFFFF` (constants at the top of `App.jsx`)
- Fonts: Inter (body) and JetBrains Mono (labels/code), via Google Fonts
- Logo: `/public/logo.png`, imported in JSX as `import logoUrl from '/logo.png'`

## Page structure (`App.jsx`)

1. `<Nav />`: sticky white nav with the logo and an "Inquire" button (→ `/contact`)
2. `<Hero />`: full-viewport navy section, the pitch and the CTA "Inquire for Implementation →"
3. `<Methodology />`: three columns (Architect / Implement / Modernize)
4. `<SelectedWork />`: three anonymised case studies (`caseStudies` array); no client names
5. `<Founder />`: founder bio and LinkedIn link
6. `<Horizon />`: dark R&D section (Robotics, Deep Research Agents, Policy-Aware Agent Governance)
7. `<Footer />`

`/contact` is `Contact.jsx` (Web3Forms + reCAPTCHA v3).

`index.html` carries the meta description, Open Graph tags and a plain-text summary inside `#root` for crawlers; keep them in step with the hero copy.

Positioning: model-agnostic. Don't tie the copy to one model vendor.

Deployment: see `DEPLOY.md`.
