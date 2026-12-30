# Editing bakery content

The entire landing page lives in [`index.html`](../index.html). Save your changes and refresh the [local site](../README.md#getting-started) to review them. Use the section comments and class names below to find the relevant markup.

## Offers and daily specials

The first-order discount appears twice in `.offer-banner`. Update the percentage in both `.offer-title` and `.offer-sub`. The **Claim Discount** link scrolls to `#menu`.

The three items in **Today's Special** are separate `<li>` elements in `.special-list`.

| Item              | Displayed price |
| ----------------- | --------------: |
| Chocolate Brownie |          Rs 499 |
| Cream Doughnut    |          Rs 249 |
| Berry Cupcake     |          Rs 189 |

To replace a special, edit its photograph, alternative text, name, short description and `.price` together. Keep the thumbnail at 56 × 56 pixels. The amount is plain text, so include the currency prefix when editing it.

## Categories and menu

Each `.cat-item` contains a circular image and a visible product label. The `--ring` property on `.cat-circle` sets the border color for that item. Changing a label here leaves the separate menu copy untouched.

| Link or control                        | Destination   | Content to edit                                 |
| -------------------------------------- | ------------- | ----------------------------------------------- |
| Home and the wordmark                  | `#home`       | Hero heading, photograph and rating             |
| About Us                               | `#story`      | Bakery story and photograph                     |
| Products, Order Now and category cards | `#menu`       | Morning Bakes, Signature Cakes and Sweet Treats |
| Recipes                                | `#categories` | Six category links                              |
| Contact, Book a Table and Explore Menu | `#footer`     | Contact details and footer links                |

If you rename a section ID, search for its old fragment in both navigation menus, the footer, the call-to-action links and the [README](../README.md#page-sections). Keep each ID unique.

## Photography and reviews

- **Hero** uses an eager-loading image inside a circular frame. Keep the subject near the center of the crop.
- **Showcase** uses a tall first photograph and two smaller images. Update each `.showcase-caption` alongside its photograph.
- **Reviews** pair a quotation and star icons with a portrait, name and role. Check that the portrait’s alternative text matches the displayed identity.

Preserve each image’s `width`, `height` and `loading` attributes when replacing a source of the same proportions. The imagery for a shared link is managed separately in the [deployment guide](./DEPLOYMENT.md#verify-the-preview).

## Colors and type

The Tailwind configuration in the HTML supplies utility colors. The `:root` block in [`style.css`](../styles/style.css) supplies custom properties for component styles. For a site-wide color change, check both definitions. For example, Tailwind’s `chocLight` corresponds to `--choc-light` in the stylesheet.

Use a local property such as `--card-bg` to change just one feature card. Preview the result at narrow and wide widths using the [contribution checklist](../CONTRIBUTING.md#review-the-page).
