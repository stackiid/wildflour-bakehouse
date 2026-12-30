# Contributing to Wildflour Bakehouse

The project is a single static page. Edit [the markup](./index.html) for copy, links and photographs. Use [the stylesheet](./styles/style.css) for shared components, breakpoints and motion. The [content guide](./docs/CONTENT_MANAGEMENT.md) maps the menu, offers and categories to their markup.

## Before editing

1. Follow [Getting Started](./README.md#getting-started) and open a local copy.
2. Identify the section you want to change. Check where it appears in the desktop navigation, mobile menu and footer.
3. Keep the change focused. For example, a new special needs a name, description, price, photograph and alternative text. It only needs a new category if it introduces a product group.

## Review the page

Check the affected section at the widths below. Use both sides of a breakpoint when changing layout rules.

| Width            | What to inspect                                                                                                                             |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 390px and 400px  | The booking label changes from **Book** to **Book a Table**. The logo and menu toggle should stay visible.                                  |
| 639px and 640px  | Check the switch from three to six categories. Compare any horizontal overflow with the [known limitations](./README.md#known-limitations). |
| 768px            | Inspect the tall showcase image, the two smaller photographs and the four statistics.                                                       |
| 1024px and wider | Check desktop navigation, side-by-side content and the four review cards.                                                                   |

Open the mobile menu, follow **Recipes** and close the menu. Check that **Products** reaches the menu panel and **Contact** reaches the footer. Use `Tab` to inspect focus outlines. Enable reduced motion and reload to check the rotating hero image.

## Send a pull request

Review the changes with `git diff` and run `git diff --check`. Describe the reason for the edit, list the sections affected and include the viewport widths you checked. If you added a photograph, include its source and explain any change to the crop.

For metadata changes, follow the [sharing checks](./docs/DEPLOYMENT.md#verify-the-preview).
