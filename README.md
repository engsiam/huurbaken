# Huurbaken — Marstark 24-Hour Build Challenge

Fictional German company that buys rented homes and buildings directly from
their owners. Built for the Marstark Senior Web Developer — AI-Native Builder
challenge (brief received Sat 5 Dec 2026, 22:08 UTC; deadline Sun 6 Dec 2026,
22:08 UTC / Mon 7 Dec 2026, 04:08 Dhaka).

**Live site:** https://huurbaken-app.netlify.app/

## Video walkthrough

[![Huurbaken — website walkthrough video](screenshots/video-thumbnail.jpg)](https://youtu.be/Q-v0ODUkRtU)

▶ **Watch the 2-minute walkthrough:** https://youtu.be/Q-v0ODUkRtU — the offer
calculator, the Dutch/English language switch, the sell-vs-rent comparison
tool, the 3-step lead form, the tenants page, and the mobile view, shown live
with narration explaining the brief and the business logic behind each extra
feature.

## What was built

- **Complete bilingual website** — English (default) + Dutch, working language
  switch (NL/EN buttons in the header, choice saved in localStorage).
- **Pages/sections:** Hero + rent calculator, trust bar, How it works (3 steps),
  Why Huurbaken, What we buy (4 property types), owner testimonials, FAQ
  (5 questions), lead form (name, email, phone, address, type, rent, message),
  footer.
- **Lead goal:** property owners leave their details so Huurbaken can contact
  them — the form is the primary conversion point (hero CTA + form section).
- **Calculator:** indicative value = monthly rent × 12 × type factor
  (apartment 14, house 15, commercial 13, portfolio 14.5), shown as a ±10%
  range, with a clear "not a binding offer" disclaimer.
- **Fully responsive:** desktop / tablet / mobile (sticky header collapses to a
  hamburger menu under 1120px; card grids show two compact cards side by side
  on mobile).
- **No build step:** plain HTML + CSS + JS, Google Fonts (Fraunces + Inter)
  with system fallbacks. No copied website, logo, or copy — everything original.
- **Form:** 3-step wizard (property → tenancy → your details) with progress
  indicator and per-step validation. Wired for **Netlify Forms**
  (`data-netlify`) — on Netlify hosting, submissions are captured for real;
  anywhere else it falls back to a confirmation state (test data).
- **Extras beyond the brief (business-logic features):**
  - *Sell or keep renting?* comparison calculator — net rental income over
    N years (minus maintenance) vs. selling now; shows the trade-off an owner
    actually weighs before leaving their details.
  - *How we calculate your offer* — a transparency section naming the four
    real pricing factors (rent multiple, location, condition, tenancy).
  - A dedicated **tenants page** (`huurders.html`) — the other stakeholder in
    every deal; reassures tenants that contract, rent and rights continue.
  - Sticky mobile call-to-action, Open Graph tags, offer-range calculator in
    the hero (annual rent × type factor, ±10% range, honest disclaimer).

## Screenshots

**Homepage — full page (desktop)**

![Homepage, full page](screenshots/home-full.jpg)

**Tenants page — full page**

![Tenants page, full page](screenshots/tenants-full.jpg)

**Homepage — full page (mobile)**

![Homepage on mobile, full page](screenshots/home-mobile.jpg)

## Brand identity (created for this challenge)

- **Logo:** `assets/logo.svg` — house + amber beacon/light mark on navy.
  Favicon: `assets/favicon.svg` (navy rounded square, same mark).
- **Colours:** Navy `#0F2A43` (primary), Navy-2 `#163A5C`, Amber `#E8A33D`
  (accent/CTA), warm off-white `#F7F4EF` (background), ink `#1C2733`,
  muted `#5B6B7A`.
- **Fonts:** Fraunces (display/serif headings), Inter (body/UI).

## Files

```
huurbaken/
  index.html          — homepage (NL/EN via data-i18n)
  huurders.html       — tenants page (NL/EN via data-i18n)
  styles.css          — brand styles, responsive
  app.js              — i18n dictionary, calculators, form wizard, mobile menu
  assets/logo.svg     — Huurbaken logo
  assets/favicon.svg  — favicon
  assets/img/         — property photos (hero, property types, tenants)
  screenshots/        — full-page screenshots + video thumbnail
  README.md           — this file
```

## Tech stack

Plain HTML5 + CSS3 + vanilla JavaScript — no framework, no build step.
Custom lightweight i18n (data-i18n attributes + dictionary, choice persisted
in localStorage), Google Fonts (Fraunces + Inter), hand-written SVG logo,
Netlify Forms for lead capture, static hosting (Netlify). Chosen for speed,
zero build risk and instant load — the site's job is conversion, not tech
showcase.

## Test data note

Huurbaken is fictional. Contact details (`info@huurbaken.de`,
`+49 30 000 000 00`), statistics (320+ properties), testimonials and all
figures are invented test data, labelled as such in the footer.
