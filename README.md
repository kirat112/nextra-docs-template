# Nextra Docs Template

A minimal, production-ready documentation template built with Nextra and Next.js. This repository is a great starting point for docs sites, knowledge bases, or marketing docs that need fast iteration and a static-friendly output.

Live demo: https://nextra-docs-template.vercel.app

## What this project contains (crisp)
- Next.js app scaffolded for documentation
- Nextra as the docs framework and `nextra-theme-docs` for a docs-ready theme
- Example pages in the `pages/` directory (MDX / MD files) and a simple theme configuration
- TypeScript-ready devDependencies for safer edits

## Exact versions used in this repo
These are the dependency versions currently pinned in `package.json`:

- next: 13.0.6
- nextra: 2.2.14
- nextra-theme-docs: 2.2.14
- react: ^18.2.0
- react-dom: ^18.2.0
- typescript: ^4.9.3 (dev)
- @types/node: 18.11.10 (dev)

If you want to reproduce the exact node_modules state, use the included `pnpm-lock.yaml` and install with `pnpm`.

## Install (npm and pnpm)
You used `npm` earlier and that works; two recommended options are below.

Option A — install with npm (quick):

```bash
npm install
```

To run the site locally:

```bash
npm run dev
# open http://localhost:3000
```

Option B — use pnpm (reproducible, uses lockfile in the repo):

1. Install pnpm globally if you don't have it:

```bash
npm i -g pnpm
```

2. Install using pnpm (this will respect `pnpm-lock.yaml` exactly):

```bash
pnpm install
pnpm dev
```

Notes:
- If you see peer-dependency conflicts with `npm install`, pinning `nextra` and `nextra-theme-docs` to `2.2.14` (as this repo does) or installing with `--legacy-peer-deps` are common workarounds. Using `pnpm` with the lockfile is the most reproducible.

## Where the content lives (what to edit)
- pages/ (MDX/MD files): top-level documentation pages. Files like `pages/index.mdx`, `pages/about.mdx`, and the `_meta.json` control the site structure.
- components/: React components and CSS modules used by the theme or example pages.
- theme.config.tsx: The Nextra theme configuration (site title, nav, sidebar settings, footer, analytics, etc.). Edit this to change global site behavior.
- public/ or .github/: Static assets such as images or screenshots used in the README or templates.

Common edits to customize the site:
- Add or modify Markdown/MDX files inside `pages/` to change content.
- Adjust `theme.config.tsx` for navigation, sidebar organization, and theme options.
- Add components to `components/` and import them into MDX pages when you need custom UI.

## Scaling and production notes
- Static export vs server: Nextra + Next supports both static builds and server rendering. For documentation, prefer static export (`next build && next export`) or deploying to Vercel for automatic static optimizations.
- Content structure: keep docs split into logical folders inside `pages/` and use `_meta.json` to control sidebar ordering for large docs sets.
- Performance: enable image optimization, lazy-load heavy components, and prefer static markdown content to avoid runtime overhead.
- CI / Preview: set up a simple GitHub Actions workflow to run `pnpm install` and `pnpm build` on PRs to validate changes and generate previews (Vercel can also auto-preview).
- Versioned docs: for public projects, consider a top-level `versions/` folder or branch-based builds. You can generate multiple deployments for different versions and add a version switcher in `theme.config.tsx`.

## Troubleshooting common issues
- Named-export or ESM/CommonJS errors: these often come from mismatched major versions between Next and Nextra. If you see errors like "Named export 'existsSync' not found", ensure `next` and `nextra` versions are compatible (this template pins `next@13.0.6` with `nextra@2.2.14`).
- Peer-dependency conflicts when running `npm install`: try `pnpm install` (preferred) or `npm install --legacy-peer-deps` as a last resort.
- If the dev server complains about `pnpm` not being found, either install `pnpm` or use `npm install` as shown above.

## Quick maintenance commands

```bash
# install deps (npm)
npm install

# start dev server
npm run dev

# build for production
npm run build
npm start
```

## Where to go next
- Edit `pages/index.mdx` to change the homepage content.
- Modify `theme.config.tsx` to change site-wide navigation and theme options.
- Add new docs under `pages/your-section/*.mdx` and update `_meta.json` to control the sidebar.

If you'd like, I can:
- add a short GitHub Actions workflow for CI checks and preview builds,
- add instructions and scripts for exporting a static site,
- or help migrate this template to Next 14 / latest Nextra and update breaking changes.

---

License: MIT

