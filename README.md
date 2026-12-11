# Jayaram Vadigineni — Portfolio

A personal portfolio in warm ivory, forest green, and terracotta. Features a real portrait, editorial typography, custom project artwork, subtle reveals, project category filters, accessible project-detail dialogs, and a persistent reduced-motion toggle.

**Live:** https://jayaram-portfolio-beta.vercel.app/

## Featured work
- LeftOver AI / KitchenMind AI
- Smart Home Automation / NexusHome
- AI Anti-Cheating System / ExamGuard
- Credit Card Risk Prediction

Includes Cinemates club leadership, AWS Solutions Architect certification, LinkedIn, and GitHub links. Certification level and dates are intentionally unspecified.

## Run locally
No installation or build is required. Serve the `dist` directory:

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000.

## Deploy
Use Vercel with framework preset **Other**, no build command, and output directory `dist`.

## Files
- `dist/index.html`: page content and semantic structure
- `dist/style.css`: responsive layout, artwork and CSS animations
- `dist/app.js`: project filters, details dialogs, scroll progress and motion controls

Project visuals are custom illustrative compositions, not screenshots. Fonts load from Google Fonts with system fallbacks. No analytics, tracking, API keys, or backend services are required.

## Validation
JavaScript syntax checks, local asset checks, anchor target checks and project-card checks passed. Vercel reported the production deployment READY. Interactive browser and mobile visual QA were unavailable in the creation environment.
