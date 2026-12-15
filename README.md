# arnav's space

Portfolio website of Arnav Vishwakarma. Plain HTML, no build step.

## Put it online (Vercel, recommended)
1. Go to vercel.com, sign in, click **Add New → Project**.
2. Drag this whole `arnavs-space` folder in (or push it to a GitHub repo and import it).
3. Framework preset: **Other**. No build command. Click **Deploy**.

`vercel.json` adds the security headers, clean URLs and image caching automatically.

**Netlify** also works: drag the folder onto app.netlify.com/drop. The `_headers` file adds the same security headers there.

## Using a different web address
The site assumes it lives at **https://arnavs-space.vercel.app**. If your address is different
(for example a custom domain like arnav.dev), find and replace `https://arnavs-space.vercel.app` with your address in:
- `index.html` (canonical link, social preview tags, structured data)
- `sitemap.xml`
- `robots.txt`

Then check the social preview with the Open Graph checker at opengraph.xyz.

## What's included
- `index.html`: the whole site
- `img/`, `vid/`: photos and game clips
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png`: icons
- `og-image.jpg`: the preview card shown when the link is shared (1200 × 630)
- `site.webmanifest`: lets phones "Add to Home Screen" with the right icon and colour
- `robots.txt`, `sitemap.xml`: help Google find and index the site
- `404.html`: friendly "lost in space" page for broken links
- `vercel.json` / `_headers`: security headers for Vercel / Netlify

## Notes
- Fonts load from Google Fonts and the 3D library from cdnjs. Both are allowed in the security policy.
- Your email is written as HTML character codes in the page so simple spam bots don't read it; people still see and copy it normally.
