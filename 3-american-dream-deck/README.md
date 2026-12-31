# Interactive Sales Deck

A browser-based sales deck for retail leasing, sponsorship and event booking. Visitors can jump to the part they care about instead of sitting through slides in order.

**[Live demo](https://american-dream-deck-gamma.vercel.app)**

![Retail slide with leasing options and a space finder](docs/screenshots/retail.jpg)

> **Concept project.** This is not an official American Dream product. Figures, testimonials and images are illustrative.

## Features

- Eight full-screen sections with arrow, keyboard and icon navigation
- Clickable floor plan that leads to an inquiry form
- Space finder that filters by budget, lease length and foot traffic
- Heatmap toggle that compares the floor plan with visitor flow
- Three-step guide for sponsors and partners

## Tech stack

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4 and Framer Motion. Deployed on Vercel.

## Run it locally

```bash
git clone https://github.com/OjhaArchana/american-dream-deck.git
cd american-dream-deck
npm install
npm run dev
```

Open http://localhost:3000.

## Project structure

```
app/                  Pages, layout and global styles
components/sections/  One component per deck section
components/ui/        Navigation, floor plan, heatmap and animated numbers
data/                 Section content
public/               Images and videos
```

## How AI was used

I used Claude for architecture, code and design review, and Meta AI and ChatGPT for images.

## Known limitations

- Event booking is a placeholder and does not save requests.
- Videos are large, so the first load can be slow.
