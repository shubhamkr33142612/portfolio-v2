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
| 03 | Selected work | 7 products, Wbcom Designs first: BuddyNext (community platform), Learnomy (LMS), MediaVerse (photo & video sharing), then WooCommerce Dynamic Pricing & Discounts with AI, Return, Refund & Replace (RMA), WhatsApp order notifications and PDF File Name add-on for Contact Form 7 — each with a real live-site capture linking to its public page |
| 04 | Experience | Wbcom Designs (Nov 2025 – Present), RTW Technologies (Jun 2023 – Nov 2025), BTech CSE (2017–2021) |
| 05 | Services | Expandable accordion: WordPress plugins, WooCommerce extensions, REST APIs, LMS & community, automation & MCP |
| — | Contact | Dark CTA panel with circular LinkedIn button, direct email + WhatsApp buttons, footer bar and live IST clock |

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
- Hover-morphing accordion rows
- Selected-work cards use real live-site captures: hover/focus lifts the frame, zooms the screenshot slightly and reveals a "View live ↗" chip; each card opens its live source in a new tab
- Accessible fallbacks: honours `prefers-reduced-motion`, and `<noscript>` styles keep all content visible when JavaScript is off

## Tech

- **One page:** `index.html` holds the markup, inline CSS and vanilla JS (~52 KB)
- **Fonts:** Anton, Instrument Serif, Space Grotesk, Space Mono via Google Fonts, with system fallbacks
- **Graphics:** seven enhanced live-site captures in `assets/work/` (1440×945 JPG, 134–196 KB each, lazy-loaded with intrinsic `width`/`height`), plus an inline SVG badge and an inline data-URI favicon — no third-party images, icon fonts or emoji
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
│   ├── work/                   ← live product captures, 1440×945 JPG (134–196 KB each)
│   │   ├── buddynext.jpg
│   │   ├── learnomy.jpg
│   │   ├── mediaverse.jpg
│   │   ├── dynamic-pricing.jpg
│   │   ├── rma.jpg
│   │   ├── whatsapp.jpg
│   │   └── pdf-addon.jpg
│   ├── preview-desktop.png     ← full-page preview, 1280×9242
│   └── preview-mobile.png      ← full-page mobile preview, 390×11655
├── .nojekyll
└── README.md
```

## Work captures

The seven Selected work visuals are real screenshots taken from the live public pages (26 Dec 2026), captured at 2× resolution in Chrome and downsampled to 1440×945 JPG with a light colour/contrast/sharpen pass. Promo bars, cookie notices and chat widgets were hidden before capture; nothing in the screenshots is staged or composited.

| Card | Live source |
| --- | --- |
| BuddyNext | https://buddynext.com/ |
| Learnomy | https://learnomy.app/ |
| MediaVerse | https://wpmediaverse.com/ |
| Dynamic Pricing & Discounts with AI | https://codecanyon.net/item/woocommerce-dynamic-pricing-discounts-with-ai/24165502 |
| Return, Refund & Replace (RMA) | https://codecanyon.net/item/return-replace-refund-exchange-for-woocommerce-rma/33040745 |
| WhatsApp Order Notifications | https://woocommerce.com/products/whatsapp-notification-and-messaging/ |
| PDF File Name Add-on for CF7 | https://redefiningtheweb.com/product/pdf-file-name-add-on-for-cf7/2112/ |

Each visual links to its live source in a new tab; the gradient panels show only while an image is loading or if it fails.

## Content & accuracy

Roles, dates, education, location, products and stats come from Shubham's LinkedIn profile and verified product details. Contact links — email [sk33142612@gmail.com](mailto:sk33142612@gmail.com) and WhatsApp [+91 80050 97458](https://wa.me/918005097458) — are published at Shubham's request. No résumé download and no unverifiable metrics are published here.

## Related

- **v1 portfolio site:** [shubhamkr33142612/portfolio](https://github.com/shubhamkr33142612/portfolio) · live at https://shubhamkr33142612.github.io/portfolio/
- **GitHub profile README:** [shubhamkr33142612/shubhamkr33142612](https://github.com/shubhamkr33142612/shubhamkr33142612)
- **LinkedIn:** [shubham-yadav-766628177](https://www.linkedin.com/in/shubham-yadav-766628177/)
- **Email:** [sk33142612@gmail.com](mailto:sk33142612@gmail.com)

---

© 2027 Shubham Yadav · Personal portfolio; design and content not licensed for reuse.
