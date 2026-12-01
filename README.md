# plenumlabs.ai

The public "coming soon" page for Plenum Labs, served by GitHub Pages at
<https://plenumlabs.ai/>.

- `index.html` is the whole page: inline CSS, one inline SVG, no script and no
  external assets.
- `404.html` is shown for any address that does not exist.
- `CNAME` tells GitHub Pages which domain this site answers on. Deleting it
  disconnects the domain.
- `.nojekyll` makes GitHub Pages publish the files as they are, without a
  build step.

A push to `main` publishes within a minute or two.

The page is a copy of the one kept in the product repository, with one
intended difference: this copy carries no "do not index" instruction, because
it is the public address. A change to the page should be made in both places.
