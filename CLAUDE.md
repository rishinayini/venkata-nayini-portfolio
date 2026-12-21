# CLAUDE.md

Single-page personal portfolio for Venkata Nayini. Next.js 16 (App Router) + React 19 + Tailwind CSS v4 + `motion` for animation + `lucide-react` icons. Statically exported (`output: "export"` in [next.config.ts](next.config.ts)), so there is no server runtime, API routes, or server-only features.

## Commands

Package manager is **pnpm** (Node 22; versions pinned in [.mise.toml](.mise.toml)).

- `pnpm dev` — dev server
- `pnpm build` — static export build
- `pnpm start` — `next start` (note: with `output: "export"`, serve the exported `out/` directory instead)
- `pnpm format` — runs `oxfmt` (the formatter; there is no ESLint/Prettier)

There are no tests and no lint script. Type-check with `pnpm exec tsc --noEmit`.

## Structure

```
app/
  layout.tsx    Root layout: fonts, metadata, pre-hydration theme script
  page.tsx      The entire site (client component, ~445 lines)
  globals.css   All styling (~800 lines): theme tokens + component classes
public/images/  venkata-nayini.webp (portrait), penguinre.webp (project image)
```

`tsconfig.json` defines an `@/*` → `./*` alias (repo root, no `src/` directory); it is currently unused.

## Architecture notes

- **Everything lives in `app/page.tsx`** (`"use client"`). Content is inline JSX plus two data arrays at the top: `skills` and `experiences`. Social URLs are the `githubUrl` / `linkedinUrl` constants. Projects are hand-written `<motion.article>` blocks in the `#work` section, not data-driven. Sections: header/nav, hero, stack bar, `#work`, `#experience`, `#about`, footer (`#contact`).
- **Small local components**: `GithubMark`, `LinkedinMark` (inline SVGs, since lucide dropped brand icons), `SectionHeading`, `WindowBar` (fake editor title bar used for the "code editor" visual motif).
- **Design motif**: the site mimics an IDE — syntax-highlighted code snippets using `.text-keyword`, `.text-string`, `.text-property`, `.text-type`, `.text-number`, `.text-comment`, and `.line-number`. Reuse these when adding content.
- **Scroll reveal**: shared `reveal` object spread onto `motion.*` elements (`{...reveal}`). It uses `initial: false`, so content is visible without JS/animation state. Top progress bar uses `useScroll` + `useSpring`.

## Theming (dark/light)

- Dark is the default; light is enabled via `data-theme="light"` on `<html>`.
- [app/layout.tsx](app/layout.tsx) injects an inline `themeScript` in `<head>` that sets `data-theme` from `localStorage["theme"]` or `prefers-color-scheme` **before paint**; `<html>` has `suppressHydrationWarning` for this reason. Keep the script and the `"theme"` key in sync with `toggleTheme` in `page.tsx`.
- All colors are CSS variables defined in `globals.css` under `:root` (dark) and `:root[data-theme="light"]`. Add any new color to **both** blocks. Some are exposed to Tailwind through the `@theme` block (e.g. `bg-canvas`, `text-copy`, `border-line`); note the syntax-highlight utilities (`.text-property` etc.) are custom classes in `@layer utilities` and map to `--syntax-property` etc., which differ from the `@theme` tokens of the same name.

## Styling conventions

- Tailwind v4 (CSS-first config, `@import "tailwindcss"`, PostCSS plugin `@tailwindcss/postcss`; no `tailwind.config`).
- The pattern is: semantic component classes in `globals.css` (`.hero`, `.project-card`, `.experience-row`, `.button-primary`, …) for structure/theme-aware styling, with Tailwind utilities in JSX for small tweaks (`pl-5`, `size-4`, `flex`, `hidden md:flex`).
- Responsive breakpoints are plain media queries at the bottom of `globals.css` (800px, 560px) alongside Tailwind's `md:`/`sm:` utilities.
- Fonts: Inter (`--font-sans`) and JetBrains Mono (`--font-mono`) via `next/font/google`.
- `prefers-reduced-motion` is respected in CSS.

## Gotchas

- Images use `next/image` with `images.unoptimized: true` (required for static export).
- The résumé link points to `/files/venkata-nayini-resume.pdf`, but **`public/files/` does not exist** in the repo — the link 404s until the PDF is added.
- `allowedDevOrigins: ["**.figma.site"]` in the Next config exists for Figma-hosted dev previews.
- Personal details (email, school, GPA, dates) are hardcoded in `page.tsx`; update them there.
- The `key="visual"` / `key="content"` props on non-list children in `page.tsx` are unnecessary but harmless.
