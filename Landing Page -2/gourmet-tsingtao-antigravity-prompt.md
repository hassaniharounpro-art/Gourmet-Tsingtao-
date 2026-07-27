# Antigravity Build Prompt — Gourmet Tsingtao Website

Copy everything below the line into Antigravity as your build instruction.

---

You are building a **single-page restaurant website** for **Gourmet Tsingtao (巷子深)**, a real, family-run Chinese restaurant at 77 Rue Dunois, 75013 Paris, France, serving Shandong/Qingdao-style cuisine.

**Ground rule, non-negotiable: use only real data.** All copy, images, reviews, menu items, hours, address, and contact details must come from the two attached reference files:
- `gourmet-tsingtao-brand-guidelines.md` (brand rules, verified facts, tone of voice, "TO CONFIRM" flags)
- `Thunderbit_697f65_20260727_110432.json` (30 real customer reviews to source the carousel from)
- The real storefront photo and real menu photo I am attaching separately

Do not invent founder names, opening dates, testimonials, dish names, or prices. Where the brand guideline flags something as **[TO CONFIRM]**, leave a clearly commented placeholder in the code (`<!-- TODO: confirm with owner -->`) instead of making it up.

## Skills to use
- Use the **taste** skill to guide all aesthetic/design decisions (spacing, hierarchy, restraint, color balance, motion timing) — this is a small, modest, homemade-food restaurant, not a flashy chain, so the design should feel warm and understated, not maximalist.
- Use the **gsap** (GSAP) animation skill for all scroll animations, entrance/appearance animations, and text animations. Every animation should be purposeful and smooth — no gratuitous motion.

## Tech & structure
- Mobile-first responsive build (design and build for a 375–414px viewport first, then scale up to tablet/desktop).
- Single page, seven sections in this order: Hero → About Us → Reviews → Menu → Hours & Location → Contact → Footer.
- Light/dark mode toggle, persisted per session, using the exact palette below — no other colors introduced.
- Bilingual toggle: French / English. French is the default language. All real copy must exist in both languages (translate faithfully, don't re-invent).
- Custom cursor: a single circle that follows the pointer and inverts the color of whatever it's hovering over (mix-blend-mode: difference or exclusion). Disable/hide this custom cursor on touch devices.

## Color palette (exact hex values, no substitutions)
**Light mode:** background `#FFFFFF`, primary `#032185`, accent `#FFCC00`
**Dark mode:** background `#032185`, accent `#FFCC00`, text `#FFFFFF`
Gold (`#FFCC00`) is an accent only — buttons, hover states, dividers, active nav — never a large background field. Check contrast: gold text on white does not meet AA, only use gold as a filled button/icon, never as body text on light backgrounds.

## Typography
- Headlines/display text: **Tempting** font (confirm the licensed source before final build; if unavailable, flag it rather than silently substituting a different display font).
- Body/UI text: **Inter**.

## Section-by-section requirements

### 1. Hero
- One short, honest, sensory hook sentence (FR default, EN toggle) — no unverifiable superlatives. Draw phrasing style from real reviews (e.g. references to homemade dumplings, family cooking, quiet neighborhood gem).
- Two animated call-to-action buttons:
  - "Nous rendre visite" / "Visit us" → links to the real address / Google Maps.
  - A second, rounded button pinned to a corner of the hero section: "Laisser un avis" / "Leave a review" → links to the real Google Business review link.
- Entrance animation on load (GSAP), subtle text reveal on the hook sentence.

### 2. About Us
- Real story only, built from verified facts in the brand guideline: family/couple-run, everything homemade including bread and dumplings, roots in Shandong/Qingdao cuisine, recently renovated small dining room in a quiet corner of the 13th arrondissement.
- Do not name the owners unless I supply their names — use a placeholder comment instead.
- Embed the real storefront photo I provide (not a stock or AI-generated image) as the anchor visual for this section.
- Scroll-triggered fade/slide-in animation (GSAP ScrollTrigger).

### 3. Reviews
- Auto-advancing carousel (pause on hover/focus), rounded card corners, sourced entirely from `Thunderbit_697f65_20260727_110432.json`.
- Rotate through a representative mix of French, English, and Spanish reviews to reflect the real review base.
- Do not paraphrase reviews into marketing copy — use the actual review text, trimmed only where the source itself is truncated with "...".

### 4. Menu
- Follow logical ordering: Entrées → Plats signature (dumplings & mains) → Riz & Nouilles → Soupes/Vapeurs.
- Source dish names from the real menu photo (OCR/transcribe it directly) cross-checked against the dish list in the brand guideline.
- Present as a clean, scannable menu layout (not just an embedded flat image) — real dish names and categories, with the option to also show the original menu photo as a supporting visual/download.

### 5. Hours & Location
- Exact real hours: Monday 18:00–23:00; Tuesday–Sunday 12:00–15:00 and 18:00–23:00.
- Exact real address: 77 Rue Dunois, 75013 Paris, France — embed a real map (e.g. Google Maps embed) pointing to this address, not an illustration.

### 6. Contact
- Real phone number: +33 1 80 06 10 06.
- Real address repeated.
- Leave clearly marked placeholders for email/social handles only if none were supplied — do not invent any.

### 7. Footer
- Restaurant name set full-width in the Tempting display font.
- Copyright notice: "© 2026 Gourmet Tsingtao. Tous droits réservés." / "© 2026 Gourmet Tsingtao. All rights reserved."
- Legal notice block using the real registered entity: AU DÉLICE CHEZ JIN, SARL — RCS Paris 807 600 556, registered address 77 Rue Dunois, 75013 Paris.

## Animation guidance (gsap skill)
- Scroll animations: sections fade/slide into view once ~20% visible.
- Text animation: hero hook sentence and section headers reveal with a subtle stagger (character or word-level), not a jarring bounce.
- Keep timing restrained (300–600ms eases) in line with the taste skill's guidance on a modest, homemade-restaurant tone — avoid anything that reads as a flashy tech-startup landing page.

## Final check before delivering
1. Every piece of copy, every review, every dish name, every contact detail traces back to the brand guideline file, the reviews JSON, or the photos provided — flag anything you couldn't verify instead of guessing.
2. Mobile layout tested first; verify the custom cursor doesn't break touch interaction.
3. Both color modes and both languages fully functional before calling the build complete.
