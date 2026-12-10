# HexTech — Mobile & Laptop Repair Website

**Live:** [hextech-fawn.vercel.app](https://hextech-fawn.vercel.app)

**A responsive single-page website for HexTech, a mobile and laptop repair service, with animated sections and an EmailJS contact form.**

Built with React 18, Vite and Tailwind CSS. The page introduces the business (mission, vision and values), lists its repair services and lets visitors send an enquiry by email without a back end.

---

## Features

- **Sticky navigation** with in-page links to Home, Services, About Us and Contact.
- **Hero header** with brand banner and call to action.
- **About** — mission, vision and values cards driven by data in `src/constants`.
- **Services** — screen replacement, Windows upgrade, water damage repair, laptop sales and service, and general repairs.
- **Contact form** — name, email and message sent from the browser through EmailJS, with success and failure feedback.
- **Animations** — Framer-based section reveals through a reusable `SectionWrapper` HOC, shared motion variants in `src/utils/motion.js`, and an animated button component.
- **Custom typography** with the Young Serif font (OFL licence in `public/Young_Serif/`).

## Tech stack

| Layer | Technology |
|---|---|
| Framework | React 18, Vite 5 |
| Styling | Tailwind CSS, PostCSS, Autoprefixer |
| Animation | Framer |
| Routing | React Router v6 (navigation links) |
| Email | EmailJS (`emailjs-com`) |
| Tooling | ESLint 8 |

## Project structure

```
src/
  App.jsx               Page composition: Navbar, Header, About, Services, Contact, Footer
  components/           Navbar, Header, About, Services, Contact, Footer, AnimationButton
  hoc/SectionWrapper.jsx  Animated section wrapper
  utils/motion.js       Reusable animation variants
  constants/index.js    Navigation links and about-section content
  styles.js             Shared Tailwind class groups
  assets/               Logo, hero and product images
public/                 Fonts
```

## Getting started

### Prerequisites

- Node.js 18+ and npm
- An EmailJS account for the contact form

### Install and run

```bash
git clone https://github.com/sulthanularief148/hextech.git
cd hextech
npm install
npm start
```

### Configuration

The EmailJS service ID, template ID and public key are set in `src/components/Contact.jsx`. Replace them with your own values, or move them into `VITE_`-prefixed environment variables read with `import.meta.env`.

## Available scripts

| Script | What it does |
|---|---|
| `npm start` | Start the Vite dev server |
| `npm run build` | Production build into `dist/` |
| `npm run preview` | Serve the production build locally |
| `npm run lint` | ESLint with zero warnings allowed |

## Deployment

`npm run build` outputs a static site in `dist/` that can be hosted on any static host.

---

Built by Sulthanul Arief — WebFarm Technovate (https://webfarmtech.com) · https://arief.pro
