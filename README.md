# Huurbaken — Marstark 24-Hour Build Challenge

Fictional German company that buys rented homes and buildings directly from
their owners. Built for the Marstark Senior Web Developer — AI-Native Builder
challenge (brief received Sat 5 Dec 2026, 22:08 UTC; deadline Sun 6 Dec 2026,
22:08 UTC / Mon 7 Dec 2026, 04:08 Dhaka).

## What was built

- **Complete bilingual website** — Dutch (default) + English, working language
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
  hamburger menu under 900px; single-column grids under 900px/560px).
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
  README.md           — this file
```

## Tech stack

Plain HTML5 + CSS3 + vanilla JavaScript — no framework, no build step.
Custom lightweight i18n (data-i18n attributes + dictionary, choice persisted
in localStorage), Google Fonts (Fraunces + Inter), hand-written SVG logo,
Netlify Forms for lead capture, static hosting (Netlify). Chosen for speed,
zero build risk and instant load — the site's job is conversion, not tech
showcase.

## Still to do before submitting (needs Shohrab)

1. **Review the site** — open `index.html` (or a local server) and check
   Dutch copy, calculator and mobile view.
2. **Deploy to a live HTTPS link** — easiest: Netlify drag-and-drop of this
   folder in his own browser tab (his Netlify sign-in lives there — do NOT
   use a new cloud-browser window), or Vercel. Any static host works.
3. **Git repository** — GitHub account `engsiam` is signed out in his browser;
   he signs in, Muse creates the repo and pushes this folder.
4. **Reply to Tamzid's email** (thread `1a24840570d57ade`,
   `tamzid@marstark.com`) with the live link + repo link + logo files,
   colour codes and font names (all in this README).

## Submission reply — draft (send as a reply to Tamzid's email)

> Hi Tamzid,
>
> Thank you for the challenge — here is my submission for Huurbaken:
>
> 1. Live website: [PASTE LIVE HTTPS LINK]
> 2. Git repository: [PASTE REPO LINK]
> 3. Brand identity:
>    - Logo: `assets/logo.svg` (also in the repo) — house + beacon mark
>    - Favicon: `assets/favicon.svg`
>    - Colours: Navy #0F2A43, Navy-2 #163A5C, Amber #E8A33D, Off-white #F7F4EF
>    - Fonts: Fraunces (headings), Inter (body)
>
> The site is fully bilingual (Dutch + English, working language switch),
> responsive, and built around one goal: property owners leaving their
> details for a free, no-obligation offer within 24 hours. Beyond the brief,
> I added the business logic an owner actually needs before leaving details:
> a rent-based offer calculator with a transparent breakdown of the four
> pricing factors, a "sell or keep renting?" comparison tool, a 3-step lead
> form (property → tenancy → contact), and a dedicated page for tenants —
> the other stakeholder in every deal. All content is original test data —
> Huurbaken is a fictional company created for this brief.
>
> Built with HTML/CSS/JS and AI assistance (Muse), as allowed in the brief.
>
> Best regards,
> Shohrab Hossain

## Test data note

Huurbaken is fictional. Contact details (`info@huurbaken.de`,
`+49 30 000 000 00`), statistics (320+ properties), testimonials and all
figures are invented test data, labelled as such in the footer.
