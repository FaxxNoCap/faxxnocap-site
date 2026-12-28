---
name: motionsites
description: Build award-level, cinematic websites with MotionSites techniques — 32 design directions, 58 scroll and motion recipes, a screenshot-and-fix QA loop, and a single-signature-technique rule so pages look directed instead of generic. Use when the user asks to build, redesign, or prompt a landing page, hero, or portfolio with strong film-grade motion, and for adapting a finished design rather than starting from a blank canvas.
license: MIT
---

# Motionsites

Build a page that reads as a finished piece of direction, not a template with effects bolted on. MotionSites' approach: choose one real design, make it specific to the business, build it, then screenshot it and fix what looks off.

This skill is the open-licensed portion (MIT) of the Motionsites-AI skill. Bundled example prompts and media are excluded; use the user's own images and video.

## When to use

- Building a marketing page, hero, portfolio, or landing page where motion is part of the design.
- Adapting a reference design to a new business, copy, or brand.
- Writing a build prompt for a tool that won't accept code (Lovable, Bolt, v0, Cursor, Manus, AI Studio, Kimi).
- Auditing a page for motion discipline — too many effects competing in one viewport.

Do not use this skill for: plain static content pages with no visual identity, or sites where accessibility-first restraint (no motion) is a hard requirement. If motion is optional, ask.

## Operating rules

1. **One signature technique per page.** Pick the single effect that carries the concept. Support it with two to four quiet techniques. Never stack five effects in one viewport.
2. **Cap heavy techniques at one.** Scroll-linked video, real 3D, and full-page animation are heavy — one per page, not two.
3. **Motion must have a reason.** Each movement should answer: what does this draw the eye to, or what does it communicate? If it only decorates, cut it.
4. **Specific beats generic.** The design must reference the actual business, product, audience, and location or use case. A placeholder look is a failure, not a starting point.
5. **Reduced motion is a requirement, not an option.** Every animation needs a `prefers-reduced-motion` fallback that still delivers the content and hierarchy.
6. **Mobile first in the build, not as a retrofit.** Check the layout at ~390px before calling it done.
7. **Verify by screenshot, not by code review.** Render it, look at it, fix what is wrong. Code that reads well can still look wrong.

## Workflow

### 1. Read the brief

Extract: audience, single goal (conversion, trust, portfolio, launch), the one thing that must be memorable, brand colors/type if known, and whether the user wants code or a prompt for another tool.

If the brief is too vague to choose a design, ask the minimum needed — usually one question about what the page is for and who sees it. Do not guess the business category; generic is the main failure mode.

### 2. Choose a design

Match design to intent, not to how impressive it looks:

| Intent | Design family |
|---|---|
| Product launch, strong hero | Full-bleed media with restrained type, slow zoom or parallax |
| Portfolio / agency work | Grid or layered composition, cursor or hover interaction as the signature |
| Service / local business | Walk-in framing: visitor enters a space, scroll moves them through it |
| Story / brand film | Scroll-driven sequence, one long arc |
| E-commerce / offer | Clear product focus, motion that explains the offer rather than decorating it |

Take the closest match from the design library and adapt it. Do not combine two competing design languages.

### 3. Adapt to the real business

Replace every placeholder with specific content: real product name, real proof (numbers, quotes, clients), real imagery direction. Keep the design's structure; change its content until it could only be this business.

### 4. Build

- Output: one standalone HTML file when the user wants something runnable now; React/Next/Vite components when they have a project and want it maintained.
- Prefer CSS animation and transitions for anything under ~400ms and non-scroll-linked.
- Use a library only when the effect genuinely needs it (scroll-linked rendering, 3D, animation sequencing). Choose open-source options and note the license.
- Load fonts and media from reliable sources or bundle them; do not depend on a hotlinked third-party host for production.
- Keep the motion code separate from layout so timing can be tuned without breaking structure.

### 5. Apply the taste rules

Concrete starting ranges — tune to the design, don't treat as law:

- **Type size:** hero headline large enough to read as a headline at arm's length; body no smaller than 16px, ideally 17–18px for reading.
- **Whitespace:** let one element breathe per section. If everything is close, nothing stands out.
- **Palette:** one dominant, one accent, neutrals for the rest. Avoid more than three saturated hues.
- **Timing:** entrances 300–600ms with ease-out; scroll-linked moves slower and continuous; avoid looping animation that competes with reading.
- **Easing:** ease-out for entrances, ease-in-out for ambient moves, linear only for continuous scroll-linked progress.
- **Messaging:** one idea per viewport. If a section has two competing claims, split it.

### 6. Screenshot and fix

1. Render the page (Playwright/Chromium or equivalent headless browser).
2. Capture desktop and mobile widths.
3. Check: hierarchy at a glance, text legibility, contrast, broken media, layout overflow, animation timing on load, reduced-motion behavior.
4. Fix the highest-impact issue first, re-screenshot, repeat until clean.
5. Record what you changed if the user will iterate further.

If no browser is available, produce the site plus a short list of what must be checked visually, and say so plainly rather than claiming it looks right.

### 7. Prompt mode

If the user needs a prompt for another tool: write one self-contained brief — goal, audience, design direction, structure section by section, visual style, motion behavior with timing, responsive rules, and the reduced-motion requirement. Include the specific content, not placeholders. Keep it in one message the tool can act on.

## Motion recipes

When the brief needs a specific effect, pick from these categories and use the recipe's code shape rather than inventing one:

- **Looping background video** — muted, autoplay, playsinline, poster fallback, pause when off-screen.
- **Glass / blur surfaces** — backdrop-filter with a solid fallback; keep text contrast high over blur.
- **Animated headlines** — line or word reveal on load, once; avoid looping text animation.
- **Scroll-linked video** — scrub to scroll position with a fallback when the browser cannot scrub; respect reduced motion.
- **Real 3D / WebGL** — one focal object, slow movement, graceful fallback if WebGL is unavailable.
- **Parallax and layered depth** — small translation, no more than a few percent; layered depth reads better than large shifts.
- **Cursor and hover interaction** — subtle, optional, and not the only way to reach anything.
- **Horizontal scroll sections** — keep them navigable by keyboard and accessible on touch.

Each recipe needs: reduced-motion path, mobile behavior, and a note on performance cost. Prefer CSS over JS where it achieves the same result.

## Reduced motion

- Wrap non-essential animation in `prefers-reduced-motion: reduce`.
- Keep essential content, transitions that communicate state, and readability intact.
- For scroll-linked effects, fall back to a static or simple fade rather than disabling the page.
- Test the reduced-motion path explicitly; it is a real user state, not an edge case.

## Deliverable checklist

- [ ] One signature technique, two to four quiet supports
- [ ] Content is specific to the business, no unexplained placeholders
- [ ] Open-source assets only, licenses noted
- [ ] Reduced-motion path works
- [ ] Layout checked at mobile width
- [ ] Screenshot reviewed and issues fixed
- [ ] Prompt mode output is self-contained if requested