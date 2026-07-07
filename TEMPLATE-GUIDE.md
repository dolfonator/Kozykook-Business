# Package B Build Template — Clone & Swap Guide

> **⚠️ CURRENT ROLE (July 7, 2026): TEASER-DEMO.** This folder is presently serving as a second, richer
> static demo (shown live in the first client meeting), **not** the live paid build. In this mode:
> `noindex` is **active** (`index.html` robots meta), and the inquiry form is **intercepted in `script.js`**
> (demo-mode: `preventDefault()` → redirect to `/thanks.html`, no backend call). The Formspree `action` is
> left as-is (`YOUR_FORM_ID`) so re-enabling is trivial.
> **To resume the paid Business build, revert three things:** (1) delete the `<meta name="robots"
> content="noindex, nofollow">` line in `index.html`; (2) delete the "teaser-demo mode" submit-intercept
> block in `script.js`; (3) set the real Formspree ID in the form `action`. (Footer/banner also carry the
> concept-demo framing — swap back to Kozykook branding at go-live.)
>
> **DDM Tier: PACKAGE B — BUSINESS (₱15,000–30,000 one-time)**
> This is the paid Package B deliverable. It contains everything in Package A (Kozykook-Starter) plus: a full on-site menu with prices, a photo gallery section, and a customer reviews/testimonials section. It is the natural upsell when a client wants more than a single brand page — they want their full content on-site, not routed to foodpanda.
>
> **Target build time: 1.5–3 hours depending on content volume (menu size, number of gallery photos, reviews to enter).**

---

## When to use this template

- A client has paid a Package B deposit and you're building their full business site.
- A Package A client is upgrading and you're quoting the difference.
- You're pitching Package B to a higher-end prospect (established café, full-service restaurant, clinic that wants a richer site).

Clone this folder for every Package B build.

```bash
cp -r Kozykook-Business  ClientName-Website
```

---

## What's in Package B (vs. Package A)

| Feature | Package A (Kozykook-Starter) | Package B (this file) |
|---|---|---|
| One-page responsive layout | ✅ | ✅ |
| Full inquiry/booking form | ✅ | ✅ |
| Live SEO (meta, JSON-LD, sitemap) | ✅ | ✅ |
| Google Maps + hours + CTAs | ✅ | ✅ |
| House favorites (no prices, → foodpanda) | ✅ | ✅ |
| **Full on-site menu with prices** | ❌ | ✅ |
| **Photo gallery section** | ❌ | ✅ |
| **Reviews / testimonials section** | ❌ | ✅ |
| Revision rounds | 1 | 2 |

---

## ⚠️ Price placeholder warning

The menu section (`#menu`) contains **placeholder prices**. These are not real — they were written for the Kozykook template. Before going live, every price must be confirmed with the client.

**Never go live with placeholder prices.** A wrong price on a live site damages the client's business and your reputation.

Steps:
1. During the build, clearly mark all prices with `<!-- CONFIRM -->` or use `₱00` as a placeholder.
2. Send the client a Google Sheet or simple list of every menu item and ask them to fill in prices.
3. Only replace placeholders with client-confirmed figures.

---

## Step 1 — Rebrand the look: `styles.css` (≈30 seconds)

```css
:root {
  --brand:      #E95C00;   /* ← client's primary brand color              */
  --brand-dark: #C44C00;   /* ← darker shade                              */
  --brand-tint: #FFF3EA;   /* ← very light tint                           */
  --font-display: "Fraunces", "Iowan Old Style", Georgia, serif; /* display headings (serif) */
  --font-head:    "Hanken Grotesk", system-ui, sans-serif;       /* UI labels */
  --font-body:    "Hanken Grotesk", system-ui, sans-serif;       /* body text */
}
```

---

## Step 2 — Swap the content: `index.html`

Search for **`SWAP:`** comments. Work top to bottom:

| Where | What to change |
|---|---|
| `<title>` + `<meta description>` | Business name, cuisine, area |
| `og:*` / `twitter:*` meta | Social-card title, description, image URL |
| `<link rel="canonical">` + `og:url` | Client's final live URL |
| **JSON-LD block** | Name, address, geo, phone, email, hours, cuisine, socials, rating |
| Header `.brand-name` | Business name + sub-label |
| Hero content | Tagline, one-line pitch |
| `.strip` items | 4 highlights |
| About copy | 2 paragraphs + tag pills |
| Flavors / specialties cards | Rename per client |
| **Full menu** (`.menu-panel` lists) | All categories and every dish + price (confirm prices — see warning above) |
| **Gallery** (`.gallery-grid` images) | Replace with client photos (aim for 6–9 images minimum) |
| **Reviews** (`.review-card` blocks) | Enter real customer reviews — get these from their Google Maps, Facebook, or ask the client to provide 3–5 |
| Visit: hours table | Confirm day-by-day hours |
| Visit: contact + map | Address, phone, Messenger, maps query |
| Footer | Name, address, phone, socials |

> **Tip for the menu:** Build it from the client's foodpanda page or their printed menu photo. One category at a time — appetizers, mains, drinks, desserts. Keep item names short and descriptions optional.

---

## Step 3 — Activate the booking form (Formspree)

Same as Package A — see Kozykook-Starter TEMPLATE-GUIDE.md Step 3. Each client gets their own Formspree form ID.

---

## Step 4 — Swap the images: `assets/`

Package B typically requires more images than Package A because of the gallery section.

| File | Used for | Ideal size |
|---|---|---|
| `kozykook-logo.jpg` | Header, footer, favicons | Square, ≥512×512 |
| `kozykook-storefront.jpg` | Hero + About | Landscape, ≥1200px wide |
| Dish images × 2 | Featured dishes (top of menu) | ~800×580 |
| Gallery images × 6–9 | Gallery grid | Landscape or square, ≥800px wide |

Request images from the client. Acceptable sources: their FB/IG page, photos they've taken, or photos you take on a site visit (optional upsell for a photography session).

Regenerate favicons + OG card from the new logo.

---

## Step 5 — Update the SEO files

Same as Package A:
- `robots.txt` → update `Sitemap:` URL
- `sitemap.xml` → update `<loc>` and `<lastmod>`
- `site.webmanifest` → update `name`, `short_name`, `description`, `theme_color`

No `noindex` tag — this site is built to rank. If you pitch Package B on a public staging URL before payment, uncomment the `noindex` toggle in `index.html` first, then remove it at go-live so the paid site can rank.

---

## Step 6 — Deploy to Netlify

Same as Package A. Host on Netlify (commercial use OK on free tier). Custom domain under the client's own registrar account.

---

## Step 7 — Handover checklist

- [ ] All menu prices confirmed with client in writing
- [ ] Gallery images provided by client (not scraped without permission)
- [ ] Reviews confirmed real — sourced from Google Maps or client-provided quotes
- [ ] Form tested — submissions arrive correctly
- [ ] All hours, phone, address confirmed
- [ ] Transparent logo PNG/SVG applied
- [ ] Google Maps pin verified
- [ ] Messenger and foodpanda links verified
- [ ] Canonical URL, JSON-LD, sitemap pointing to final domain
- [ ] Submit to Google Search Console (client's account)
- [ ] 2 revision rounds documented and delivered

---

## Upsell from Package B to Package C

If the client asks for any of the following, quote Package C (₱40,000+):

- Additional pages (separate About, Events, Catering, Blog/News)
- Online reservation system integration (not just a form — live booking with time slots)
- Ongoing monthly content updates (menu changes, promo banners)
- Local SEO subscription (Google Business upkeep, monthly rank tracking)

Package C is bespoke — quote per project.

---

## Design principles (shared across all tiers)

- **Plain HTML/CSS/JS, zero dependencies** — clone → swap → deploy. No build step.
- **Static content for SEO** — real HTML text + complete JSON-LD for Google rich results.
- **One rebrand surface** — all colors/fonts in one `:root` block.
- **Grounded-panel design system (v2)** — no text floats on bare backgrounds. `.panel` (surface + border + radius + shadow + `--panel-pad`) re-skinned per section tone. All spacing from one `:root` scale. New blocks always go inside `.panel`.
- **Typography** — Fraunces (display headings, serif) + Hanken Grotesk (UI + body). `.eyebrow` chip → heading → hairline → body for consistent hierarchy.
- **Mobile-first** — most local restaurant traffic is phones.
