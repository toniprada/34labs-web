---
name: 34labs
description: The personal lab of Toni Prada — fifteen years of shipped software as one white-and-bold editorial page.
colors:
  paper: "#ffffff"
  ink: "#111110"
  ink-soft: "#5f5c56"
  rule: "#e8e6e1"
  flame: "#ff4b1f"
  flame-text: "#c33a10"
  flame-soft: "rgba(255, 75, 31, 0.16)"
  now-ink: "#f4f2ee"
  now-soft: "#b8b4ac"
  lab-wash: "#ededeb"
typography:
  display:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.8rem, 8.5vw, 4rem)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.01em"
    fontVariation: "'wdth' 125"
  headline:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.5rem"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "0.02em"
    fontVariation: "'wdth' 125"
  headline-compact:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 800
    lineHeight: 1.2
    letterSpacing: "0.02em"
    fontVariation: "'wdth' 125"
  title:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.45rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.01em"
    fontVariation: "'wdth' 110"
  title-small:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.01em"
    fontVariation: "'wdth' 110"
  body:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.65
    fontVariation: "'wdth' 100"
  lab-question:
    fontFamily: "Archivo, Helvetica Neue, Arial, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 400
    lineHeight: 1.65
  smallprint:
    fontFamily: "Spline Sans Mono, SF Mono, Menlo, monospace"
    fontSize: "0.8125rem"
    fontWeight: 400
    letterSpacing: "0.04em"
  status-label:
    fontFamily: "Spline Sans Mono, SF Mono, Menlo, monospace"
    fontSize: "0.6875rem"
    fontWeight: 500
    letterSpacing: "0.12em"
rounded:
  sm: "2px"
  md: "4px"
  lg: "12px"
  dot: "50%"
spacing:
  xs: "0.5rem"
  sm: "0.75rem"
  md: "1.5rem"
  lg: "2.25rem"
  band-top: "3.25rem"
  band-bottom: "3.75rem"
  masthead-top: "4.5rem"
components:
  link:
    textColor: "{colors.flame-text}"
  link-on-ink:
    textColor: "{colors.flame}"
  band-now:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.now-soft}"
    padding: "3.25rem 0 3.75rem"
  band-lab:
    backgroundColor: "{colors.lab-wash}"
    textColor: "{colors.ink}"
    padding: "3.25rem 0 3.75rem"
  band-archive:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: "3.25rem 0 3.75rem"
  status-dot:
    backgroundColor: "{colors.flame}"
    rounded: "{rounded.dot}"
    size: "10px"
---

# Design System: 34labs

## Overview

**Creative North Star: "The Broadcast Ledger"**

A white-and-bold editorial page that reads like a radio station's operations log: one white sheet of paper, near-black ink, and three horizontal tier bands whose temperature tells the story — NOW inverted to black under a flame rule, LAB on a cool gray wash, ARCHIVE on plain white. The voice is industrial display type: Archivo pushed wide (variable `wdth` 110–125) in all-caps at weights 700–800, with Spline Sans Mono carrying every piece of smallprint — links, metadata, status labels. Body copy stays at normal width and weight; the expansion is reserved for names and section headers.

Ornament is rationed to a single device: the status dot. A pulsing flame ring means ON AIR, a breathing ink dot means brewing in the lab, a hollow outlined dot means archived. Nothing else decorates — no icons, no cards, no gradients. Depth exists only where a screenshot needs to sit on the page. The one accent, flame orange, holds exactly two jobs and never a third.

**Key Characteristics:**
- White ground, near-black ink (#111110), one flame accent in two calibrated forms
- Archivo expanded caps (wdth 110–125, weights 700–800) as the display voice; mono smallprint everywhere metadata lives
- Full-bleed tier bands, each opened by a 3px top rule whose color states the tier
- Status dots (pulsing / breathing / hollow) as the only ornament, with reduced-motion fallbacks
- Single 47rem column; density from rhythm and rules, not boxes

## Colors

An achromatic paper-and-ink ground with one flame accent that changes form depending on what carries it.

### Primary
- **Flame** (#ff4b1f): the bright form. Lives on dark ground — link text and the ● glyph inside the black NOW band, the ON AIR dot and its pulse ring, the NOW band's 3px top rule, and the focus-visible outline everywhere. Never used as text on white.
- **Dark Flame** (#c33a10): the darkened form, tuned for legibility on paper. The link-text color on every white or gray surface; its underline sits at 40% alpha (rgba(195, 58, 16, 0.4)) until hover.
- **Flame Wash** (rgba(255, 75, 31, 0.16)): text-selection background only.

### Neutral
- **Paper** (#ffffff): the page ground and the ARCHIVE band.
- **Ink** (#111110): near-black body text, the NOW band's background, the LAB band's 3px rule, and the breathing lab dot.
- **Soft Ink** (#5f5c56): secondary text — taglines, metadata, lab questions, archive headers and labels; also the hollow archive dot's outline.
- **Rule** (#e8e6e1): hairline dividers, the ARCHIVE band's quiet top rule, and image borders.
- **Now Ink** (#f4f2ee) / **Now Soft** (#b8b4ac): the inverted text pair inside the black NOW band — Now Ink (and pure #ffffff for titles and emphasized metadata) where white text leads, Now Soft for supporting copy.
- **Lab Wash** (#ededeb): the LAB band's cool gray background.

### Named Rules
**The Two-Flame Rule.** Flame has exactly two jobs: bright #ff4b1f on dark ground plus dots, rules, and focus rings; darkened #c33a10 for link text on light ground. Bright flame never appears as running text on white, and no third orange exists.

**The Temperature Rule.** Each band's top rule states its heat: flame (#ff4b1f) over black for NOW, ink (#111110) over gray for LAB, quiet Rule gray (#e8e6e1) over white for ARCHIVE. The rule color is the tier's label before a word is read.

## Typography

**Display Font:** Archivo variable (with Helvetica Neue, Arial fallback) — loaded at `wdth` 62–125, `wght` 400–800
**Body Font:** Archivo at normal width (`wdth` 100)
**Label/Mono Font:** Spline Sans Mono (weights 400, 500; SF Mono, Menlo fallback)

**Character:** Industrial and declarative. Names and headers are Archivo stretched wide and set in caps — a stenciled, broadcast-equipment voice — while the mono face does the quiet clerical work of dates, counts, and links. Body text is deliberately plain so the expanded caps land harder.

### Hierarchy
- **Display** (800, clamp(2.8rem, 8.5vw, 4rem), lh 1, `wdth` 125, uppercase, -0.01em): the 34LABS wordmark only.
- **Headline** (800, 1.5rem — 1.25rem under 40rem, lh 1.2, `wdth` 125, uppercase, +0.02em): band headers (NOW / IN THE LAB / ARCHIVE), each carrying an optional mono `count` annotation at the baseline.
- **Title** (700, 1.45rem, lh 1.2, `wdth` 110, uppercase, +0.01em): the featured project name in the NOW band.
- **Title Small** (700, 1.15rem, same width and case): lab-row and archive project names — the same voice at ledger scale.
- **Body** (400, 1.0625rem, lh 1.65, `wdth` 100): running copy; project paragraphs cap at 37rem, taglines and notes at 36rem.
- **Lab Question** (400, 0.95rem, Soft Ink, max 32rem): the one-line open question under each stealth project — quieter and narrower than body.
- **Smallprint** (mono 400, 0.8125rem, +0.03–0.04em): link rows, metadata lines; metadata uses `font-variant-numeric: tabular-nums` with mono-500 ink emphasis on figures.
- **Status Label** (mono 500, 0.6875rem, +0.12em, uppercase): ON AIR / TBA / RETIRED annotations and headline counts.

### Named Rules
**The Expansion-Is-Earned Rule.** Variable width above 100 appears only on uppercase display elements: `wdth` 125 with weight 800 for wordmark and headers, `wdth` 110 with weight 700 for project titles. Body and mono text never stretch.

**The Mono Smallprint Rule.** Anything that is metadata — links, dates, counts, statuses — is set in Spline Sans Mono at 0.8125rem or below, letterspaced. Archivo never does metadata; the mono never does prose.

## Layout

One centered column, `max-width: 47rem`, with 1.5rem side padding (`.inner`), running through full-bleed horizontal bands. The masthead sits on paper at 4.5rem top / 4rem bottom padding; each band pads 3.25rem top / 3.75rem bottom (2.5rem / 3rem under the single 40rem breakpoint; masthead drops to 3rem / 3rem). Band headers carry 2rem bottom margin.

Rows are grids, not cards: `auto minmax(0, 1fr) auto` places dot, content, and status label on one line (title rows center-aligned, lab rows top-aligned with the dot nudged 0.5rem down). NOW band entries are single-column: story, links, then the evidence (screenshot or video) below at max 37rem. Lab rows stack with 1.05rem vertical padding between 1px rgba(17, 17, 16, 0.18) rules; archive projects separate by 2.25rem margin + 2.25rem padding over a 1px Rule hairline. Link rows are flex with 1.4–1.5rem gaps, wrapping.

## Elevation & Depth

Flat by conviction. Bands are flat fills; rows are divided by hairlines, never lifted. Shadows exist solely to seat photographic evidence — screenshots — on the page, and their weight is tuned to the ground beneath them.

### Shadow Vocabulary
- **Hero seat** (`box-shadow: 0 18px 36px rgba(0, 0, 0, 0.5)`): the screenshot and video frames inside the black NOW band; heavy because it must read against ink.
- **Archive seat** (`box-shadow: 0 8px 20px rgba(17, 17, 16, 0.08)`): archive website screenshots on white; whisper-light, paired with a 1px Rule border.

### Named Rules
**The Evidence-Only Shadow Rule.** Only images cast shadows. No text container, band, row, or link ever gains elevation.

## Shapes

Squared editorial geometry with three small radii and one circle. Text and bands have no radius at all; band edges are hard 3px rules. Images round gently — 12px on NOW band screenshots and the video frame, 4px on archive screenshots (plus a 1px Rule border). The focus ring rounds at 2px. The only circle is the 10px status dot (border-radius 50%), hollow variants drawn with a 1.5px Soft Ink border. Underlines are 1px with 3px offset.

## Components

### Links
- **Style:** underlined always — 1px thickness, 3px underline offset; Dark Flame (#c33a10) text on light ground with a 40%-alpha underline.
- **Hover:** underline resolves to full-strength color over 180ms ease-out; the text color never changes.
- **On ink (NOW band):** bright Flame (#ff4b1f) with rgba(255, 75, 31, 0.4) underline, same hover behavior.
- **Focus:** 2px solid Flame outline, 3px offset, 2px radius — identical on every surface.
- **Link rows:** mono smallprint (0.8125rem, +0.04em), flex with 1.4–1.5rem gap; external links end with a spaced `↗`.

### Status Dots
The system's signature and only ornament: a 10px circle beside every project name.
- **ON AIR** (`.dot-live`): solid Flame; a 1px Flame ring pseudo-element pulses outward — scale 0.55 → 1.5, fading over a 2.6s ease-out infinite loop.
- **LAB** (`.dot-lab`): solid Ink, breathing opacity 0.35 → 1 → 0.35 on a 3.4s ease-in-out infinite loop.
- **ARCHIVE** (`.dot-off`): transparent fill, 1.5px Soft Ink border, 0.55 opacity — hollow and still.
- **Reduced motion:** `prefers-reduced-motion: reduce` freezes both animations — the live ring rests static at scale 1.1 / opacity 0.5, the lab dot at opacity 0.8 — and smooth scrolling turns off. The states stay distinguishable without movement.

### Status Labels
Mono 500 at 0.6875rem, +0.12em tracking, uppercase, right-aligned in the row grid. Color states the tier: Flame for live, Ink for lab, Soft Ink for retired. Band headers reuse the same voice as a `● on air` / `● brewing` count annotation.

### Tier Bands
Full-bleed sections, each opened by a 3px top rule (see The Temperature Rule):
- **NOW:** Ink background; white titles, Now Ink / Now Soft text, Flame links, white-emphasized metadata.
- **LAB:** Lab Wash background, ink text and rule; rows of stealth questions with breathing dots and TBA labels.
- **ARCHIVE:** Paper background, quiet Rule top edge; entries rest at 0.9 opacity and resolve to 1 on hover or focus-within over 220ms ease-out.

### Metadata Lines
Mono 0.8125rem, +0.03em, Soft Ink (Now Soft inside NOW), `tabular-nums`; hard figures (`3M+`, `2010`, `4.6★`) bolded to mono-500 in Ink (pure white in NOW). Facts separated by ` · `.

### Featured Evidence
NOW band evidence sits under the project story at max 37rem, 12px radius, heavy hero-seat shadow: a web screenshot for Asombrarse, a self-hosted 16:9 promo video (`now-video`, 720p H.264 with poster, `preload="none"`) for Radios de España. Archive evidence uses the smaller `webshot` frame — max 380px, 4px radius, 1px Rule border, whisper shadow.

## Do's and Don'ts

### Do:
- **Do** reserve expanded Archivo (`wdth` 110–125, weights 700–800, uppercase) for names and headers; keep body at `wdth` 100 / 400.
- **Do** use Dark Flame (#c33a10) for link text on white or gray, and bright Flame (#ff4b1f) only on dark ground, dots, rules, and focus rings.
- **Do** open every tier band with a 3px top rule in that tier's temperature color.
- **Do** set all metadata — links, dates, counts, statuses — in Spline Sans Mono at 0.8125rem or smaller, letterspaced, with `tabular-nums` on figures.
- **Do** give every animated dot a static reduced-motion state that keeps the three tiers distinguishable.
- **Do** keep prose measured: 36–37rem max-width for paragraphs, 32rem for lab questions, inside the 47rem column.

### Don't:
- **Don't** put bright #ff4b1f as running text on a light ground; the darkened #c33a10 exists for that.
- **Don't** add ornament beyond the status-dot language — no icons, badges, gradients, or decorative graphics.
- **Don't** shadow or elevate anything that isn't an image; text sits flat on its band.
- **Don't** round text containers or bands; radii belong to images (4px / 12px), focus rings (2px), and dots (50%) only.
- **Don't** introduce cards or boxed containers; structure comes from full-bleed bands, hairline rules, and the grid row.
