---
name: logo-maker
description: Create logos and a mini brand kit from a company description. Use when the user describes a company/business/product (what it does, audience, values, tone) and wants a logo, wordmark, icon, brand colors, or logo variations. Triggers - "make a logo", "design a logo for", "logo ideas", "brand identity", "logo for my startup". Outputs SVG (plus PNG if tools exist) and a brand sheet.
---

# Logo Maker

Turn a plain-language company description into 3 distinct, production-ready SVG logo concepts, then refine one into a full set of variations and a small brand kit. Modelled on the guided-generator flow of logo-maker sites: brief -> style -> concepts -> pick -> customize -> export.

## 1. Intake (extract, don't interrogate)

Parse the user's description into this brief. Infer what you can; ask at most ONE batched question for genuinely missing, high-impact items (name is mandatory).

| Field | Notes |
|---|---|
| Company name | Exact spelling/casing. Required. |
| Slogan/tagline | Optional; only include if given. |
| Industry / what they do | Drives symbol metaphors. |
| Audience | B2B/B2C, age, market (e.g. Vietnam, global). |
| Personality (3 adjectives) | e.g. trustworthy, playful, premium, techy. |
| Style preference | See style list. Default: pick best fit per concept. |
| Colors | Given, or derive from industry + personality. Avoid colors they dislike. |
| Usage | App icon, signage, print, web, packaging - affects complexity. |
| Competitors/refs | To avoid look-alikes. |

Echo the brief back in 3-4 lines before designing.

## 2. Strategy

- Pick 2-3 **symbol metaphors** from the business (object, initial letter, abstract concept, e.g. growth = ascending shape, logistics = arrow/path, finance = shield/stack, food = leaf/plate/flame, tech = node/circuit/pixel, health = cross/leaf/heart, education = book/cap/spark, fashion = monogram/needle).
- Pick **three different logo types** so concepts are genuinely distinct:
  1. **Symbol + wordmark** (icon beside/above name)
  2. **Wordmark / lettermark** (typographic; custom ligature or initial monogram)
  3. **Emblem / badge** or **abstract mark**
- Style vocabulary: minimal, geometric, modern, flat gradient, line-art/monoline, hand-drawn/organic, retro/vintage, bold/mascot-lite, luxury/serif, techy.
- Palette: 1 primary, 1 accent, 1 dark neutral, 1 light neutral. Check contrast (>= 4.5:1 text on bg). Industry hints: finance/health = blues/greens; food = warm reds/oranges/greens; luxury = black/gold/deep jewel; tech = blue/violet/teal; eco = greens/earth; kids = bright primaries.

## 3. Design rules (non-negotiable)

- Works at 16px and in one color. If it dies in black-on-white, redesign.
- Max 2 typefaces (prefer 1), max 3 brand colors in the mark.
- Simple geometry on a grid; no more than ~6 shapes in the symbol. Aligned, optically balanced, consistent stroke weights.
- No clip art, no stock-looking swooshes, no gradients that rely on effects (shadows/glows) for legibility.
- Avoid copying known brands' marks; sanity-check the idea against obvious famous logos in the industry.
- Text in SVG: convert to paths when delivering finals, or use a safe stack (`system-ui, 'Helvetica Neue', Arial, sans-serif`) and say fonts are not embedded. If Google Fonts are intended, name the font and note it must be installed/outlined.
- Letter-spacing: wordmarks in caps get +4-10% tracking; lowercase tight.

## 4. Produce concepts

For each of 3 concepts, write SVG to `./logo-output/<slug>/concept-N-<type>.svg`:
- `viewBox` square-ish (symbol: `0 0 256 256`; horizontal lockup: `0 0 640 200`).
- Use `<title>` and `<desc>`; colors as CSS vars or a small `<style>` block so recoloring is easy.
- No external assets, no raster images, no filters.

Then build `./logo-output/<slug>/preview.html` showing all concepts on light, dark, and brand-color backgrounds, with 16/32/64px size tests. Open it (`open` on macOS) and give a one-line rationale per concept (metaphor, type, palette).

If `rsvg-convert`, `inkscape`, or `npx sharp-cli` is available, also render PNGs; otherwise screenshot via the preview page. Look at the render yourself and fix defects (clipping, uneven spacing, illegible small size) before showing the user.

## 5. Refine and deliver (after user picks one)

Accept edits like "bolder", "different icon", "make it green", "stacked layout". Re-render and re-preview. Final package in `./logo-output/<slug>/final/`:

- `logo-primary.svg` (full color), `logo-stacked.svg`, and `logo-horizontal.svg` if the primary is not already horizontal
- `icon.svg` (symbol only) + `favicon` 32/180/512 PNG if tools allow
- `logo-mono-black.svg`, `logo-mono-white.svg`, `logo-on-dark.svg`
- `brand-sheet.html`: name, tagline, palette (HEX/RGB), typography, clear-space rule (= height of the symbol's main element), minimum size, do/don't (no stretching, no recolor outside palette, no busy backgrounds).

## 6. Output to user

Concise: brief recap, the 3 concepts with one-line rationale, preview path, and what to say to iterate. Always state what's NOT included (trademark search, fonts licensing, print-ready CMYK/PDF) and recommend a trademark check before commercial use.

## Example input

> "Saigon Brew is a specialty coffee roaster in Ho Chi Minh City selling beans online and to cafes. Warm, craft, modern. Customers are 22-35 urban professionals."

-> Brief: name Saigon Brew, craft/modern/warm; metaphors: coffee bean + sun/rising, lettermark "SB", circular roaster stamp; palette espresso brown #3B2418, burnt orange #D9622B, cream #F6EBDD.
