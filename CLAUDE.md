# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager is `pnpm`.

```sh
pnpm dev          # start dev server at localhost:4321
pnpm build        # build to ./dist/
pnpm preview      # preview the production build locally
pnpm astro check  # TypeScript type-check all .astro files
```

### Dev server (background mode)

```sh
astro dev --background   # start in background
astro dev status         # check status
astro dev logs           # view logs
astro dev stop           # stop server
```

## Architecture

This is an Astro 7 project using the "basics" starter template. TypeScript is configured in strict mode (`tsconfig.json` extends `astro/tsconfigs/strict`).

**Request flow:** `src/pages/*.astro` → imports `src/layouts/Layout.astro` (base HTML shell with `<slot />`) → slots in `src/components/*.astro`.

**Key conventions:**
- Pages live in `src/pages/` and map 1-to-1 to routes (file-based routing).
- `src/layouts/Layout.astro` is the base HTML wrapper; all pages use it.
- Component styles are scoped by default (written inside `<style>` in the `.astro` file).
- Static assets served as-is go in `public/`; imported assets (SVGs, images) go in `src/assets/`.

No framework integrations (React/Vue/Svelte), Tailwind, or content collections are configured yet — add them via `pnpm astro add <integration>`.

## Documentation

Full documentation: https://docs.astro.build

Consult these guides before working on related tasks:

- [Adding pages, dynamic routes, or middleware](https://docs.astro.build/en/guides/routing/)
- [Working with Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Using React, Vue, Svelte, or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Adding or managing content](https://docs.astro.build/en/guides/content-collections/)
- [Adding styles or using Tailwind](https://docs.astro.build/en/guides/styling/)
- [Supporting multiple languages](https://docs.astro.build/en/guides/internationalization/)
