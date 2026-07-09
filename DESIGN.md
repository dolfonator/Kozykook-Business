---
name: Kozykook Business
description: The same tactile restaurant-demo system as Kozykook Demo, extended with a full priced menu, photo gallery, and review cards to argue the Business-tier upgrade.
colors:
  signage-orange: "#E95C00"
  action-orange: "#C2480A"
  deep-orange: "#A23A00"
  orange-wash: "#FFEDDD"
  honey: "#F4A93C"
  ink: "#20160F"
  ink-soft: "#6A5F55"
  cream: "#FFF8F1"
  cream-menu: "#FAEAD8"
  cream-visit: "#F2DCC4"
  espresso: "#1C130D"
  espresso-panel: "#2A1C12"
  line: "#E8DACA"
  line-soft: "#F0E6DA"
  panel: "#FFFFFF"
typography:
  display:
    fontFamily: "Fraunces, Iowan Old Style, Georgia, serif"
    fontSize: "clamp(2.5rem, 1.4rem + 4.2vw, 4.2rem)"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Fraunces, Iowan Old Style, Georgia, serif"
    fontSize: "clamp(2.1rem, 1.25rem + 3vw, 3.5rem)"
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: "-0.02em"
  title:
    fontFamily: "Fraunces, Iowan Old Style, Georgia, serif"
    fontSize: "clamp(1.4rem, 1.2rem + .7vw, 1.65rem)"
    fontWeight: 600
    lineHeight: 1.12
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: "1.02rem"
    fontWeight: 400
    lineHeight: 1.62
  label:
    fontFamily: "Hanken Grotesk, system-ui, sans-serif"
    fontSize: ".72rem"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: ".18em"
rounded:
  sm: "10px"
  md: "16px"
  pill: "999px"
spacing:
  xs: ".25rem"
  sm: ".5rem"
  md: "1rem"
  lg: "1.5rem"
  xl: "2rem"
  xxl: "3rem"
  panel: "clamp(1.75rem, 1.2rem + 2vw, 3rem)"
  section: "clamp(4.5rem, 3rem + 7vw, 8rem)"
components:
  button-primary:
    backgroundColor: "{colors.action-orange}"
    textColor: "{colors.panel}"
    rounded: "{rounded.pill}"
    padding: ".8rem 1.4rem"
    typography: "{typography.body}"
  button-primary-large:
    backgroundColor: "{colors.action-orange}"
    textColor: "{colors.panel}"
    rounded: "{rounded.pill}"
    padding: "1rem 1.9rem"
    typography: "{typography.body}"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.action-orange}"
    rounded: "{rounded.pill}"
    padding: ".8rem 1.4rem"
    typography: "{typography.body}"
  card-light:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "{spacing.panel}"
  card-dark:
    backgroundColor: "{colors.espresso-panel}"
    textColor: "{colors.panel}"
    rounded: "{rounded.md}"
    padding: "{spacing.xl}"
  tag:
    backgroundColor: "transparent"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.pill}"
    padding: ".35rem .85rem"
---

# Design System: Kozykook Business

## 1. Overview

**Creative North Star: "The Demo That Feels Real"**

Same north star as Kozykook Demo, deliberately unchanged — this is the same brand shown one tier deeper, not a different product. The system makes an unofficial restaurant demo feel specific, appetizing, and credible without pretending to be the restaurant's final signed-off site. It uses Kozykook's orange signage, espresso-dark rooms, warm section bands, real contact paths, and food-forward photography to ground the page in a physical place on Katipunan.

The surface is tactile and lifted: panels, photo frames, call-to-action blocks, and contact areas sit on warm bands like objects placed on a counter. Business extends this into three areas Demo doesn't cover: a full priced menu board, a photo gallery, and customer reviews. Each new component keeps the same tactile-panel language, but reads as more *complete* than Demo — a real board, a real grid, real testimonial cards — because that completeness is the entire argument for paying more.

**Key Characteristics:**
- Identical palette, type, and elevation system to Kozykook Demo — visual continuity IS the sales argument for the step-up.
- Orange is a signage and action color, not decoration sprayed everywhere.
- Espresso sections create evening-bar depth; reviews live here, deepening the "established, trusted" read.
- The menu, gallery, and reviews sections must feel tactile and complete, not thinner versions of what a real production site would have.
- Every placeholder — unconfirmed prices, fabricated reviews, demo disclaimers — must remain plainly labeled.

## 2. Colors

Identical palette to Kozykook Demo. The palette is a committed restaurant palette: orange signage and honey highlights against espresso-dark rooms and warm cream bands.

### Primary
- **Signage Orange**: The visible Kozykook brand cue used for emphasis, rules, dots, and selected accents.
- **Action Orange**: The darker accessible orange used for primary buttons, links on light backgrounds, active states, and menu item prices.
- **Deep Orange**: The serious brand field used for the Book section and deep accent text.

### Secondary
- **Honey Counter Light**: The warm yellow-orange used on dark sections, hero emphasis, star icons (including review stars), and dark-section dividers.
- **Orange Wash**: A soft action tint for small utility surfaces such as payment notes and outline-button hover states.

### Neutral
- **Espresso Room**: The main dark section field — used for Flavors and now also Reviews, so testimonials read with the same evening-bar depth.
- **Espresso Panel**: The raised dark surface used for strip copy, booking panels, and individual review cards.
- **Cream Counter**: The default page background and about band.
- **Menu Cream**: The deeper warm band for the menu section.
- **Visit Cream**: The deepest warm light band for location and hours.
- **Ink**: The primary text color on light sections; also the color of menu item names.
- **Soft Ink**: Secondary text on light sections; menu item descriptions.
- **Panel White**: The clean surface for cards, forms, contact panels, and the menu board.
- **Rice-Paper Line**: The light divider and border color, including the dotted leader between a menu item name and its price.

### Named Rules

**The Orange Has a Job Rule.** Orange must either identify Kozykook, invite action, or mark the current state (including a price). Do not use it as filler decoration.

**The Warmth Comes From the Restaurant Rule.** Warm backgrounds support the food and signage, but they must not become bland beige sameness. Pair every warm band with a concrete restaurant artifact: image, hours, dish, price, review, or booking action.

## 3. Typography

**Display Font:** Fraunces (with Iowan Old Style, Georgia, serif fallback)
**Body Font:** Hanken Grotesk (with system-ui, sans-serif fallback)
**Label/Mono Font:** Hanken Grotesk

**Character:** The pairing is cozy-display plus practical local-business utility. Fraunces carries the restaurant voice in headings and menu category titles; Hanken Grotesk keeps navigation, prices, item names, and reviews direct and scannable.

### Hierarchy
- **Display** (600, `clamp(2.5rem, 1.4rem + 4.2vw, 4.2rem)`, 1.02): Hero headline only.
- **Headline** (600, `clamp(2.1rem, 1.25rem + 3vw, 3.5rem)`, 1.04): Section headings, including Menu, Gallery, and Reviews.
- **Title** (600, `clamp(1.4rem, 1.2rem + .7vw, 1.65rem)`, 1.12): Card titles, menu category titles, panel headings.
- **Body** (400–600, `1.02rem`, 1.62): Main reading text, review quotes.
- **Label** (700, `.72rem`, `.18em`, uppercase): Eyebrows and badges. Use sparingly — repeated tracked labels are an active risk for looking AI-generated.

### Named Rules

**The Specific Voice Rule.** Type must carry concrete restaurant information before style — a beautiful menu heading with a vague description is a failure. Menu item descriptions should read like something a server would actually say.

**The Price Is Not Decoration Rule.** Menu prices (`.mi-price`, Action Orange, bold Hanken Grotesk) must always be real typographic elements aligned to a dotted leader — never squeezed, wrapped awkwardly, or visually deprioritized relative to the item name. Note: Hanken Grotesk's ₱ (U+20B1) glyph renders as a thin-slashed "P"; a codepoint-scoped `@font-face` shim ("PesoFix", prepended to `--font-head`/`--font-body`) maps only ₱ to a system font that draws it correctly. Keep that shim if the font stack changes.

## 4. Elevation

The system uses a tactile, lifted elevation model. Depth comes from warm banding plus a small set of soft shadows on real objects: photos, panels, cards, menu boards, gallery tiles, and review cards.

### Shadow Vocabulary
- **Counter Lift** (`box-shadow: 0 10px 30px rgba(32,22,15,.07)`): Standard light-card elevation for panels, the menu board, and gallery tiles.
- **Photo Lift** (`box-shadow: 0 26px 64px rgba(32,22,15,.16)`): Large image and booking-form elevation.
- **Espresso Lift** (`box-shadow: 0 18px 44px rgba(0,0,0,.40)`): Dark raised surfaces over espresso or deep-orange fields.
- **Action Lift** (`box-shadow: 0 10px 22px rgba(194,72,10,.26)`): Primary CTA emphasis only.

### Named Rules

**The Object On a Counter Rule.** If an element casts a shadow, it must behave like a real object: a card, photo, panel, menu board, gallery tile, review card, or CTA. Do not shadow bare typography or decorative wrappers.

## 5. Components

### Buttons
Same as Demo: full-pill actions (`999px`) with bold Hanken Grotesk labels, Action Orange primary, ghost/outline variants for dark and light contexts respectively.

### Section Object Headers
- **Structure:** Added-value sections keep the quiet section number, then pair it with a concrete object marker instead of an eyebrow and divider rule.
- **Flavors:** `02` sits above the five flavor dots, and each flavor card carries a matching glaze swatch.
- **Gallery:** `04` sits above a compact three-photo rail that previews the gallery content.
- **Reviews:** `05` sits above a pill of five Honey stars, tying the section header to the review cards below.
- **Visit:** `06` sits above the circular pin badge, matching Demo's accepted visit treatment.

**The Object Header Rule.** Numbers are allowed for Business wayfinding, but added-value sections must earn them with a section-specific artifact. Do not repeat the `section-num + eyebrow + section-lead rule` formula on Flavors, Gallery, Reviews, or Visit.

### Menu Board (signature component)
- **Structure:** A single tactile panel (`.menu-panel`, Counter Lift shadow) containing a two-column category grid (`.menu-board`) on desktop, collapsing to one column on mobile.
- **Item row:** Name (bold, Ink) — dotted leader (`.mi-dots`, Rice-Paper Line) — price (bold, Action Orange), with an optional description line beneath in Soft Ink.
- **Feel:** A real menu board, not a data table. The dotted leader is what makes it read as a printed menu rather than a spec sheet.

### Gallery Grid
- **Structure:** A 2-up (desktop) responsive grid (`.gallery-grid`) of image tiles (`.gallery-item`), each with Counter Lift shadow and a 4:3 crop.
- **Interaction:** Subtle scale-up on hover (`transform: scale(1.05)`, `.5s`); disabled under reduced motion.
- **Closer tile:** The final grid slot is a CTA tile ("Follow @kozykookph") in the same tile language as the photos, not a separate banner — the gallery should feel like one continuous grid, ending on an invitation rather than a hard stop.

### Review Cards
- **Placement:** Live on an Espresso Room dark section, giving testimonials the same evening-bar depth as Flavors.
- **Structure:** Espresso Panel card (`.review-card`), Honey star row, a body-weight blockquote in warm off-white, and a bold figcaption with a Honey-colored qualifier (e.g. "· placeholder").
- **Credibility rule:** Every review card in this teaser-demo state must keep the "· placeholder" qualifier and the below-grid disclaimer visible — the tactile presentation should never be mistaken for a claim that these are real reviews. Swap in real quotes at go-live; keep the same card treatment.

### Tier Badge (Business-only marker)
- **Purpose:** The on-page cue that names *why* the Menu, Gallery, and Reviews sections exist — the paid step-up over the free Demo. It's the artifact's own voice for the Starter→Business comparison, so the page still reads as an upgrade when forwarded without the live pitch.
- **Structure:** A small pill (`.tier-badge`, `999px`) with the `#i-sparkle` icon + "Business-tier exclusive" in tracked-caps Hanken Grotesk. Light-section variant: Deep Orange text on Orange Wash with an inset Deep-Orange hairline; dark-section variant (Reviews): Honey-cream text on a translucent Honey fill with a Honey hairline.
- **Placement:** First child of the section head on exactly the three upsell sections (Menu 03, Gallery 04, Reviews 05), above the quiet numeral. **The repetition is deliberate and bounded** — it is the marker of the tier, not a decorative eyebrow, and must never spread to the free-tier sections (About/Flavors/Visit/Book).

**The Tier Badge Is a System Marker, Not an Eyebrow Rule.** It may appear only on the paid-differentiator sections. Putting it on every section would turn it back into the tracked-caps eyebrow trope the object-header system was built to avoid.

### Chips
Same as Demo: pill tags, transparent background, Soft Ink text, Rice-Paper Line border. Used for dine-in/takeout/booking qualifiers.

### Cards / Containers
Same as Demo: `16px` radius, Panel White on light bands, Espresso Panel on dark fields, Counter Lift / Photo Lift / Espresso Lift per context.

### Inputs / Fields
Same as Demo: Hanken Grotesk fields, Cream background, Rice-Paper Line stroke, Signage Orange focus glow.

### Navigation
Same as Demo, extended with a **Gallery** link between Menu and Visit in both the header and footer nav.

## 6. Do's and Don'ts

### Do:
- **Do** keep Kozykook concrete: food names, prices, Katipunan, hours, delivery, phone, Messenger, and location should stay near the surface.
- **Do** use the existing orange roles exactly: Signage Orange for identity, Action Orange for accessible actions and prices, Deep Orange for the brand field.
- **Do** preserve the tactile panel system with `16px` radius, warm section bands, and the defined shadow vocabulary — extended to the menu board, gallery tiles, and review cards.
- **Do** label placeholder prices, fabricated reviews, and unofficial demo status plainly.
- **Do** keep the visual system identical to Kozykook Demo — the step-up argument depends on the two reading as the same brand.

### Don't:
- **Don't** make it look AI-generated, templated, or like a generic restaurant landing page with interchangeable cards and stock copy.
- **Don't** use default editorial styling, overused section kickers, decorative filler, bland beige sameness, fake sophistication, or design moves that don't come from Kozykook's food, signage, location, or demo purpose.
- **Don't** repeat `section-num + eyebrow + section-lead rule` across every section. Flavors, Gallery, Reviews, and Visit use object headers.
- **Don't** let Business visually diverge from Demo's palette, type, or layout language — that divergence would break the side-by-side upgrade comparison the sales meeting depends on.
- **Don't** present the placeholder menu prices or fabricated reviews as if they were confirmed real data.
- **Don't** add orange side-stripe borders, gradient text, decorative grid backgrounds, or sketchy SVG illustration.
