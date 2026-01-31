# FsdFooder (In development)

This repository is a work-in-progress React + Vite project you're creating for a food/menu website. The app includes several page templates and a component-based layout built for rapid iteration from design mockups.

## Project Status
- In development: scaffolding and pages implemented under `src/pages/`.
- Design mockups included as references (see the attachments or add screenshots to `public/mockups/`).

## Pages / Routes
The project contains the following pages (see `src/pages`):
- `HomePage` — landing page with featured items
- `AboutPage` — about/mission content
- `Menu` — menu listing with categories
- `Book` — reservation form / map view
- `Blog` — blog/CMS listing
- `BlogDetails` — single article detail
- `Contact` — contact form (if present)

## Features
- Client-side routing with `react-router-dom`
- Reusable components: `Header`, `Navbar`, `Footer` in `src/components`
- Fast dev workflow with Vite

## Tech Stack
- React 19
- Vite
- react-router-dom
- Plain CSS (`src/index.css`, `src/App.css`)

## Getting Started

Prerequisites: Node.js (LTS) and npm.

Install dependencies:

```bash
npm install
```

Run development server:

```bash
npm run dev
```

Build for production:

```bash
npm run build
```

Preview production build locally:

```bash
npm run preview
```

## Scripts (from `package.json`)
- `dev`: starts Vite dev server (`npm run dev`)
- `build`: builds production assets (`npm run build`)
- `preview`: preview the production build (`npm run preview`)
- `lint`: run ESLint (`npm run lint`)

## Design Mockups
- You provided page mockups (Homepage, About, Menu, Book, Blog, Blog Details, Contact). To include them in the repo for visual reference, add exported images to `public/mockups/` and reference them here.

## Where to look next
- Routes and composition: `src/App.jsx`
- Page implementations: `src/pages/`
- Shared UI: `src/components/`
- Global styles: `src/index.css`; app styles: `src/App.css`

## Contributing
- You are the primary maintainer while this is your project—create branches for features, and open PRs against `main` for review.

## Notes / To do
- Add the design screenshots to `public/mockups/` and update this README with embedded images.
- Add a LICENSE file if you intend to publish this project.


