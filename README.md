# 🍪 Wildflour Bakehouse - Sweet Delight, Baked with Love

A responsive landing page for an artisan bakery, built with HTML5, the Tailwind CDN, and hand-rolled CSS - no JavaScript required.

<div align="center">

### 🔗 [**View Live Demo**](https://stackiid.github.io/wildflour-bakehouse/) 🔗

</div>

---

## 📖 Overview

Wildflour Bakehouse is a single-page site for a fictional neighborhood bakery selling cookies, doughnuts, pastries, and cakes. It was built as a front-end practice project focused on utility-first styling with Tailwind, custom theme extension (brand colors and fonts), and a checkbox-driven mobile nav - all without writing a single line of JavaScript.

## ✨ Features

- Sticky header with logo, desktop nav, and a CSS-only mobile menu (checkbox toggle)
- Hero banner with rating pill, CTA button, and a decorative SVG "drip" divider
- Four-card feature strip (Premium Ingredients, Baked Fresh Daily, Made With Love, Natural & Healthy)
- Limited-time offer banner paired with a "Today's Special" mini-menu (item, description, price)
- Scrollable category grid (Cupcakes, Brownies, Doughnuts, Pastries, Cookies, Muffins)
- "Our Story" section with an image badge overlay
- Three-image bakery showcase grid with captioned highlights
- Dark-themed "Crafted Menus" panel with checklist-style bullet points
- Stats strip (years baking, recipes, customers, rating)
- Four-card testimonial grid with star ratings and customer photos
- Footer trust badges (Fast Delivery, Secure Payment, 100% Fresh, 24/7 Support) plus contact/quick-link columns

## 🧠 Concepts Demonstrated

| Concept                                  | Where it shows up                                                                                                                                              |
| ---------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Utility-first CSS (Tailwind via CDN)     | Layout, spacing, and responsive breakpoints throughout `index.html`                                                                                            |
| Tailwind theme customization             | Custom `colors` (choc, cream, gold, orange, etc.) and `fontFamily` in the inline `tailwind.config`                                                             |
| CSS-only interactivity                   | Checkbox-driven mobile nav toggle (zero JS)                                                                                                                    |
| Custom CSS alongside a utility framework | `style.css` handles bespoke components (hero card, drip divider, testimonial cards) that go beyond Tailwind utilities                                          |
| Responsive design                        | Custom `xs: 400px` breakpoint plus Tailwind's default responsive scale                                                                                         |
| Accessibility                            | `aria-label`, `aria-hidden`, and descriptive `alt` text across all imagery                                                                                     |
| Third-party integration                  | Google Fonts (Fredoka, Nunito), Font Awesome 6, Tailwind CDN                                                                                                   |
| Component-style markup                   | Repeated card patterns (feature cards, category items, testimonial cards) with CSS custom properties for per-card theming (`--card-bg`, `--icon-bg`, `--ring`) |

## 📁 Project Structure

```
Wildflour Bakehouse/
├── index.html                      # All page markup - nav, hero, features, offers,
│                                   # categories, story, showcase, menu, stats, testimonials, footer
├── styles
|   └── style.css                   # Custom component styles layered on top of Tailwind utilities
└── assets/
    ├── favicon.png                 # Browser tab icon
    └── wildflour-bakehouse.png     # Brand asset
```

## 🚀 Getting Started

**Prerequisites:** a web browser. Tailwind is pulled in via CDN, so there's no build step or `npm install`.

```bash
# Clone the repo
git clone <your-repo-url>
cd "Wildflour Bakehouse"

# Open directly
# Option A - just double-click index.html

# Option B - serve locally (recommended for correct relative paths)
python -m http.server 8000
# then visit http://localhost:8000
```

## 📝 Notes

- Uses the Tailwind CDN build (`cdn.tailwindcss.com`) rather than a compiled/purged build - fine for a demo, but not recommended for a production deployment (no tree-shaking, larger payload).
- All food and portrait imagery is pulled from Unsplash via direct URLs - swap these for your own photography before production use.
- Nav links (`#story`, `#menu`, `#categories`, `#footer`) point to in-page anchors; "Book a Table" and cart/search icons are visual only and not wired to any booking or e-commerce backend.
- Future improvement: migrate from the Tailwind CDN to a proper build pipeline (Tailwind CLI or PostCSS) and connect the "Book a Table" / menu ordering flow to a real backend.

## 📄 License

MIT - see the [LICENSE](./LICENSE) file in the root of the repository.
