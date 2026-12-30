# GitHub Pages deployment

Wildflour Bakehouse is served at [stackiid.github.io/wildflour-bakehouse/](https://stackiid.github.io/wildflour-bakehouse/). The site uses static files. Its HTML contains the search and sharing metadata, so a crawler can read it without running the Tailwind script.

## Publish the site

1. Extract the archive and open the directory containing `index.html`. Copy that directory’s contents into the publishing root of the [repository](https://github.com/stackiid/wildflour-bakehouse).
2. Keep `styles/` and `assets/` beside `index.html`. Include `sitemap.xml` and `robots.txt` at the same level.
3. Follow the [local review steps](../CONTRIBUTING.md#review-the-page) and push the reviewed files to the publishing branch. For branch-based publishing, use the branch root as the Pages source.
4. Once published, open the live page and follow [Recipes](https://stackiid.github.io/wildflour-bakehouse/#categories) and [Products](https://stackiid.github.io/wildflour-bakehouse/#menu). Both links should reach their sections on the same page.

Publishing the outer archive folder as a subdirectory would place the site below an extra path and break the public image address.

## Search metadata

The canonical link, `og:url`, website and page entries in JSON-LD, and [sitemap](https://stackiid.github.io/wildflour-bakehouse/sitemap.xml) use the same address, including its trailing slash. The five section fragments are part of that page. Keep a single URL in the sitemap.

The included [crawler file](../robots.txt) is served under the project path. Crawlers look for directives at the host root, `https://stackiid.github.io/robots.txt`. The project sitemap can be submitted directly using the public address above.

## Verify the preview

1. Open [the shared JPEG](https://stackiid.github.io/wildflour-bakehouse/assets/social-preview.jpg) directly. It should show a pink pastry box and the headline “From oven to browser.”
2. View the page source. Check that `og:image` and `twitter:image` point to the same absolute HTTPS address. Compare the JPEG dimensions with the Open Graph tags and the JSON-LD image entry.
3. If the image changes, revise both alternative text fields and any dimensions that changed. Check a fresh share after publication. Social platforms can cache an earlier image.

| Placement       | Format and size   | Where it belongs                                  |
| --------------- | ----------------- | ------------------------------------------------- |
| Website sharing | JPEG, 2400 × 1260 | `assets/social-preview.jpg` in the published site |
| Repository card | PNG, 1280 × 640   | The repository’s social preview setting           |
| Portfolio card  | WebP, 1000 × 658  | The portfolio’s project image directory           |

The full-page PNG in `assets/` is a design reference. The site uses the landscape JPEG for shared links.

## Changing the public address

Update the canonical link, Open Graph URL, image addresses and JSON-LD identifiers together. Revise the sitemap, crawler file and documentation links, then check the image from the new address.
