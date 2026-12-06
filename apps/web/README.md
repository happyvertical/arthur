# @arthur/web

The Arthur homepage: one static page (SvelteKit, Svelte 5, `adapter-static`,
TypeScript). It has no trackers, no analytics, no third-party scripts and no
runtime server. The copy is a draft.

## Run it

From the repository root (Node 26, pnpm 11):

```sh
pnpm install
pnpm dev                          # dev server
pnpm build                        # writes apps/web/build
pnpm --filter @arthur/web preview # serve the built output locally
```

## Output

`pnpm build` writes plain files to `apps/web/build`: `index.html`, the
`_app/` assets and `favicon.svg`. Any static file host can serve that folder.
Pages are pre-rendered with trailing slashes.

The illustration on the page is plain HTML and CSS with a small script that
steps through it. With reduced motion requested, or without script, all four
steps are shown at once.

## Hosting options for arthur.happyvertical.com

Nothing is set up yet. Each option needs a decision from the domain owner.

| Option                 | What it needs                                                                                                                                         |
| ---------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub Pages           | A Pages source (a deploy workflow publishing `apps/web/build`), a `CNAME` for the domain, and a DNS `CNAME` record pointing at the GitHub Pages host. |
| Any static host or CDN | A build step running `pnpm build`, the `apps/web/build` folder as the publish directory, and a DNS record pointing the subdomain at the host.         |
| Own web server         | A copy of `apps/web/build` in the web root, TLS for the subdomain, and a DNS record for it.                                                           |

## Brand assets (draft)

`static/brand/` holds the draft logo set: full lockup, icon, and light, dark and monochrome
variants, each as SVG and PNG. They are drafts pending owner sign-off. The icon is the existing
favicon mark. The PNGs, `favicon.ico`, the touch and manifest icons and `og.png` (1200x630) were
rendered from the SVGs with headless Chrome. Edit the SVG, then re-render at the same sizes. The
lockup text uses the site's serif font stack, so convert it to outlines before the logo is
signed off.

## Error page hosting

`pnpm build` also writes `404.html`, which renders the site's not-found page. S3 and CloudFront only
serve it for missing paths if the distribution maps 403 and 404 responses to `/404.html` with status
404. That mapping lives in the hosting infrastructure, not in this repository; until it is set,
missing paths still return a bare 403.
