# Ojas Sharma — Portfolio (`OJAS.exe`)

A dark editorial personal portfolio for **Ojas Sharma** — Computer Science & Engineering student at Chitkara University and full-stack developer. Built with plain HTML, CSS, and JavaScript (no framework and no build step), featuring a red-duotone portrait, an interactive **Swarm Rebuild** intro animation, an architectural flagship breakdown for **Splitr**, a live-linked **Project Matrix**, and an interactive particle contact section.

## Live Projects Featured

- **Flagship — Splitr:** AI-powered expense sharing & management platform (`React`, `Convex`, `Clerk`, `Inngest`, `Grok AI`) — [Live Demo](https://splitr-iota-one.vercel.app/)
- **Planova:** AI-powered task management & team collaboration SaaS with 3-service architecture (`React 19`, `Express 5`, `Socket.io`, `MongoDB`, `FastAPI`, `Groq AI`) — [Live Demo](https://planova-orpin.vercel.app/login) · [Source](https://github.com/Preadtor-OJAS/Planova)
- **Nexora:** Full-stack multi-vendor e-commerce platform with real-time sync, RBAC, and IDOR mitigation (`React`, `Convex`, `Clerk`) — [Live Demo](https://nexora-eight-theta.vercel.app/)
- **LifeOS:** AI-powered voice personal assistant built for a hackathon (`React`, `Node.js`, `Express.js`, `MongoDB`, `Gemini AI`) — [Live Demo](https://lifeos-nru2.onrender.com/)

## Features

- **Agent build intro.** Animated cursors with spring physics fly in, drag selection boxes over each block, and reveal its content (glitch title, text wipe, grayscale-to-red portrait).
- **Auto-scroll tour.** Pauses on the hero first, drifts down smoothly while cursors build each section entering view, and returns to the top when complete.
- **Status bar.** Shows agent count, layer counter (up to 252), and current mode, with **Skip** and **Replay** controls.
- **Outlined hero title.** The giant `PORTFOLIO` headline auto-scales to fit the column width regardless of font load state.
- **Interactive flagship showcase.** Tabbed architectural layers (`L1`–`L5`) detailing Splitr's frontend, serverless backend, AI automation, authentication, and background jobs.
- **Data-driven project matrix.** Symmetrical 3×2 grid with **Live Demo →** buttons generated from a single `CONFIG` object.
- **Particle contact section.** Canvas 2D particles react dynamically to pointer movement, paired with one-click email copy.
- **Smooth wheel scrolling** with [Lenis](https://github.com/darkroomengineering/lenis).
- **Responsive & accessible.** Adapts cleanly across desktop, tablet, and mobile, and respects `prefers-reduced-motion`.

## Tech Stack

| Area | Tools |
| --- | --- |
| Markup & Styles | HTML5, CSS3 (custom properties, CSS Grid, Flexbox) |
| Logic | Vanilla JavaScript (ES2020) |
| Smooth Scrolling | Lenis 1.1.20 (via jsDelivr) |
| Fonts | Anton, Manrope, JetBrains Mono, Caveat (Google Fonts) |
| Visual Effects | Canvas 2D particles, `requestAnimationFrame` spring physics |

## Project Structure

```text
.
├── index.html               # HTML5 markup, sections, and live demo links
├── assets/
│   ├── css/
│   │   └── style.css        # Noir theme styles, layout, cards & animations
│   ├── js/
│   │   └── index.js         # CONFIG, Swarm Rebuild tour, particles & Lenis
│   └── img/
│       └── profile.jpg      # Portrait photo (red duotone blend)
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/Preadtor-OJAS/OJAS.exe.git
   cd OJAS.exe
   ```

2. Open `index.html` directly in a browser, or serve the directory locally:

   ```bash
   # Python
   python -m http.server 8000

   # Node.js
   npx serve .
   ```

   Then visit `http://localhost:8000`.

3. Keep Lenis loaded **before** `assets/js/index.js`:

   ```html
   <script src="https://cdn.jsdelivr.net/npm/lenis@1.1.20/dist/lenis.min.js"></script>
   <script src="assets/js/index.js?version=1.4"></script>
   ```

4. Keep `html { scroll-behavior: auto; }` in CSS so Lenis and the auto-scroll tour control scrolling cleanly.

## Customization

Dynamic content lives in the `CONFIG` object at the top of `assets/js/index.js`:

| Key | What it controls |
| --- | --- |
| `name`, `brand`, `initials` | Hero name block, navbar logo text, and initials badge |
| `role`, `tag` | Role pill and photo availability tag |
| `email` | Contact email address (also used by the copy button) |
| `photo` | Portrait path (`assets/img/profile.jpg`); leave empty for an SVG silhouette |
| `stats` | Three highlight stats under the hero bio |
| `focus` | Three focus cards beside the portrait |
| `kpis` | Three key metrics inside the Splitr flagship showcase |
| `layers` | Interactive `L1`–`L5` system layer tabs and descriptions |
| `projects` | Matrix cards with optional live demo URL and button label |

### Animation Settings

Defined directly below `CONFIG` in `assets/js/index.js`:

| Constant | Default | Effect |
| --- | --- | --- |
| `STAGGER` | `50` | Delay in ms between cursors starting in the same batch |
| `HOLD` | `120` | How long each selection box stays visible |
| `HERO_PAUSE` | `3000` | Time in ms to pause on the hero before auto-scrolling |
| `SCROLL_SPEED` | `260` | Auto-scroll speed in px/second |
| `RESPECT_REDUCED_MOTION` | `true` | Skip the intro tour when reduced motion is enabled |

## Browser Support

Current versions of Chrome, Edge, Firefox, and Safari on desktop and mobile.

## Credits

- [Lenis](https://github.com/darkroomengineering/lenis) by Darkroom Engineering (MIT)
- Fonts from [Google Fonts](https://fonts.google.com)

## Contact

- **Ojas Sharma** — B.E. CSE Student, Chitkara University | Full-Stack Developer
- **Email:** [ojaskhnr@gmail.com](mailto:ojaskhnr@gmail.com)
- **Phone:** [+91-7888764093](tel:+917888764093)
- **GitHub:** [github.com/Preadtor-OJAS](https://github.com/Preadtor-OJAS)
- **LinkedIn:** [linkedin.com/in/ojas-sharma-7548a3278](https://www.linkedin.com/in/ojas-sharma-7548a3278)
