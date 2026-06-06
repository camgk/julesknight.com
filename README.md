# The Young Onset Dementia Practice

A calm, accessible one-page website for a young onset dementia specialist moving into freelance consulting and support work. The site is static-first, SEO-ready, and designed for people diagnosed before 65, family carers, employers, and care professionals.

## Tech Stack

- Astro
- MDX for editable content sections
- TypeScript
- Plain CSS with shared design tokens
- GSAP for gentle, reduced-motion-aware reveals
- GitHub Pages deployment

## Install

```bash
npm install
```

## Run Locally

```bash
npm run dev
```

The local dev server usually runs at `http://localhost:4321`.

## Build

```bash
npm run build
```

This runs `astro check` and creates the static output in `dist/`.

## Edit Copy

Most editable site copy lives in:

- `src/content/site.mdx`
- `src/content/services.mdx`
- `src/content/faq.mdx`
- `src/content/testimonials.mdx`

The global business details, email, booking link, and SEO defaults live in `src/site.config.ts`.

## Update Images

Replace the files in `public/images/`:

- `hero.png`
- `about.png`

Keep descriptive alt text in `src/pages/index.astro` accurate whenever images change.

## Change Colours And Type

Design tokens live in `src/styles/tokens.css`. Global layout, responsive rules, components, and accessibility states live in `src/styles/global.css`.

## SEO

SEO defaults are configured in `src/site.config.ts` and rendered by `src/components/SEO.astro`.

Included:

- title and meta description
- canonical URL
- Open Graph and Twitter card metadata
- JSON-LD structured data
- sitemap via `@astrojs/sitemap`
- `public/robots.txt`
- semantic headings and alt text

Set `SITE_URL` for production so canonical and sitemap URLs are correct.

## Deploy To GitHub Pages

The workflow at `.github/workflows/deploy.yml` builds with `npm run build` and deploys `dist/`.

For a user or organisation site such as `username.github.io`:

- Set repository Pages source to GitHub Actions.
- Set the repository variable `SITE_URL` to `https://username.github.io`.
- Leave `BASE_PATH` unset or set it to `/`.

For a project site such as `username.github.io/repo-name`:

- Set repository Pages source to GitHub Actions.
- Set `SITE_URL` to `https://username.github.io`.
- Set `BASE_PATH` to `/repo-name`.

Astro uses `BASE_PATH` in `astro.config.mjs`.

## Add New Sections

Create a reusable component in `src/components/` when the section introduces a repeated pattern. Add copy to an MDX file when it should be editable. Add the section to `src/pages/index.astro` using semantic HTML and an appropriate heading level.

## Accessibility Notes

- Body text is at least 16px and key content is larger.
- Links and buttons have visible focus states.
- A skip link is available.
- The mobile menu is keyboard accessible and closes with Escape.
- FAQ items use native `details` and `summary`.
- Motion is disabled for users who prefer reduced motion.
- Avoid tiny text, hidden essential content, and disorienting animation.
