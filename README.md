# SPINDLE — E-Commerce Website (React, HTML, CSS, JS)

A responsive e-commerce front end for a fictional independent vinyl record shop, built with **React** (via hooks), plain **CSS**, and **JavaScript** — all in a single `index.html` file, no build step required.

## How to run
Just open `index.html` in any modern browser (Chrome, Firefox, Edge). No install, no server needed — React is loaded from a CDN.

## Features
- **Product grid** of 12 records with genre, artist, catalog number, and price
- **Dynamic filtering** by genre (Jazz, Electronic, Hip-Hop, Rock, Soul)
- **Cart functionality**: add to cart, increase/decrease quantity, remove item, live subtotal
- **Slide-in cart drawer** with checkout flow (demo "order placed" confirmation)
- Fully **responsive**, mobile-first layout
- Custom **design identity**: dark charcoal palette with amber/teal accents, vinyl-groove hover animation on product art, spinning-disc logo — no template look

## Tech used
- React 18 (via CDN, no npm/build step)
- Babel standalone (in-browser JSX compilation — fine for a demo/portfolio piece; for production you'd precompile with a bundler like Vite)
- Vanilla CSS with CSS custom properties (no framework)

## Talking points for interviews
- State management done with `useState` + `useMemo` (cart as an id→quantity map, derived totals)
- Component composition: single-file `App` with clear render sections (header, hero, filters, grid, cart drawer)
- Accessible touches: `aria-label`s on icon buttons, focus-visible outlines, semantic button elements
- Possible next step: split into multiple components + move to a Vite/CRA build with a real backend cart API
