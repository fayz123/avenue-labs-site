# CLAUDE.md — Avenue Labs site

Landing site for Avenue Labs, a boutique AI consultancy specialising in Claude-native enterprise architecture.

## Stack

React 19 + Vite 8 + Tailwind CSS v4 (`@tailwindcss/vite` plugin). The contact page uses reCAPTCHA v3 and Web3Forms.

## Styling: inline style objects, not Tailwind classes

Tailwind v4 custom theme tokens didn't resolve at component level, so components use **inline React style objects** with the colour constants defined at the top of `App.jsx`. Keep doing that when extending the site. To move to Tailwind classes, first fix the `@theme` block in `index.css`.

Design tokens:
- Primary navy `#1a365d`, dark navy `#0f1f38`, gold accent (CTAs, labels) `#D4AF37`, white `#FFFFFF`
- Fonts: Inter (body) and JetBrains Mono (labels/code), via Google Fonts
- Logo: `/public/logo.png`, imported in JSX as `import logoUrl from '/logo.png'`

## Page structure (`App.jsx`)

1. `<Nav />`: sticky navy nav with the logo and an "Inquire" ghost button
2. `<Hero />`: full-viewport navy section with a grid overlay, the pitch and the gold CTA "Inquire for Implementation →"
3. `<Methodology />`: three columns (Architect / Implement / Modernize)
4. `<TrustBar />`: dark band with 4 stat pills
5. `<Horizon />`: dark R&D section (Robotics, Deep Research Agents, Constitutional Architecture)
6. `<Footer />`
