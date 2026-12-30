# Wildflour Bakehouse

![HTML5](https://img.shields.io/badge/HTML-5-E34F26)
![CSS3](https://img.shields.io/badge/CSS-3-1572B6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4)
![CSS menu](https://img.shields.io/badge/Mobile%20menu-CSS%20only-6B4A3F)
![License](https://img.shields.io/badge/license-MIT-green)

Wildflour Bakehouse is a responsive, single-page website for a fictional artisan bakery. Visitors can browse six categories of baked goods, check today’s specials, read the bakery’s story and explore customer reviews.

The site combines HTML5, Tailwind CSS and a custom stylesheet. The mobile menu uses a checkbox and CSS, so it runs without an application script.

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

- Sticky, translucent header with desktop navigation and a CSS-only mobile menu
- Hero with a rotating cookie photograph, rating, **Order Now** link and an SVG drip divider
- Four feature cards highlighting ingredients and daily baking
- Introductory offer and a **Today's Special** list with photographs, descriptions and prices in rupees
- Six circular category links for cupcakes, brownies, doughnuts, pastries, cookies and muffins
- Bakery story, a three-photo showcase and a menu panel for morning bakes, cakes and sweet treats
- Bakery statistics, four customer reviews and a footer with contact details
- Reduced motion styles for visitors who prefer shorter transitions and animations

## Page Sections

| Order | Section            | Anchor                                                                      | Content                                                        |
| ----- | ------------------ | --------------------------------------------------------------------------- | -------------------------------------------------------------- |
| 1     | Header             |                                                                             | Logo, navigation, search and cart icons, **Book a Table** link |
| 2     | Hero               | [`#home`](https://stackiid.github.io/wildflour-bakehouse/#home)             | Headline, rating, cookie photograph and **Order Now** link     |
| 3     | Feature cards      |                                                                             | Ingredients, freshness, preparation and nutrition              |
| 4     | Offer and specials |                                                                             | First-order discount and three featured items                  |
| 5     | Categories         | [`#categories`](https://stackiid.github.io/wildflour-bakehouse/#categories) | Six product categories                                         |
| 6     | Story              | [`#story`](https://stackiid.github.io/wildflour-bakehouse/#story)           | Bakery story and photograph                                    |
| 7     | Showcase           |                                                                             | Bread, pastries and brownies with captions                     |
| 8     | Menu highlights    | [`#menu`](https://stackiid.github.io/wildflour-bakehouse/#menu)             | Morning Bakes, Signature Cakes and Sweet Treats                |
| 9     | Statistics         |                                                                             | Years of baking, recipes, customers and average rating         |
| 10    | Testimonials       |                                                                             | Four sample reviews with portraits and ratings                 |
| 11    | Footer             | [`#footer`](https://stackiid.github.io/wildflour-bakehouse/#footer)         | Trust badges, links and contact details                        |

All five anchors lead to sections of the same page. The offers, prices, customer reviews and contact details are sample content.

## Tech Stack

| Category      | Technology                                                                                                                                                  |
| ------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Markup        | HTML5 with semantic elements (`header`, `nav`, `main`, `section`, `article`, `footer`)                                                                      |
| Styling       | Tailwind CSS via the Play CDN script, plus a custom stylesheet using custom properties, Grid, Flexbox, `clamp()`, `position: sticky`, and `backdrop-filter` |
| Fonts         | Fredoka for headings and Nunito for body text, served by Google Fonts                                                                                       |
| Icons         | Font Awesome from cdnjs                                                                                                                                     |
| Images        | Unsplash photographs, a local favicon and a local sharing image                                                                                             |
| JavaScript    | The Tailwind Play CDN script reads the inline `tailwind.config` settings                                                                                    |
| Build tooling | None                                                                                                                                                        |

## Project Structure

| Path                                                            | Purpose                                                                                    |
| --------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [`index.html`](./index.html)                                    | Page content, navigation, Tailwind configuration and search metadata                       |
| [`styles/style.css`](./styles/style.css)                        | Design tokens, component styles, breakpoints and animation                                 |
| `assets/favicon.png`                                            | Browser tab icon                                                                           |
| `assets/wildflour-bakehouse.png`                                | Full-page screenshot for reference                                                         |
| `assets/social-preview.jpg`                                     | Sharing image for Open Graph and X cards                                                   |
| [`sitemap.xml`](./sitemap.xml) and [`robots.txt`](./robots.txt) | Canonical page listing and crawler directives                                              |
| [`docs/`](./docs/)                                              | [Content guide](./docs/CONTENT_MANAGEMENT.md) and [deployment guide](./docs/DEPLOYMENT.md) |

See [Contributing](./CONTRIBUTING.md) for review steps and [Support](./SUPPORT.md) for troubleshooting.

## Prerequisites

- A current browser with JavaScript enabled for Tailwind's Play CDN.
- Internet access for Tailwind CSS, fonts, icons and Unsplash photographs.
- Python 3 for the local server below, or another static file server.

## Getting Started

Clone the repository and enter the project folder.

```bash
git clone https://github.com/stackiid/wildflour-bakehouse.git
cd wildflour-bakehouse
```

If you have the ZIP, extract it and open a terminal in the folder containing `index.html`. There are no packages to install or build commands to run.

You can open `index.html` directly in a browser or serve the site locally.

```bash
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py -3` in place of `python3`. Visit [the local site](http://127.0.0.1:8000/) and select **Products** to reach the menu. Press `Ctrl+C` in the terminal to stop the server.

## Design System

### Tailwind Theme Extension

The inline `tailwind.config` in `index.html` extends the default theme.

| Setting          | Values                                                                                            |
| ---------------- | ------------------------------------------------------------------------------------------------- |
| Extra breakpoint | `xs` at 400px                                                                                     |
| Colors           | `choc`, `chocLight`, `cream`, `gold`, `orange`, `beige`, `pink`, `skyblue`, `paleyellow`, `peach` |
| Font families    | `display` (Fredoka), `body` (Nunito)                                                              |

### Custom Stylesheet

The `:root` block in `styles/style.css` defines the palette, three corner radii (`--radius-sm`, `--radius-md` and `--radius-lg`) and two shadows (`--shadow-soft` and `--shadow-card`).

The main colors are chocolate (`#3E2723`), cream (`#FFF8F0`), gold (`#F4A934`) and orange (`#F2784B`). Individual cards use `--card-bg`, `--icon-bg` and `--ring` for local accents. The three button styles are `.btn-primary`, `.btn-secondary` and `.btn-outline`.

## Responsive Design

The page combines Tailwind utilities with media queries in the custom stylesheet. Typography, button sizes and spacing scale with `clamp()`.

| Breakpoint  | Behavior                                                                                                                               |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| Below 400px | The booking link reads **Book**.                                                                                                       |
| From 400px  | The label expands to **Book a Table** and header controls gain space.                                                                  |
| From 640px  | The category grid expands from three to six columns and reviews from one to two columns. Search and cart controls appear.              |
| From 768px  | The photo showcase uses two columns. Statistics, footer badges and footer links each use four columns.                                 |
| From 1024px | Desktop navigation replaces the menu toggle. The hero, story and menu use side-by-side layouts. Features and reviews use four columns. |

### Mobile Menu

The menu label targets a hidden checkbox with `id="menuToggle"`. When the checkbox is checked, `.menu-toggle-checkbox:checked ~ .mobile-menu` expands the panel. The checkbox and panel share a parent, and the checkbox appears first. Selecting the label again closes the panel.

## Accessibility

- The document declares `lang="en"` and uses semantic landmarks.
- The primary and mobile navigation regions have separate labels. Icon buttons and social links have accessible names.
- Each photograph has an `alt` attribute. The logo mark and decorative hero elements use `aria-hidden`.
- Links and buttons have visible focus outlines. The mobile toggle has a keyboard limitation described [below](#known-limitations).
- The `prefers-reduced-motion` rule shortens transitions and animations and disables smooth scrolling.

## SEO

The [live page](https://stackiid.github.io/wildflour-bakehouse/) is the canonical URL. Its five section links share one entry in the [sitemap](./sitemap.xml).

The HTML includes a title, description, Open Graph tags, an X large-image card and JSON-LD for the website and page. Both sharing formats use the same 2400 × 1260 JPEG. The [deployment guide](./docs/DEPLOYMENT.md) explains how to check the image and public paths.

## Performance Considerations

- The hero photograph loads eagerly. The other 19 photographs use native lazy loading.
- Image dimensions reserve layout space while photographs load.
- Google Fonts uses preconnect hints and `display=swap`. The Tailwind Play CDN generates utility styles in the browser.
- The full-page screenshot stays in the repository for reference. The sharing image appears only in metadata.

## Known Limitations

- Search and cart controls are visual examples. The booking, order and discount links navigate within the page. There is no reservation service, checkout or backend.
- Social links use `#` placeholders. The support and policy links return to the footer.
- The mobile menu retains its **Open menu** label and remains open after selecting a link. The hidden checkbox and its label cannot be reached with `Tab`.
- At widths from 640 to 735 pixels, the six category circles can extend beyond the right edge of the viewport.
- The hero rating references 1998, while the sample footer copyright starts in 2003.

## License

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.

Copyright (c) 2026 Ubaid Ahmad

## Acknowledgements

- Photographs from [Unsplash](https://unsplash.com)
- Fredoka and Nunito from [Google Fonts](https://fonts.google.com)
- Icons from [Font Awesome](https://fontawesome.com)
- Styling utilities from [Tailwind CSS](https://tailwindcss.com)
