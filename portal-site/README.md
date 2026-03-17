# Portal of Collective Imagination — Website

Single-page static site for [portalofcollectiveimagination.com](https://portalofcollectiveimagination.com).

Built by Kim's AI Imaginarium · Burning Man 2026.

## Deploy to Vercel

### Option A — Vercel CLI (fastest)
```bash
npm i -g vercel
vercel --prod
```
When prompted:
- Project name: `portalofcollectiveimagination`
- Directory: `./` (current)
- Override settings: No

Then in Vercel dashboard → Settings → Domains → Add `portalofcollectiveimagination.com`

### Option B — Vercel Dashboard (no CLI)
1. Go to [vercel.com/new](https://vercel.com/new)
2. Import Git repository (push this folder to GitHub first), OR
3. Use "Deploy" → drag-and-drop this folder
4. After deploy: Settings → Domains → Add `portalofcollectiveimagination.com`
5. Follow Vercel's DNS instructions to point your domain

## Files
- `index.html` — The entire site (single file, no dependencies)
- `vercel.json` — Vercel config (cache headers, security headers, clean URLs)

## Updating the Crowdfundr link
When the campaign is live, find this line in `index.html`:
```html
<a href="mailto:kim@portalofcollectiveimagination.com?subject=I want to support the Portal" class="cta-button">Support the Portal</a>
```
Replace the `href` with your Crowdfundr URL and update the button text to "Back the Portal on Crowdfundr".
Also update the `funding-note` paragraph below it.
