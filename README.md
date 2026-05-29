# Handoff: jedstaufer.com — Personal PM Portfolio (redesign)

## Overview
This is the redesign of **jedstaufer.com**, the personal website of Jed Staufer, a Staff Product Manager. It is a single-page, dark, terminal-flavored portfolio that introduces Jed, explains how he works with agentic AI, lists his capabilities, and showcases a small set of side-project builds. The goal of the move is to retire the previous v0-generated site and own the site in a real codebase managed with Claude Code.

**Notable requirements baked into the design:**
- **No authentication / no "Sign In".** The previous site had a sign-in affordance; it has been removed entirely. The site is fully public, no login.
- **LinkedIn is the only external link.** There is intentionally NO GitHub link anywhere on the page. Professional experience is NOT regurgitated as a work-history list — instead the About section ends with a single link out to LinkedIn (`https://www.linkedin.com/in/jed-staufer/`).
- **Project screenshots are user-supplied.** Each project card has an image area meant to hold a real screenshot of the build (see "Assets" below).

## About the Design Files
The files in this bundle are **design references created in HTML** — a working prototype showing the intended look, layout, and behavior. They are **not** meant to be treated as a black box to deploy blindly.

Your task: **recreate this design in a real, deployable codebase using Claude Code.** Two equally valid paths depending on Jed's preference:

1. **Static-site path (simplest, recommended for a personal portfolio).** This design is essentially already production-quality static HTML/CSS with a tiny bit of JS. You can clean it up (see "Productionizing" below), drop it into a static host, and ship. No framework required.
2. **Framework path.** If Jed wants a component-based codebase he can grow (e.g. add a blog later), rebuild the markup in **Next.js (App Router) + plain CSS or CSS Modules**, or Astro, preserving the exact design tokens and layout described below. Astro is an especially good fit — it outputs a static site but gives component structure.

Either way, the design tokens, layout, copy, and interactions documented here are the source of truth.

## Fidelity
**High-fidelity.** Final colors, typography, spacing, and interactions. Recreate pixel-faithfully. Exact values are in "Design Tokens" below.

## Productionizing (important — do this regardless of path)
The prototype includes two things that exist for the design tool and must be handled before shipping:

1. **Tweaks panel — REMOVE it.** Everything from `<div id="tweaks-root"></div>` down (the React + Babel `<script>` tags and the `tweaks-panel.jsx` file) is an authoring-time control panel. It is NOT part of the website. Delete it. When you remove it, hard-code the chosen values into `:root`:
   - `--accent: #6f8bff;` (default indigo)
   - `data-bg="grid"` on `<html>` (grid background texture)
   - `data-glow="on"` on `<html>` (accent glow blob enabled)
   After removal you can also delete the now-unused `react`, `react-dom`, `@babel/standalone` script tags and `tweaks-panel.jsx`.

2. **Image slots — the screenshots do NOT persist for visitors.** `image-slot.js` is a drag-and-drop placeholder that stores dropped images in the *browser's* localStorage. That's great for authoring but means real visitors see empty placeholders. For production, **replace each `<image-slot>` with a normal `<img>`** pointing at a real screenshot committed to the repo:
   ```html
   <!-- replace -->
   <image-slot id="proj-openclaw" fit="cover" placeholder="..."></image-slot>
   <!-- with -->
   <img class="pshot-img" src="/images/openclaw.png" alt="OpenClaw Personal Assistant screenshot" />
   ```
   Style `.pshot-img { width:100%; height:100%; object-fit:cover; display:block; }`. Then `image-slot.js` can be deleted.

After steps 1 and 2 the site is pure HTML/CSS with zero JS dependencies except the optional cursor-blink animation (which is pure CSS) — trivial to host anywhere.

## Screens / Views
Single page, sticky top nav, vertical scroll. Max content width **1100px**, centered, with responsive side padding `clamp(20px, 5vw, 72px)`. Sections in order:

### 0. Global chrome
- **Background:** fixed full-viewport dark base. A subtle **grid texture** overlay (`linear-gradient` lines, `56px` cells, masked to fade out toward the bottom). A blurred **indigo glow blob** anchored top-center behind the hero.
- **Sticky header (64px tall):** translucent, `backdrop-filter: blur(12px)`, 1px bottom border.
  - Left: brand wordmark `JED STAUFER` in mono + a blinking indigo block cursor (CSS `blink` animation, 1.1s steps).
  - Right: nav links in mono 13px, muted, each prefixed with an indigo two-digit number: `01 About · 02 Operate · 03 Capabilities · 04 Projects · 05 Contact`. Hover → text brightens. Nav links hide below 720px (no hamburger in this version — acceptable for a one-pager; add one if desired).

### 1. Hero
- **Layout:** 2-column grid `1.15fr / 0.85fr`, gap `clamp(32px,5vw,64px)`, vertically centered. Collapses to 1 column below 860px. Top padding `clamp(56px,9vw,110px)`.
- **Left column:**
  - Eyebrow (mono 13px, indigo): a green status dot with a soft ring + text `open to building · staff product manager`.
  - **H1** (Space Grotesk 600, `clamp(38px,6.2vw,70px)`, line-height 1.02, letter-spacing -0.025em): line 1 "AI-native product manager." line 2 (indigo) "I ship with agentic AI."
  - Lede (mono 14px, muted): `Staff Product Manager · ` **Lover of complex problems** ` · Lifelong builder`.
  - CTA row: primary button **View projects** (indigo fill, dark text, down-arrow icon, anchors to `#projects`) + ghost button **LinkedIn** (LinkedIn glyph, opens profile in new tab).
- **Right column — fake terminal:** rounded card, `--bg-2` fill, 1px border, big soft drop shadow.
  - Title bar (`--bg-3`): three grey dots + label `jed@staufer — zsh`.
  - Body (mono 13px, line-height 1.95): green `$` prompts, the commands `whoami`, `cat workflow.txt`, `status`, with muted/indigo output lines and a blinking block cursor on the last line. Content:
    - `$ whoami` → `jed staufer — staff pm, 15 yrs in b2b saas`
    - `$ cat workflow.txt` → (indigo) `discovery · codebases · prds · jira · ship`
    - `$ status` → `building. always.` + blink

### 2. About (`#about`)
- Section label `01 / ABOUT` (mono, faint, with a trailing hairline rule).
- 2-column grid `1fr / 1fr`, collapses below 760px.
- **Left (body copy)**, muted text, `max-width: 52ch`, with `<strong>` highlights brightened to full white:
  - P1: "I'm a self-motivated change agent with **15 years of product management experience** in B2B SaaS. I work on a Builder Team where agentic AI is embedded across my entire workflow — it's not a side experiment, it's how I operate day-to-day."
  - P2: "Most recently I've been partnering on AI-powered suggestions, bringing ML-driven recommendations to workflows that historically required heavy manual effort. I'm a data-driven problem solver who thrives on accelerating innovation, driving usage growth, and delivering real business outcomes."
  - P3: "I'm the person the org turns to when a space is ambiguous, complex, or high stakes — strengthening stakeholder trust while iteratively delivering products that users love."
  - Then a LinkedIn link row (indigo, underlined, LinkedIn glyph): "The full work history lives on LinkedIn →" → `https://www.linkedin.com/in/jed-staufer/`, new tab.
  - **Note:** Do NOT mention any specific employer by name anywhere on the page. (Removed per Jed's request.)
- **Right (facts panel):** bordered rounded card, rows separated by hairlines, each row `key` (faint, left) / `value` (right), mono 13px:
  - `experience` → `15 years · product`
  - `focus` → `AI-native B2B SaaS`
  - `based` → `Boulder County, CO`
  - `superpower` → `ambiguous & complex spaces`

### 3. How I Operate (`#operate`)
- Label `02 / HOW I OPERATE`.
- H2: "Agentic AI runs across my entire workflow." (max-width 24ch)
- A single bordered rounded container split into **5 equal columns** (hairline dividers between). Below 900px → 2 columns; below 540px → 1 column. Each cell: indigo two-digit number, bold 16px title, muted 13.5px description:
  1. **Discovery** — "Run research and synthesis with AI in the loop, not after the fact."
  2. **Codebases** — "Explore unfamiliar code to ground decisions in what's actually there."
  3. **PRDs** — "Draft specs fast, then sharpen the thinking that matters."
  4. **Jira** — "Write feature requirements directly into the backlog."
  5. **Ship** — "Build product alongside engineering, all the way out the door."

### 4. Capabilities (`#capabilities`)
- Label `03 / CAPABILITIES`.
- 2-column grid of four blocks (1 column below 720px), gap `32px 56px`. Each block: uppercase mono micro-heading (faint) + a wrap of **chips**.
- **Chip style:** mono 12.5px, muted text, 1px hairline border, `7px` radius, translucent fill, `7px 12px` padding. Hover → border turns indigo, text brightens. A **`.hot` variant** (indigo text, indigo-tinted border + fill) marks the lead chip in three of the blocks.
- Blocks & contents:
  - **Areas of Expertise:** `AI-Native Product Management` *(hot)*, B2B SaaS, Strategy, Roadmap, Accelerating Innovation, Hiring, Team Development
  - **Technical Proficiencies:** `Agentic AI — Claude, ChatGPT` *(hot)*, AI / ML, AWS, API, SQL, Python, Kafka, Redshift, MongoDB, Flink, Hadoop, React Native, OAuth
  - **Favorite Tools:** `Claude` *(hot)*, Digital Whiteboards, Usage Analytics, Slack, Jira, Figma, Confluence, Google Drive, Salesforce
  - **Industries:** Enterprise Software, Retail Media, AdTech, FinTech, Hospitality

### 5. Projects (`#projects`)
- Label `04 / PROJECTS`.
- H2: "Side builds — sharpening AI product instincts." (force `text-wrap: nowrap` so "ship"/last word never wraps awkwardly — actually the heading must not wrap "instincts." onto a lonely line; keep `white-space: nowrap` on wide screens, allow wrap on mobile).
- Intro (muted): "Small things, built for real. Each one is a place to learn fast and ship."
- **Project cards:** bordered rounded cards, 2-column `1fr/1fr` (body + screenshot). The cards **alternate** image side — odd cards image on the right, even cards image on the left (`:nth-child(even) .pshot { order:-1 }`). Collapse to 1 column below 820px (image always below body on mobile).
  - **Body half:** mono project tag (`P-01`, indigo), H3 title (Space Grotesk 600, `clamp(22px,2.6vw,28px)`), muted description (max-width 44ch), then a tech-stack chip row pinned to the bottom (`margin-top:auto`).
  - **Screenshot half:** dark area, `min-height: 320px`, currently an `<image-slot>` (replace with real `<img>` for prod — see Productionizing).
- **Order & content (OpenClaw is FIRST):**
  - **P-01 — OpenClaw Personal Assistant.** "A versatile AI assistant for research and local discovery. Runs daily stock searches, surfaces affordable things to do across Boulder County, and handles personal research through conversational interface." Stack chips: **AWS, OpenClaw, Telegram**.
  - **P-02 — Investment Lot Tracker.** "A web app for tracking tax lot-based investment strategies. Track individual lots, monitor performance, and manage strategy with real-time market data." Stack chips: **Next.js, Supabase, Financial APIs**.

### 6. Contact (`#contact`)
- Label `05 / CONTACT`, centered block.
- H2 (large, `clamp(30px,5vw,52px)`, max-width 16ch): "Let's build something worth shipping."
- Sub (mono, muted): "// always up for a conversation about product, AI, and complex problems"
- Single primary button **Connect on LinkedIn** (LinkedIn glyph) → profile, new tab.

### 7. Footer
- 1px top border. Mono 12px, faint, space-between: left `© 2026 JED STAUFER`, right `// built with agentic AI`.

## Interactions & Behavior
- **Smooth scroll** (`html { scroll-behavior: smooth }`) for all in-page anchor nav.
- **Blinking cursors:** CSS `@keyframes blink { 50% { opacity:0 } }`, 1.1s `steps(1)` — used on the brand wordmark and the terminal's last line.
- **Button hovers:** primary button gains an indigo box-shadow glow + 1px lift; ghost button gains indigo border + faint indigo fill.
- **Chip hovers:** border → indigo, text → brighter.
- **Nav link hovers:** muted → full text color.
- **External links** (LinkedIn) open in a new tab (`target="_blank" rel="noopener"`).
- No data fetching, no forms, no loading/error states. Fully static.

## Responsive Behavior
- Hero grid 2→1 col @ 860px.
- About grid 2→1 col @ 760px.
- Operate strip 5→2 col @ 900px, →1 col @ 540px.
- Capabilities 2→1 col @ 720px.
- Project cards 2→1 col @ 820px (image moves below body; alternating order disabled).
- Nav links hidden @ 720px (consider adding a mobile menu).
- Fluid type/spacing via `clamp()` throughout.

## State Management
None. The production site is static. (The only stateful pieces — Tweaks panel and image-slot localStorage — are authoring tools that get removed for production.)

## Design Tokens
Colors are authored in **OKLCH** on a cool (hue ≈ 262) dark base. Approximate hex equivalents in parentheses for convenience.

| Token | Value | Use |
|---|---|---|
| `--bg` | `oklch(0.145 0.012 262)` (~`#10121a`) | page background |
| `--bg-2` | `oklch(0.185 0.013 262)` (~`#171a24`) | cards / terminal |
| `--bg-3` | `oklch(0.225 0.014 262)` (~`#1f222e`) | raised surfaces (title bar, stack chips) |
| `--border` | `oklch(0.31 0.014 262)` | standard borders |
| `--border-soft` | `oklch(0.26 0.012 262)` | hairline dividers |
| `--text` | `oklch(0.95 0.004 262)` (~`#f0f1f4`) | primary text |
| `--muted` | `oklch(0.70 0.012 262)` (~`#a3a7b3`) | body / secondary |
| `--faint` | `oklch(0.55 0.012 262)` (~`#777c89`) | labels / metadata |
| `--accent` | `#6f8bff` | indigo accent (links, highlights, glow) |
| green status/prompt | `oklch(0.78 0.16 150)` | terminal prompt + status dot |

**Type:**
- Display/body: **Space Grotesk** (400/500/600/700), via Google Fonts.
- Mono/UI chrome: **JetBrains Mono** (400/500/600), via Google Fonts.
- Base body 17px / line-height 1.6. H1 `clamp(38px,6.2vw,70px)` / 600 / -0.025em. H2 `clamp(26px,3.4vw,38px)` / 600 / -0.02em.

**Spacing / radius / misc:**
- Content max-width `1100px`; side padding `clamp(20px,5vw,72px)`.
- Section vertical padding `clamp(56px,8vw,104px)`.
- Radii: chips `7px`, buttons `9px`, panels/cards `13px`, project cards `16px`.
- Borders: `1px` hairlines throughout.
- Grid bg cell `56px`; dot bg cell `30px` (alt option).
- Big card shadow: `0 30px 70px -30px rgba(0,0,0,0.7)`.

## Assets
- **Fonts:** Google Fonts (Space Grotesk, JetBrains Mono) — already linked in the HTML. For production you may self-host for performance/privacy.
- **Icons:** inline SVGs only (down-arrow on the CTA, LinkedIn glyph). No icon library needed.
- **Project screenshots — REQUIRED, not yet supplied.** Two screenshots needed, committed into the repo (e.g. `/public/images/`):
  - `openclaw.png` — OpenClaw Personal Assistant
  - `lot-tracker.png` — Investment Lot Tracker
  Recommended ~3:2 landscape, ≥ 1000px wide. Until real images exist, a solid `--bg-2` placeholder is fine. (Jed has these; ask him for them.)
- **Favicon / OG image:** not in this design — add a simple favicon and an Open Graph image for link previews before launch.

## Files
- `Jed Staufer.html` — the complete hi-fi design (open in a browser to see it live). This is your primary reference.
- `image-slot.js` — the authoring-time drag-drop image placeholder web component. **For reference only; remove for production** (replace `<image-slot>` with `<img>`).
- (The Tweaks panel and its `tweaks-panel.jsx` are intentionally NOT included — they are authoring tooling and play no part in the site.)

## Suggested Claude Code first steps
1. Decide path: **static** (copy HTML, do the two Productionizing edits, host on Vercel/Netlify/Cloudflare Pages/GitHub Pages) or **Astro/Next.js** rebuild using the tokens above.
2. Strip the Tweaks panel; hard-code `--accent`, `data-bg="grid"`, `data-glow="on"`.
3. Swap `<image-slot>`s for real `<img>`s once screenshots are provided.
4. Add favicon + Open Graph meta + `<title>`/`<meta name="description">`.
5. Point the `jedstaufer.com` domain at the new host; retire the v0 deployment.
```
