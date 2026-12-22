# BistroBuddies Promo Website

A one-page site that introduces the BistroBuddies coffee ordering app and offers the Android download.

**Live:** https://bistrobuddies-promo.vercel.app

## What is on the page

Hero with a phone mockup, how it works, features, origin story, film and download sections, with keyboard skip link and reduced-motion defaults.

## Tech stack

React, Vite, TypeScript, CSS Modules, GSAP, self-hosted Fraunces and Manrope fonts. No backend, forms, analytics or external font requests.

## Run locally

```bash
npm ci
npm run dev
```

## Checks and production build

```bash
npm run typecheck
npm run lint
npm run test:assets
npm run build     # includes the public asset safety check
npm run preview
```

On Windows, if the build reports `robots.txt: approved SHA-256 mismatch`, Git converted the line endings. Clone with `git clone -c core.autocrlf=false`.

## Public asset policy

Everything in `public/` is published, so `scripts/public-assets.json` records an approved SHA-256 digest for each file. The build fails on an unreviewed, altered, missing or restricted file. Review a new asset by eye before adding its digest.

## My role

Lead Full-Stack Developer.
