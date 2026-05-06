# Marjhun Portfolio

A static multi-page portfolio website for Marjhun O. Baylon, a BSIS First Year student and junior web developer.

## Run & Operate

- **Start**: `npm start` (serves on port 5000 via `serve`)
- No environment variables required

## Stack

- **Frontend**: Static HTML5 + Bootstrap 5.3 (CDN)
- **CSS**: Custom stylesheet at `css/style.css`
- **Server**: `serve` (npm package) for local development
- **Node.js**: v20

## Where things live

- `index.html` — Home/landing page with parallax hero
- `about.html` — About page with skills, education, bio
- `gallery.html` — Gallery page with project thumbnail cards
- `projects.html` — Projects page with status badges
- `contact.html` — Contact page with form and info
- `css/style.css` — All custom styles (dark theme, cards, forms, badges)
- `package.json` — npm config with `serve` dependency

## Architecture decisions

- Pure static site — no build step, no bundler
- Bootstrap loaded from CDN to keep the repo minimal
- `serve` package used as the dev server; deployment uses static target (no run command needed)
- Consistent dark theme across all pages via shared `css/style.css`

## Product

- Multi-page dark-themed portfolio
- Home: full-page parallax gradient hero
- About: bio, avatar, skills, education card
- Gallery: 6 card grid with emoji icons and descriptions
- Projects: 6 project cards with Completed / In Progress / Planned status badges
- Contact: info panel + functional message form with success feedback

## User preferences

_None recorded yet_

## Gotchas

- `css/style.css` must exist — all pages link to it
- Deployment target is `static` with `publicDir: "."` — all files in root are served
- Navbar is `fixed-top` on all pages; inner pages use `.page-hero` with `padding-top: 80px`

## Pointers

- Bootstrap 5.3 docs: https://getbootstrap.com/docs/5.3/
