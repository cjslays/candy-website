# Taxkeeping LLC website

One-page static site for Taxkeeping LLC. No build step. Plain HTML, CSS, and JavaScript.

## Files
- `index.html`: the website
- `favicon.svg`: browser tab icon
- `taxkeeping-logo.svg`: site logo (also `taxkeeping-logo.png`)
- `taxkeeping-background.webp`: page background scenery
- `taxkeeping-aspen-mountains.webp`: aspen and mountains artwork shown at the top of the page
- `404.html`: shown for missing pages
- `_headers`: security and caching headers for Cloudflare
- `robots.txt`: allows search engines to index the site

## Deploy on Cloudflare
1. Push these files to the root of a GitHub repository.
2. In the Cloudflare dashboard, go to **Workers & Pages**, then **Create**, then **Pages**, then **Connect to Git**, and pick the repository.
3. Use these build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
4. Click **Save and Deploy**.
5. Under **Custom domains**, add `taxkeepingllc.com` (and `www.taxkeepingllc.com`).

Every push to the main branch redeploys the site automatically.

## Contact form
The form sends submissions to candy@taxkeepingllc.com through [Web3Forms](https://web3forms.com).

The access key in `index.html` (the hidden `access_key` field) is tied to candy@taxkeepingllc.com. To change where messages go, create a new access key for the new address at web3forms.com and replace the key in `index.html`.
