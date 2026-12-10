# Grant Daycare LLC
Five-page static site, with original garden-inspired branding and no external runtime dependencies.

## Run in VS Code
Open the extracted project folder in VS Code, then:
```sh
npm install
npm run dev
```
Open http://localhost:5173. Restart the development server after edits.
Node.js 18+ required.
```sh
npm run build
```
Deploy dist/ to Vercel, Cloudflare Pages or another static host (build command npm run build; output directory dist). The ZIP also includes the prebuilt dist directory. Each route is pre-rendered, with no SPA rewrite required.

Edit content/business.json, programs.json and faqs.json; templates in src/site.mjs; styling and artwork in public/. Facebook is configured in business.json; an empty value hides the link.

This is an unpublished draft. Noindex/nofollow and robots.txt restrictions remain until owner authorization and content review. Add a final domain, canonical URLs and sitemap at launch. See AUDIT.md.
