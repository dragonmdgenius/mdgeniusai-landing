# MDGenius AI — Landing Page

Premium, conversion-focused landing page for MDGenius AI.

## Quick Start

Open `index.html` directly in your browser, or use any static file server:

```bash
# Python
python3 -m http.server 3000

# Node.js (npx, no install)
npx serve .
```

Then visit [http://localhost:3000](http://localhost:3000).

## Project Structure

```
index.html   — Page markup (all sections)
styles.css   — Styles, layout, responsive breakpoints
script.js    — Navbar, FAQ accordion, scroll reveal, metric counters
README.md    — This file
```

## Deploy to Vercel

### Option A — Git (recommended)

1. Push this repo to GitHub/GitLab/Bitbucket.
2. Import the repository at [vercel.com/new](https://vercel.com/new).
3. Vercel auto-detects the static site — no build settings needed.
4. Click **Deploy**.

### Option B — Vercel CLI

```bash
npm i -g vercel
vercel
```

Follow the prompts. The project deploys as a static site with zero configuration.

## Tech Stack

- HTML, CSS, JavaScript — no frameworks, no external dependencies
- System font stack (no web font requests)
- Responsive down to 320 px
- Accessible: semantic HTML, ARIA labels, keyboard-navigable FAQ
