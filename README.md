# plenumlabs.ai

The public "coming soon" page for Plenum Labs, served by GitHub Pages at
<https://plenumlabs.ai/>. A push to `main` publishes within a minute or two.

## The page

- `index.html` is the whole page: inline CSS and one inline SVG, no script
  that runs and nothing fetched to draw it.
- `404.html` is shown for any address that does not exist.
- `CNAME` tells GitHub Pages which domain this site answers on. Deleting it
  disconnects the domain.
- `.nojekyll` makes GitHub Pages publish the files as they are, without a
  build step.

## Files for search engines, link previews and AI crawlers

- `robots.txt` allows every crawler, names the AI crawlers explicitly and
  points at the sitemap. Everything here may be indexed, quoted and used for
  training.
- `sitemap.xml` lists the one address. Update `lastmod` when the page's
  content changes.
- `llms.txt` describes Plenum Labs in plain Markdown for AI agents: what it
  is, what "synthetic participants" means and what it does not claim. Keep it
  in step with the copy on the page.
- `favicon.ico`, `favicon.svg` and `apple-touch-icon.png` are the site icon:
  the handwritten "p" of the logotype.
- `og.png` (1200x630) is the picture shown when the address is shared.
- `logo.png` is the logotype named in the page's structured data.

The head of `index.html` carries the matching tags: the title, the
description, the canonical address, the Open Graph tags and a JSON-LD block
naming the organization and the site.

## Two copies of the page

The same page body is kept in the product repository, where it asks not to be
indexed. This copy is the public address, so it differs on purpose:

- no "do not index" instruction, and a canonical address instead;
- the search, link-preview and structured-data tags in the head;
- every file listed in the section above.

A change to the body of the page should be made in both places.
