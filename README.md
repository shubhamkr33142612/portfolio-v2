# Shubham Yadav — Portfolio v2 (Single Page)

An editorial, single-page developer portfolio for **Shubham Yadav** — WordPress & WooCommerce plugin developer working with PHP, MySQL, REST APIs and JavaScript.

**Live preview:** https://shubhamkr33142612.github.io/portfolio-v2/

![Desktop full-page preview](assets/preview-desktop.png)

## What this is

A ground-up redesign built after researching current developer-portfolio work on Dribbble and live 2026 portfolio benchmarks. Instead of the dark navy/teal look of the v1 site, v2 goes for a warm paper editorial art direction: oversized display typography, an ink + lime accent system, bento tiles, a marquee ticker and numbered list-style sections — packaged as **one self-contained `index.html`** with no build step, no dependencies and no trackers.

## Page sections

| # | Section | Contents |
| --- | --- | --- |
| — | Hero | Oversized **SHUBHAM / YADAV** masthead, rotating SVG badge, profile card, typed role switcher, stat counters and marquee ticker |
| 01 | About | Word-by-word statement reveal + bento tiles (story, current role, previous role, education, location/time, core stack) |
| 02 | Skills | Editorial index rows: WordPress plugins, PHP & MySQL, REST APIs, JavaScript/jQuery, automation & MCP |
| 03 | Selected work | 6 products: Learnomy (LMS), MediaVerse (community media), WooCommerce Dynamic Pricing & Discounts with AI, Return, Refund & Replace (RMA), WhatsApp order notifications, PDF File Name add-on for Contact Form 7 |
| 04 | Experience | Wbcom Designs (Nov 2025 – Present), RTW Technologies (Jun 2023 – Nov 2025), BTech CSE (2017–2021) |
| 05 | Services | Expandable accordion: WordPress plugins, WooCommerce extensions, REST APIs, LMS & community, automation & MCP |
| — | Contact | Dark CTA panel with circular LinkedIn button + live IST clock |

## Interactions & scroll motion

- Preloader with animated percentage counter (skipped for reduced-motion users)
- Top scroll-progress bar and scroll-spy navigation with active states
- Letter-by-letter hero title reveal and rotating SVG text ring
- Typing/deleting role switcher and live local time (Asia/Kolkata)
- CSS marquee ticker across the hero
- `IntersectionObserver` scroll reveals (fade/slide, staggered delays)
- Word-by-word About statement reveal on scroll
- Animated stat counters
- Custom cursor + magnetic buttons on fine-pointer devices
- Hover-morphing accordion rows and work visuals
- Accessible fallbacks: honours `prefers-reduced-motion`, and `<noscript>` styles keep all content visible when JavaScript is off

## Tech

- **One file:** `index.html` holds the markup, inline CSS and vanilla JS (~46 KB)
- **Fonts:** Anton, Instrument Serif, Space Grotesk, Space Mono via Google Fonts, with system fallbacks
- **Graphics:** pure CSS gradients, inline SVG (badge + inline favicon) and emoji — no image requests from the page
- **Hosting-agnostic:** any static host works; this repo deploys with GitHub Pages (`main` → `/` root, `.nojekyll` present)

## Run locally

```bash
# simply open the file
start index.html

# or serve it
python -m http.server 8080
# → http://localhost:8080/
```

## Repo layout

```
portfolio-v2/
├── index.html                  ← the entire portfolio (HTML + CSS + JS)
├── assets/
│   ├── preview-desktop.png     ← full-page preview, 1273×8641
│   └── preview-mobile.png      ← full-page mobile preview, 373×10955
├── .nojekyll
└── README.md
```

## Content & accuracy

Roles, dates, education, location, products and stats come from Shubham's LinkedIn profile and verified product details. No phone number, no résumé download, and no unverifiable metrics are published here.

## Related

- **v1 portfolio site:** [shubhamkr33142612/portfolio](https://github.com/shubhamkr33142612/portfolio) · live at https://shubhamkr33142612.github.io/portfolio/
- **GitHub profile README:** [shubhamkr33142612/shubhamkr33142612](https://github.com/shubhamkr33142612/shubhamkr33142612)
- **LinkedIn:** [shubham-yadav-766628177](https://www.linkedin.com/in/shubham-yadav-766628177/)
- **Email:** [sk33142612@gmail.com](mailto:sk33142612@gmail.com)

---

© 2026 Shubham Yadav · Personal portfolio; design and content not licensed for reuse.
