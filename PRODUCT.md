# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack

Plain static HTML/CSS, no build step. Deployed on GitHub Pages with the `34labs.com` CNAME (repo `toniprada/34labs-web`, branch `master`). Existing Jekyll minimal theme is being replaced; the Markdown privacy pages must keep working (GitHub Pages still renders them, or they get converted to static HTML — implementation detail to settle during build).

## Users

Peers and professional network: developers, recruiters, and potential collaborators who look up Toni Prada / 34labs and want a quick, credible picture of what he builds. Secondary, incidental visitors: app users arriving via Play Store / privacy-policy links.

## Product Purpose

34labs.com is the portfolio site of 34labs — the personal lab of Toni Prada (Madrid; Data Science & AI at Fever). It shows off projects across three tiers: current, in-the-lab (stealth), and archived. Success: a visitor leaves in under a minute understanding "this person has shipped real things since 2010 and is still building."

## Positioning

Not an agency site and not a resume — a builder's lab with 15+ years of shipped evidence, anchored by one app (Radios de España) with 3M+ downloads that has lived on Google Play since 2010. Nothing too complicated: a single informative page.

## Operating Context

- Site is the public face behind the Google Play developer account "34labs". Public contact: admin@34labs.com (confirmed Aug 2026; the site shows only email + X/Twitter, no GitHub link).
- `app-ads.txt` and the privacy-policy pages (`privacy-rde.md`, `privacy-diora.md`, `privacy-radios-argentina.md`, `privacy-rde-en.md`) are load-bearing for Play Store compliance and MUST remain reachable at their current URLs. Diora / Radios Argentina pages stay published but are not linked from the homepage.
- GTM container GTM-TM558FC is currently installed.

## Capabilities and Constraints

Content structure (confirmed):

1. **Intro/About** — 34labs, Toni Prada, Madrid, Android apps since 2010 (born as *androideapp*), now data & AI. Links: GitHub (toniprada), X (@toniprad), email.
2. **Current** — Radios de España (`es.androideapp.radioEsp`): 3M+ downloads, ~4.6★, since 2010, Android Auto. Play link + screenshot.
3. **In the lab** (stealth) — exactly two teaser cards, deliberately vague, no links, "in the lab" status: "Real estate intelligence" and "Kids development". Do not reveal names, domains, or details (internally: Pisofax/inmobilai.es and asombrarse.com).
4. **The archive** (deprecated) — LocaFM (~2012–2018, official app for Spain's leading electronic-music radio, 20+ channels, handed over to the station); MoebiusMusic (multimedia web hub for the Moebius parties, domain now offline); Research on sharing economy & trust (promo: "What does your Twitter profile tell about your trustworthiness? Crawling social media traces to link sharing-economy reputation with social profiles" — links to GSI UPM publication and the wallapopy GitHub repo).
5. **Footer** — contact, GitHub, X; privacy pages unlinked from main flow.

Omitted deliberately: Diora, Radios Argentina, Noticias de España, aso, myfaba-hacks.

Language: English (app names stay in Spanish).

## Brand Commitments

Name: 34labs. Existing logo asset: `assets/images/logo.png`. Voice: personal, understated, builder-to-builder; no agency-speak or invented metrics.

Standing visual preference (confirmed Aug 2026, after two safer re-rolls in a direction round): no themed concept worlds — a clean, modern personal site is the commitment. Craft bar: paco.me-level refinement, "but not so minimal" — real content density, section structure, and warmth allowed.

## Evidence on Hand

- `assets/images/rde.png` (Radios de España screenshot), `assets/images/moebius.png` (MoebiusMusic screenshot), `assets/images/logo.png`.
- Play Store listing: https://play.google.com/store/apps/details?id=es.androideapp.radioEsp (3M+ downloads, ~4.6★ — verified Aug 2026).
- TFM publication: "Predicting Reputation in the Sharing Economy with Twitter Social Data" (Prada & Iglesias, Applied Sciences, 2020) — https://www.gsi.upm.es/es/about-us/people?view=publication&task=show&id=566 ; GSI news piece: https://gsi.upm.es/en/noticias/459-podemos-fiarnos-mas-de-un-usuario-de-wallapop-segun-lo-que-escribe-en-twitter ; repo: https://github.com/toniprada/wallapopy.
- No screenshots on hand for LocaFM (APK archives exist if needed). No assets for stealth projects by design.
- Do not fabricate testimonials, press, download figures, or dates beyond the above.

## Product Principles

- Evidence over adjectives: every claim on the page is a verifiable fact (downloads, years, links).
- Three tiers tell one story: shipped → shipping → shipped-and-retired; the archive is history, not failure.
- Stealth stays stealth: teasers never leak names, domains, or specifics.
- Nothing too complicated: one page, fast, no build step, easy for Toni to edit by hand.
