# Ayoub El Bousairi — Portfolio

**Live site: [ael-bous.github.io](https://ael-bous.github.io/)** · [Version française](https://ael-bous.github.io/fr/)

Personal portfolio covering web, digital marketing and automation work, presented as eight case studies.

## Features

- Eight case studies, in English and French
- Light and dark themes
- Responsive layouts for desktop, tablet and mobile
- Scroll and type animations, with support for reduced motion
- Interactive lead-workflow demonstration running entirely in the browser with invented data
- Downloadable CV
- Sensitive details in screenshots are masked in the image files themselves

## Tech stack

- [Next.js](https://nextjs.org/) (static export), React and TypeScript
- [GSAP](https://gsap.com/) for animation and [Lenis](https://lenis.darkroom.engineering/) for smooth scrolling
- Hosted on GitHub Pages

## About this repository

This repository contains the **generated static site** that GitHub Pages serves from the `main` branch. The source project is kept separately.

## Development

In the source project (Node.js 20.9 or later):

```bash
npm install
npm run dev        # local development server
npm run typecheck  # TypeScript checks
npm run build      # static export to out/
npm run preview    # serve out/ locally
```

## Deployment

1. Run `npm run build` in the source project.
2. Replace the site files in this repository with the content of `out/`, keeping `README.md`, `RELEASE_NOTES.md`, `.gitignore` and `.nojekyll`.
3. Commit and push to `main`. GitHub Pages publishes automatically.

`.nojekyll` is required so that the `_next/` directory is served.

## Rollback

Revert the release commits on `main` and push. The previous site is preserved in the `portfolio-2025-final` tag and the `backup/pre-v1.0.0` branch.
