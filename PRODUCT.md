# Product

## Register

brand

## Users

The primary audience is a **restaurant owner or prospect who has already seen the free Kozykook-Demo in the same meeting** and is now deciding whether to pay for the Business tier (₱15,000–30,000) over the cheaper Starter package. This is not a standalone artifact — it exists in direct comparison to Demo, shown right after it. The owner's mental model coming in is "I've seen the free version; what does paying more actually get me?"

This is currently a **teaser-demo, not the live paid build**: it's noindex, the inquiry form is intercepted (no real backend), the menu prices are unconfirmed placeholders, and the reviews are explicitly fabricated Lorem Ipsum with a disclaimer. Real diners are not a design consideration for this artifact right now — every decision optimizes for the owner evaluating the upgrade, not for someone trying to actually order food.

## Product Purpose

Business demonstrates the step up from Starter: a full on-site menu with prices, a photo gallery, and a customer reviews section — the three things Starter routes off-site (to foodpanda) or omits entirely. Its job is to make that gap feel obviously worth paying for, using the same Kozykook brand system as Demo so the comparison reads instantly, while making the added depth feel more complete and polished.

Success, in priority order:
1. The owner, having just seen Demo, looks at Business and immediately understands what they'd be paying for — full menu, gallery, reviews, all in-house instead of routed elsewhere.
2. The step-up feels like the same trusted system, not a different product — visual continuity with Demo is what makes the comparison legible.
3. Every fabricated element (placeholder prices, Lorem Ipsum reviews) stays plainly labeled, so the pitch demonstrates capability honestly rather than overclaiming with fake specifics.

## Brand Personality

Warm, flavorful, credible — identical to Demo. The step-up from Starter to Business should come from content depth (menu, gallery, reviews), not from a different voice or tone. If Business felt like a different brand than Demo, the comparison would fail; the owner needs to read both as the same trustworthy system at different levels of completeness.

## Anti-references

Same as Demo: should not look AI-generated, templated, or like a generic restaurant landing page with interchangeable cards and stock copy. Avoid default editorial styling, overused section kickers, decorative filler, bland beige sameness, fake sophistication.

Additionally: should not look like a *different* brand than Demo. Diverging palette, type, or layout language between the two would undercut the direct step-up comparison the sales meeting depends on.

## Design Principles

**Make the comparison legible.** An owner flipping from Demo to Business should immediately see "same brand, more depth" — shared visual DNA (palette, type, panel system) is a strategic requirement here, not just consistency for its own sake.

**Protect credibility on fabricated content.** The menu prices are unconfirmed placeholders and the reviews are fabricated Lorem Ipsum — both already carry disclaimers in the shipped code. Any future content in this vein (new sections, more placeholder data) must stay plainly labeled. The pitch is "here's what real content would look like in this system," not a claim that this specific content is real.

**Depth is the argument, not decoration.** The menu, gallery, and reviews sections need to feel genuinely more complete than Starter/Demo — real category structure in the menu, a real photo grid in the gallery, real-feeling review cards — because that completeness is the entire sales case for the price difference.

Sell the paid-build gap honestly. Even at this tier, the demo should remain understandable as a pre-signoff concept, not an official live site, until the restaurant has signed off.

Keep every action close. Ordering, messaging, calling, and directions should remain easy to find, especially on mobile.

## Accessibility & Inclusion

Default to WCAG AA for contrast, keyboard access, focus states, and readable body text. Preserve reduced-motion support for reveal effects and avoid communicating status through color alone. Mobile-first, matching Demo's bar, since both diners and owners are likely to view this from a phone.
