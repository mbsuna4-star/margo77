# Margo77

A dark, responsive Astro + TypeScript starter website for free everyday online tools.

## Included
- Homepage and tool directory
- Percentage calculator
- Length unit converter
- Word counter
- Age calculator
- QR code generator
- About, contact, privacy, terms and custom 404 pages
- Astro content collection for guides
- Sitemap integration, robots.txt, canonical and Open Graph metadata
- Dark responsive design, skip link, keyboard focus styles and reduced-motion support
- Unit tests for calculation utilities

## Requirements
- Node.js 20.3+ (recommended current LTS)
- npm

## Install and run
```sh
npm install
npm run dev
```
Open the local URL printed by Astro.

## Checks
```sh
npm test
npm run check
npm run build
npm run preview
```

## Configuration before launch
Edit `src/config/site.ts`:
- Set the actual production URL (currently `https://example.com`)
- Set a monitored contact email (currently `hello@example.com`)
- Update site description, navigation and footer links

Also update `astro.config.mjs` to use the production URL. Search the project for `example.com`, `[LEGAL OWNER]`, `[JURISDICTION]`, and `placeholder` to find launch items.

## Content
Guides live in `src/content/guides/`. The collection schema is in `src/content.config.ts`. Add frontmatter matching the schema and Markdown body content.

## QR generator dependency
The QR page uses a dynamic import from the `qrcode` package, included in `package.json`. The import is isolated to the QR tool and is bundled with the site during the build.

## Deployment
The project is statically generated and suitable for Cloudflare Pages:
- Build command: `npm run build`
- Output directory: `dist`
- Set the production URL in both site config and Astro config before deployment.
- Connect the repository to Cloudflare Pages and deploy the `dist` output.

Netlify and Vercel can also serve the static `dist` directory.

## Forms and analytics
No form endpoint, analytics, authentication, database, or tracking script is configured. The contact page uses a mailto link and explicitly does not claim to submit a form. Configure a real provider only after selecting one and documenting its data practices.

## Important assumptions and unresolved owner inputs
- `Margo77` is the chosen brand name; trademark and domain availability have not been checked.
- `example.com` and `hello@example.com` are placeholders.
- Legal owner, jurisdiction, privacy contact and final legal copy require owner input and review.
- The project uses English as its initial language and a global audience assumption.
- QR generation currently depends on a third-party CDN-loaded package; review and bundle locally before production.
- No analytics, newsletter, contact form backend, or business address was supplied.
- The site does not include a BMI calculator; the initial tools are general-purpose and avoid presenting body measurements as a target or judgment.

## Project structure
```text
src/
  config/site.ts
  content/guides/
  content.config.ts
  layouts/BaseLayout.astro
  pages/
    tools/
    about.astro
    contact.astro
    index.astro
    privacy.astro
    terms.astro
    404.astro
  styles/global.css
  utils/calculators.ts
tests/
```

## Verification status
This source package has been assembled, but dependency installation, Astro type checking, browser testing and production build have not been run in this environment. Run the commands above before declaring the deployment production-ready.
