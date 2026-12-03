# CLAUDE.md — daylayown-landing-page

## What this is

Personal-professional site for [daylayown.org](https://daylayown.org) by Nicholas De Leon. It works as an ad for his expertise: a technology journalist and maker of fun things (mostly built with AI). One home page plus long-form essays under `/writing/<slug>/`. The speaking page was removed in November 2026 (Nicholas no longer advertises talks); it's in git history if ever needed.

## Hosting

- **GitHub repo**: https://github.com/daylayown/landing-page
- **Deployed via**: GitHub Pages from `main` branch, root `/`
- **Custom domain**: `daylayown.org` (configured via `CNAME` file in repo root)
- **Push to `main`** triggers an automatic GitHub Pages rebuild. Nothing is pushed without Nicholas's approval; preview locally first (`python3 -m http.server` from the repo root)
- **Analytics**: Google Analytics (`G-2V29BC0M8K`) inline in each page's `<head>`

## File structure

```
index.html                    — Home: hero, projects, reporting, essays, consulting callout, footer
styles.css                    — Shared stylesheet for every page (fonts load via @import here)
writing/<slug>/index.html     — Long-form essay pages, served at /writing/<slug>/
img/projects/<project>.webp   — One homepage screenshot per featured project (1440×900 capture, WebP)
me.jpg                        — Headshot (dusk portrait, Nov 2026; 1800×1200, EXIF stripped). Also the og:image
favicon.svg / .ico            — Navy saguaro on a cream rounded square (no sun, per Nicholas); .ico and apple-touch-icon.png are fallbacks rendered from the SVG
CNAME                         — GitHub Pages custom domain (daylayown.org)
cname.txt                     — Local copy of the CNAME value
_drafts/                      — Local design mockups (A/B/C directions). Underscore folders aren't published by GitHub Pages; not committed
```

> `index - Copy.html` is a stale backup from an earlier design iteration — safe to ignore or delete.

## Home page content

- **Hero**: name, the line "Technology journalist. Maker of fun things." (Nicholas wants this light and general: not "AI-powered newsrooms" or "the intersection of AI and journalism"), a short bio (factual CR employer mention), Email me / See the projects buttons.
- **Projects**, in this order (Nicholas's call): Tucson Daily Brief, The Raytrace, Local News 123, Deep Dugout, NicholasGPT, Griffey 30, Matchday Inference, Roadrunner, Remontoir. Each has one screenshot in a navy browser frame. TDB and The Raytrace are `.project.feature` (full-width screenshot, two text columns, a `.panel`); the rest are alternating rows.
  - TDB's panel is the live AI reporter (the site's calling card), followed by a "Some of our biggest stories" row of four `.story` cards linking to tucsondailybrief.com In Depth pieces.
  - The Raytrace's panel is "An AI editor in chief". Internally it's a one-week experiment (Nov 22–29, 2026; switched on by `data/.eic` in `video-game-publication`), but **the site must never call it temporary, a test or "this week"** (Nicholas's call). In it where Claude Opus 5.5 runs the editorial meeting, sends requests for comment itself after a 30-minute hold, runs a research desk, and the fact check holds failed stories. Source: Nicholas's write-up (`~/Downloads/raytrace-editor-in-chief.md`). **After Nov 29, ask Nicholas whether it stayed on** and update the panel (if it was switched off, the old model was: Opus as managing editor, drafting requests for comment that Nicholas sent himself; the fact check in shadow mode unless `data/.factcheck-enforce` exists).
  - NicholasGPT (Aug 2026, repo `~/claude-code-projects/nicholas-corpus`; numbers from its `reports/RESULTS-2026-08-20.md`) is a Qwen3 QLoRA style model trained on Nicholas's 2007–2017 articles (TechCrunch, The Daily, VICE Motherboard). Pitch it as a demonstration of technical skill and creativity: **don't mention its few runs as the Tucson Daily Brief newsletter's voice pass** (Nicholas's call), and don't describe it as a Claude model (Claude only de-styled the training pairs). It has no website, so its frame is a non-link `<div class="shot">` showing the corpus chart (`~/nicholasgpt-corpus-viz.png`, letterboxed onto a 1440×900 cream canvas) and there's no Visit link.
  - Griffey 30 (griffey30.com) is a SNES mod built with Claude Code; covered by the YouTuber SNESdrunk. Matchday Inference (matchdayinference.com) was a personalized World Cup 2026 zine that ran on OpenAI's GPT-5.5, so don't describe it as a Claude project.
  - Roadrunner (roadrunner.town) is a location-verified neighborhood board for the northern Tucson suburbs. It deliberately has no AI-written content, so don't describe it as an AI product.
  - Facts in project copy come from each project's repo (`~/claude-code-projects/tucson-daily-brief-site`, `video-game-publication`, `daily-brief-agent`, `deep-dugout`, `world-cup-project`, `roadrunner-local`, `remontoir`; `~/codex-projects/game-mods`) or its live site. Verify before changing numbers.
  - No "smaller projects" list (Crosswording The Situation, ESPN DTC FAQ, Reflex PS2 firmware were dropped on purpose).
- **Reporting**: six clips on a navy band. **Essays**: links to `writing/<slug>/`.
- **Consulting callout** (`.callout`, light cream card with a 2px navy outline): no heading, just a paragraph (Nicholas cut it; avoid lines like "What could AI do for you?"). Pitches his skill at finding novel uses for AI (avoid "building with AI", which Nicholas finds lame); consulting case by case, as long as it doesn't conflict with his ethical obligations as a journalist.

To refresh a screenshot: `chromium --headless=new --hide-scrollbars --window-size=1440,900 --virtual-time-budget=8000 --screenshot=out.png <url>`, then `magick out.png -quality 82 img/projects/<project>.webp`.

## Design system ("Big Sky")

Defined as CSS custom properties in `:root` (`styles.css`). The palette was sampled from an earlier headshot (blue sky, navy shirt, red collar) and is kept independent of the current photo.

- **Palette**:
  - `--sky: #6493bf` (no longer used anywhere; `--sky-low` only colors the outlet labels in the navy Reporting band), `--sky-low: #8db3d4`
  - `--navy: #1f2645` (text, buttons, screenshot frames, Reporting band), `--navy-soft: #3a4366`
  - `--cholla: #ebe9da` (page background), `--cholla-deep: #d9d6bf`, `--card: #f6f4ea`
  - `--collar: #b3343c` (accent: links, status lines, dates), `--collar-dark: #8f2229`
- **Typography** (Google Fonts): `'Bricolage Grotesque'` for headings, nav, buttons and labels; `'Newsreader'` for body text
- **Layout**: `--wide: 1180px` via `.wrap`; essays read at `--read: 42rem`
- **Hero** (redesigned Nov 2026 for the dusk headshot): plain cholla background, name in navy, bio in navy-soft. The photo is a crisp panel filling the right 50%, with no fade or mask; the text column is capped at `calc(50vw - 6rem)` so it never runs under the photo. The old blue-sky hero only made sense with the old blue-sky photo

### Motion & interaction
- One orchestrated moment: the hero copy rises in on load (disabled under `prefers-reduced-motion`)
- Screenshots and story cards lift slightly on hover; buttons change color

### Mobile
- Breakpoints at `900px` (everything stacks to one column; the hero photo moves below the text, full width) and `640px` (brand hidden in the hero top bar, tighter padding)

### Article pages
Shell: `<header class="page-top">` (cream top bar with a thin cholla-deep rule: brand + Projects / Essays / Contact) → `<article class="article">` → `<div class="container">` → `<header class="article-header">` (H1 + `<p class="article-meta">` date) → `<div class="article-body">` → a "More essays" `.back` link → the shared footer. `.article-body` styles `<p>`, `<strong>`, `<em>`, `<a>`, `<ul>`/`<ol>` and inline `<code>`. Paths are relative (`../../`).

## Rules

- Keep the shared design system consistent across `index.html` and every `writing/<slug>/index.html`; all load `styles.css`
- Preserve the Big Sky palette and the Bricolage Grotesque / Newsreader typography
- Don't break Google Analytics or Open Graph/Twitter meta tags
- Keep `CNAME` in place: removing it breaks the custom domain
- The footer has only the LinkedIn icon, as an inline SVG (X and Instagram were removed on purpose)
- No speaking or talks content; the home page's last section is the consulting callout
- Mobile behavior must still work at the 900px and 640px breakpoints
- No build tools: plain HTML/CSS only, edited directly
- New writing samples go at `writing/<slug>/index.html`. Use short, stable, human-readable slugs: no dates, no `-v2` suffixes, no random IDs. Add an entry to the "Essays" section on the home page
- **Nothing personal may be framed as Consumer Reports content.** Nicholas is a CR Senior Reporter, but his projects, essays and consulting are personal and can't be positioned as CR-backed: no CR branding, no citing CR's methodology, testing or coverage. A factual employer mention in the bio ("Senior Reporter at Consumer Reports") and CR bylines in the Reporting clips are fine
