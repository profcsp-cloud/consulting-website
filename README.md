# consulting-website

Landing page for an independent consulting business. Plain static HTML and CSS: no build step, no dependencies.

## Files

- `index.html`: page content
- `styles.css`: dark theme styles (colours and fonts are CSS variables at the top)
- `vercel.json`: Vercel config (static output, clean URLs, basic security headers)

## Deploy on Vercel

1. In Vercel, choose **Add New > Project** and import this repository.
2. Leave **Framework Preset** as `Other`. No build command or output directory is needed.
3. Click **Deploy**. Every push to `main` redeploys automatically.

Or from the CLI: `npx vercel --prod`.

## Preview locally

```
npx serve .
```

## Before going live

Replace the bracketed placeholders in `index.html`: business name, service descriptions, testimonial and attribution, and contact details (including the `mailto:` address). Update the Privacy and Terms links once those pages exist.
