# Marjhun Portfolio

A static portfolio website for Marjhun O. Baylon, a BSIS First Year student and junior web developer.

## Run & Operate

- **Start**: `npm start` (serves on port 5000 via `serve`)
- No environment variables required

## Stack

- **Frontend**: Static HTML5 + Bootstrap 5.3 (CDN)
- **CSS**: Custom stylesheet at `css/style.css`
- **Server**: `serve` (npm package) for local development
- **Node.js**: v20

## Where things live

- `index.html` — Home/landing page
- `css/style.css` — Custom styles (dark theme, parallax sections, navbar glass effect)
- `package.json` — npm config with `serve` dependency

## Architecture decisions

- Pure static site — no build step, no bundler
- Bootstrap loaded from CDN to keep the repo minimal
- `serve` package used as the dev server; deployment uses static target (no run command needed)

## Product

- Single-page portfolio landing with navbar, parallax hero section, and dark theme
- Navigation links to About, Gallery, Projects, and Contact pages (to be added)

## User preferences

_None recorded yet_

## Gotchas

- The `css/style.css` file is required — without it the page shows no styles
- Deployment target is `static` with `publicDir: "."` — all files in root are served

## Pointers

- Bootstrap 5.3 docs: https://getbootstrap.com/docs/5.3/
