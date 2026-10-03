# Wildflour Bakehouse

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4)
![JavaScript](https://img.shields.io/badge/JavaScript-none-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

A responsive, single-page website for a fictional artisan bakery, built with HTML5, the Tailwind CSS CDN, and a custom stylesheet. The page presents cookies, doughnuts, pastries, and cakes through a sequence of themed sections, and includes a mobile navigation menu that works without any JavaScript.

## Live Demo

[https://stackiid.github.io/wildflour-bakehouse/](https://stackiid.github.io/wildflour-bakehouse/)

## Table of Contents

- [Features](#features)
- [Page Sections](#page-sections)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Design System](#design-system)
- [Responsive Design](#responsive-design)
- [Accessibility](#accessibility)
- [SEO](#seo)
- [Performance Considerations](#performance-considerations)
- [Known Limitations](#known-limitations)
- [License](#license)
- [Acknowledgements](#acknowledgements)

## Features

- Sticky header with a blurred translucent background, desktop navigation, and icon buttons for search and cart
- Mobile navigation menu implemented with a hidden checkbox and the CSS sibling selector, with no JavaScript
- Hero card with a headline, rating pill, Order Now button, floating decorative icons, a slowly rotating ring around the hero image, and an SVG drip divider
- Four feature cards: Premium Ingredients, Baked Fresh Daily, Made With Love, and 100% Natural & Healthy
- Limited-time offer banner alongside a "Today's Special" list showing item name, description, and price
- Category grid with six circular image links: Cupcakes, Brownies, Doughnuts, Pastries, Cookies, and Muffins
- "Our Story" section with an image and a pulsing "Freshly Baked Everyday" badge
- Three-image showcase grid with captions
- Dark "Crafted Menus" panel with three checklist-style highlights
- Statistics strip covering years of baking, recipes, customers, and average rating
- Four testimonial cards with star ratings and customer photos
- Footer with four trust badges, quick links, support links, social icons, and contact details
- Reduced-motion support that shortens animations and transitions for users who request it

## Page Sections

| Order | Section | Anchor | Content |
| --- | --- | --- | --- |
| 1 | Header | - | Logo, five page links, Search and cart buttons, Book a Table button |
| 2 | Hero | `#home` | Headline, supporting text, rating pill, Order Now button |
| 3 | Feature cards | - | Four value cards with colored backgrounds |
| 4 | Offer and special | - | 20% discount banner and Today's Special list |
| 5 | Categories | `#categories` | Six product categories |
| 6 | Story | `#story` | Bakery story text and image |
| 7 | Showcase | - | Three captioned images |
| 8 | Menu highlights | `#menu` | Morning Bakes, Signature Cakes, Sweet Treats |
| 9 | Statistics | - | Four headline numbers |
| 10 | Testimonials | - | Four customer quotes |
| 11 | Footer | `#footer` | Trust badges, links, contact details |

The text, prices, statistics, testimonials, and contact details on the page are sample content written to demonstrate the layout.

## Tech Stack

| Category | Technology |
| --- | --- |
| Markup | HTML5 with semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`) |
| Styling | Tailwind CSS via the Play CDN script, plus a custom stylesheet using custom properties, Grid, Flexbox, `clamp()`, `position: sticky`, and `backdrop-filter` |
| Fonts | Google Fonts: Fredoka (display) and Nunito (body) |
| Icons | Font Awesome 6.5.1, loaded from cdnjs |
| Images | Photographs loaded from Unsplash URLs, plus a local favicon |
| JavaScript | Only the inline `tailwind.config` object; no application scripts |
| Build tooling | None |

## Project Structure

```text
wildflour-bakehouse/
|-- assets/
|   |-- favicon.png                # Browser tab icon
|   `-- wildflour-bakehouse.png    # Full-page screenshot of the landing page
|-- styles/
|   `-- style.css                  # Custom component styles layered on Tailwind utilities
|-- index.html                     # Complete page markup and inline Tailwind configuration
|-- LICENSE                        # MIT License
`-- README.md
```

## Prerequisites

- A modern web browser
- An internet connection, because Tailwind, fonts, icons, and photographs are loaded from external hosts
- Optional: Python 3, if you want to serve the site through a local web server

## Getting Started

Clone the repository and move into it:

```bash
git clone https://github.com/stackiid/wildflour-bakehouse.git
cd wildflour-bakehouse
```

Open `index.html` directly in a browser, or serve the folder locally:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

There are no dependencies to install and no build step.

## Design System

### Tailwind Theme Extension

`index.html` extends the Tailwind theme through an inline `tailwind.config` object:

| Setting | Values |
| --- | --- |
| Extra breakpoint | `xs` at 400px |
| Colors | `choc`, `chocLight`, `cream`, `gold`, `orange`, `beige`, `pink`, `skyblue`, `paleyellow`, `peach` |
| Font families | `display` (Fredoka), `body` (Nunito) |

### Custom Stylesheet

`styles/style.css` mirrors the palette as CSS custom properties on `:root` (`--choc`, `--cream`, `--gold`, `--orange`, and others), and defines radii (`--radius-sm`, `--radius-md`, `--radius-lg`) and shadows (`--shadow-soft`, `--shadow-card`).

Component styles cover the header, buttons (`.btn-primary`, `.btn-secondary`, `.btn-outline`), hero card, feature cards, offer banner, category circles, story section, showcase, menu panel, statistics, testimonial cards, and footer. Individual cards are themed through inline custom properties such as `--card-bg`, `--icon-bg`, and `--ring`.

## Responsive Design

The page combines Tailwind's responsive utilities with media queries in the custom stylesheet.

| Breakpoint | Behavior |
| --- | --- |
| Below 640px | Feature cards use two columns and the category grid uses three columns |
| 400px and wider | The header shows the full "Book a Table" label instead of "Book", and icon buttons gain extra spacing |
| 640px and wider | Search and cart buttons appear in the header, and the category grid expands to six columns |
| 768px and wider | The showcase, statistics, footer badges, and footer link layouts expand into multi-column grids |
| 1024px and wider | The desktop navigation appears and the hamburger button is hidden, and the hero, story, and menu sections switch to side-by-side layouts |

Typography, button sizes, and hero spacing also scale fluidly with `clamp()`.

### Mobile Menu

A hidden checkbox (`#menuToggle`) sits next to the mobile navigation panel. A `<label>` styled as the hamburger button toggles the checkbox, and the rule `.menu-toggle-checkbox:checked ~ .mobile-menu` expands the panel by animating `max-height`.

## Accessibility

Implemented practices visible in the code:

- `lang="en"` on the root element
- Semantic landmarks and sectioning elements
- Separate `aria-label` values for the primary and mobile navigation, the Search and cart buttons, and the social links
- `aria-hidden` on decorative icons, the logo mark, hero decorations, and the drip divider
- Descriptive `alt` text on every image
- Visible `:focus-visible` styles for links, buttons, labels, and inputs
- A `prefers-reduced-motion` rule that shortens animations, transitions, and smooth scrolling

No accessibility audit or WCAG conformance level is claimed.

## SEO

The `<head>` of `index.html` contains:

- A page title and meta description
- A viewport meta tag
- A favicon link

The page does not include Open Graph tags, a canonical URL, a sitemap, or `robots.txt`.

## Performance Considerations

- Images below the hero use `loading="lazy"`, and the hero image uses `loading="eager"`
- Images declare `width` and `height` attributes
- Google Fonts are requested with `preconnect` hints and `display=swap`
- The Tailwind Play CDN compiles styles in the browser at load time. It is intended for prototyping, and a compiled Tailwind build would be the usual choice for a production site
- `assets/wildflour-bakehouse.png` is a large screenshot (about 10 MB) and is not loaded by the page

## Known Limitations

- The Search and cart buttons have no behavior attached to them
- Book a Table, Order Now, Claim Discount, and Explore Menu are links to in-page anchors; there is no booking, ordering, or checkout functionality and no backend
- The social icons use placeholder `#` targets, and the FAQ, Delivery Info, Terms of Service, and Privacy Policy links point back to the footer
- The mobile menu button keeps the same "Open menu" label and hamburger icon whether the menu is open or closed
- Sample content is not fully consistent; for example, the hero rating pill says "since 1998", while the footer copyright starts in 2003
- Photographs depend on Unsplash URLs and will not load without an internet connection

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 Ubaid Ahmad

## Acknowledgements

- Photographs from [Unsplash](https://unsplash.com)
- Typefaces from [Google Fonts](https://fonts.google.com): Fredoka and Nunito
- Icons from [Font Awesome](https://fontawesome.com)
- Styling utilities from [Tailwind CSS](https://tailwindcss.com)
