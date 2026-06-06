# AI Coding Assistant Guide

This project is a static Astro site for a young onset dementia specialist. Keep the experience calm, clear, accessible, and easy to edit.

## Architecture

- `src/pages/index.astro` composes the one-page site.
- `src/components/` contains reusable Astro components.
- `src/content/*.mdx` stores editable copy.
- `src/site.config.ts` stores business constants, links, and SEO defaults.
- `src/styles/tokens.css` contains design tokens.
- `src/styles/global.css` contains layout, responsive, and component styling.
- `src/scripts/animations.ts` contains the central animation utility.

## Component Conventions

- Prefer semantic HTML first: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
- Keep components small and explicit.
- Use props for repeated UI patterns.
- Do not introduce a frontend framework unless a real interactive requirement needs it.

## Styling Conventions

- Use the existing tokens before adding new colours.
- Keep the palette warm ivory, muted sage, charcoal/navy, and soft blue.
- Preserve comfortable spacing and readable text.
- Avoid visual clutter, low contrast, tiny controls, decorative motion, and complex interaction.

## Content Editing

- Put user-editable copy in MDX where practical.
- Keep placeholder details easy to find.
- Do not hard-code business contact details in many places. Use `src/site.config.ts`.

## SEO Rules

- Preserve one clear `h1`.
- Keep section headings semantic and descriptive.
- Update alt text when images change.
- Keep metadata in `SEO.astro` and defaults in `site.config.ts`.
- Do not remove sitemap, canonical, Open Graph, Twitter card, or JSON-LD support.

## Accessibility Rules

- Maintain visible focus states.
- Keep tap targets around 44px or larger.
- Keep body text at 16px minimum.
- Use native controls where possible.
- FAQ accordions should remain keyboard accessible.
- Honour `prefers-reduced-motion`.

## Animation Rules

- Use GSAP only through `src/scripts/animations.ts`.
- Keep animation subtle and nonessential.
- Do not animate key text in a way that delays reading.
- Do not add parallax.

## What Not To Do

- Do not add heavy dependencies for simple layout or basic interactions.
- Do not hide essential information behind complex interactions.
- Do not replace real/generated imagery with abstract hero graphics for the main subject.
- Do not remove accessibility or SEO features to make styling easier.

## Safe New Section Workflow

1. Add editable content to MDX if the user may change it later.
2. Add or reuse an Astro component.
3. Place the section in `index.astro` with a stable `id` if it is navigable.
4. Add responsive CSS.
5. Run `npm run build`.
6. Visually check desktop and mobile.
