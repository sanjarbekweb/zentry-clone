# Zentry-Inspired Landing Page

A frontend recreation of a gaming-themed landing page, built as a React animation and layout exercise. It uses GSAP/ScrollTrigger, Tailwind CSS, and Vite, with video transitions, animated headings, interactive cards, and optional background audio.

## Development

Use Node.js 22.12+:

```sh
npm install
npm run dev
```

Open Vite's printed URL.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` | Production bundle in `dist/` |
| `npm run preview` | Preview that bundle |
| `npm run lint` | ESLint checks |

## Structure

- `src/App.jsx` — page sections.
- `src/components/Hero.jsx` — hero video interactions.
- `src/components/AnimatedTitle.jsx` — reusable animated titles.
- `src/components/Features.jsx` and `Story.jsx` — feature cards and story section.
- `src/components/Navbar.jsx` — navigation and audio controls.
- `src/index.css` / `tailwind.config.js` — styles.
- `public/` — bundled images, fonts, videos, and audio.

## Customize and publish

Replace content and asset references in the section components, then publish `dist/` after building. Keep the public media paths intact. Browser autoplay rules can require interaction before audio plays.

This is an independent learning recreation, not an official Zentry product. There is no backend, user account, or game service. No automated test script is configured. See [LICENSE](LICENSE), and review third-party media rights before republishing assets.
