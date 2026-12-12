# CLAUDE.md

Repo orientation. My global CLAUDE.md holds my general coding rules; the
working style below is repeated here so tools without it (cloud sessions,
other agents) follow it too.

## What this is

`zoltansimon.me`, a **static Astro 7 blog** (MDX posts). No backend, no SSR
adapter; `astro build` emits a static `dist/`. Styling is **PicoCSS (classless,
via CDN)** plus a small brand theme layer.

## Toolchain

npm (`package-lock.json`), Node version in `.nvmrc` (current LTS major).

```bash
npm install          # sharp builds automatically for image optimization
npm run dev          # astro dev --host  -> http://localhost:4321
npm run build        # static build into dist/
npm run preview      # serve the built dist/ locally
```

## Where things live

- `src/posts/*.mdx`: posts (the `posts` content collection).
- `src/content.config.ts`: post schema (`title`, `thumbnail`, `date`, `excerpt?`, `draft?`).
- `src/pages/`: `index.astro` (home card grid), `blog/[slug].astro` (post
  page), `me.astro`, `404.astro`, `rss.xml.js`, `robots.txt.ts`, `llms.txt.ts`.
- `src/layouts/Root.astro`: base HTML, **global theme CSS**, brand palette,
  analytics beacon. Most theming lives here.
- `src/layouts/Layout.astro`: header bar + `Header` + `SocialFooter`.
- `src/components/`: `Header`, `ThemeToggle`, `SEOHead`, `SocialFooter`;
  `mdx/{Figure,BlockQuote}` are mapped into MDX in `blog/[slug].astro`.
- `public/`: static assets served as-is (`favicon.ico`, `zx81.ttf`).

## Adding a post

`src/posts/<slug>.mdx`; the filename is the URL slug (`/blog/<slug>`).

```yaml
---
title: "Post title"
date: "2026-01-01T00:00:00.000Z"
excerpt: "One-line summary (optional)."
thumbnail: "./assets/<slug>/card.png"   # or card.jpg; co-located under src/posts/assets/<slug>/
draft: true                             # optional: shown in dev, excluded from build
---
```

Thumbnails must be PNG or JPG, never webp or SVG: the card file is used as-is
for `og:image`, and LinkedIn link previews don't support webp or SVG. Images
inside posts are optimized to webp at build time.

### Publishing checklist

1. Remove `draft: true` (`npm run drafts` lists what's still a draft).
2. Card thumbnail is PNG or JPG.
3. `npm run build` passes.
4. Merge to `main`; Netlify deploys it.

## Theme system (read before touching colors)

Brand palette: `--brand-*` vars in `Root.astro`'s `:root`. Accent is Pico's
`--pico-primary` = laser `#FF3B14`. The header flips per theme via
`--header-bg` / `--header-fg`. `ThemeToggle` sets `data-theme` on `<html>` and
persists it in `localStorage`.

Gotchas:

1. **Light-mode accent must beat Pico's specificity.** Pico sets
   `--pico-primary` under `:root:not([data-theme="dark"])`, which outranks a
   plain `:root`. Override light-mode Pico vars in that same selector.
2. **Inside `<a>`, Pico reassigns `--pico-color` to the accent.** Text inside
   a link (e.g. the homepage cards, where the whole tile is an `<a>`) needs an
   explicit color, or it turns laser-red.
3. **Astro scoped `<style>` can't target `[data-theme="dark"]`.** The
   attribute is on `<html>`, outside the component, so scoping breaks the
   selector. Put theme-dependent overrides in `Root.astro`'s `<style is:global>`.

## Hosting & deploy

- **Netlify serves production.** Push to `main` → Netlify builds
  (`npm run build`, configured in the Netlify dashboard, not in the repo).
- The Cloudflare Web Analytics beacon in `Root.astro` is only injected on
  production builds (`import.meta.env.PROD`).

## Working style

- **Commits:** one-line message, no body. Start with the kind of change
  (`Added` / `Updated` / `Fixed` / `Removed` / `Renamed` / `Refactored`) and
  say what changed, e.g. `Added RSS category tags`. Author under the owner's
  name alone: no `Co-Authored-By`, `Claude-Session` or "Generated with Claude
  Code" lines in commits or PR bodies.
- **Branches:** `<prefix>/<short-kebab-description>`, no AI-tool prefixes
  (rename an auto-assigned `claude/...` branch where possible). Prefixes:
  `post/` new post · `edit/` edits to existing content · `feat/` · `fix/` ·
  `style/` theme/CSS · `refactor/` · `docs/` · `chore/` deps/tooling.
- **Comments:** sparingly. Orienting header comments, and one-liners only for
  the non-obvious. No comments restating the code.
