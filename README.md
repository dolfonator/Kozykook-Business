# Kozykook Diner & Bar — Website

A fast, mobile-first, SEO-optimized one-page site for **Kozykook Diner & Bar** (Korean diner + bar, Katipunan Ave., Quezon City). Built with plain HTML/CSS/JS — no build step, no framework, **zero dependencies**. Scrolling is crisp and native. This is also the **reusable restaurant template** for the DDM project; see `TEMPLATE-GUIDE.md` to clone it for a new restaurant.

The design is **cohesively themed** in an editorial style — alternating warm cream and dark espresso sections with a brand-orange feature strip and CTA band, numbered section labels, italic heading accents, clear dividers between sections, and bordered/framed text areas — so there are no "dead" white zones and no need for a dark mode. **The full menu and pricing live on foodpanda** (linked from the site); the on-page "House favorites" section is a no-price showcase that drives orders to foodpanda/Messenger.

---

## What's inside

```
Kozykook-website/
├── index.html          ← the site (all content, clearly marked for swapping)
├── styles.css          ← styling; brand tokens at the very top (:root) for 1-line rebrand
├── script.js           ← nav toggle, scroll-reveal, active nav, today's-hours highlight
├── thanks.html         ← form success page (Formspree redirect)
├── netlify.toml        ← Netlify config: publish dir, security headers, redirects
├── site.webmanifest    ← PWA / installable metadata
├── robots.txt          ← search-engine crawl rules
├── sitemap.xml         ← sitemap for Google
├── favicon.ico         ← favicon
├── TEMPLATE-GUIDE.md   ← how to reuse this for another restaurant
└── assets/             ← logo, photos, favicons, OG social card
```

No `package.json`, no `node_modules`, nothing to compile. **The folder IS the site.**

- [ ] Swap interior/ambiance photos when the owner supplies originals.

---

*Built for the DDM local-business website project. Tech: plain HTML/CSS/JS · Host: Vercel · Currency: PHP.*
