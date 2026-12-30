# Support

Wildflour Bakehouse is a website demonstration. For a visual reference, open the [live site](https://stackiid.github.io/wildflour-bakehouse/). The contact details and prices belong to the example page.

## Using the site

**Where does Order Now lead?**

It scrolls to the [menu highlights](https://stackiid.github.io/wildflour-bakehouse/#menu). The category links and **Claim Discount** lead to the same section. The demo has no cart, payment or reservation service.

**Why does Recipes show categories?**

The label points to the [category grid](https://stackiid.github.io/wildflour-bakehouse/#categories). Each of the six photographs links to the menu overview.

**How do I close the mobile menu?**

Select the hamburger icon again. Following a link scrolls the page and leaves the menu open.

## Troubleshooting

| Symptom                                       | What to check                                                                                                                                                                            |
| --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The local server displays a directory listing | Start the server in the folder that contains `index.html`. See [Getting Started](./README.md#getting-started).                                                                           |
| The layout looks incomplete                   | Check that `styles/style.css` loads and that the browser can reach `cdn.tailwindcss.com`. Tailwind generates utility styles in the browser.                                              |
| Photographs, fonts or icons are missing       | Inspect requests to Unsplash, Google Fonts and cdnjs in the browser’s Network panel.                                                                                                     |
| The final category extends off screen         | Check the viewport width. The six-column layout can overflow between 640 and 735 pixels.                                                                                                 |
| A shared link shows an older image            | Open the [preview image](https://stackiid.github.io/wildflour-bakehouse/assets/social-preview.jpg) directly and follow the [deployment checks](./docs/DEPLOYMENT.md#verify-the-preview). |

## Report a problem

Use the [repository issue tracker](https://github.com/stackiid/wildflour-bakehouse/issues). Include the section, browser, viewport width and steps to reproduce the issue. Mention whether it occurs on the live site, a local copy or both. For layout problems, a screenshot that shows the right edge of the browser is helpful.
