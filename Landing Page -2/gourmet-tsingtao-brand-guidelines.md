# Gourmet Tsingtao (巷子深) — Brand Guidelines
*Version 1.0 — July 2026*

> This document consolidates only **verified, real data** about the restaurant (public listings, the reviews you provided, the storefront photo, and the menu photo). Anywhere information could not be confirmed, it is flagged as **[TO CONFIRM]** rather than invented. Feed those gaps to the Antigravity build once you have them.

---

## 1. Brand Essence

| | |
|---|---|
| **Name** | Gourmet Tsingtao (巷子深) |
| **Legal entity** | AU DÉLICE CHEZ JIN, SARL — RCS Paris 807 600 556 |
| **Cuisine** | Authentic regional Chinese cooking from **Shandong / Qingdao (青岛)**, with Sichuan classics alongside |
| **Address** | 77 Rue Dunois, 75013 Paris, France |
| **Metro** | Nationale (M6) · Bus 27 · near Chevaleret |
| **Phone** | +33 1 80 06 10 06 |
| **Hours** | Mon: 18:00–23:00 · Tue–Sun: 12:00–15:00 & 18:00–23:00 |
| **Rating** | ~4.5–4.6/5 across Google, TripAdvisor, LaFourchette (250+ combined reviews) |
| **Positioning** | A small, unpretentious neighborhood restaurant where everything — dumplings, bread, noodles — is made by hand, run by a couple who cook to order |

**One-line brand truth:** *A real Chinese kitchen, not a Chinese restaurant chain — homemade, family-run, and easy to miss unless you know to look.*

### Tone of voice
- Warm, modest, unpretentious — never "gourmet-elitist" despite the name.
- Let the food and the craft (hand-pulled noodles, hand-folded dumplings, homemade bread) speak instead of hype adjectives.
- French-first, respectfully bilingual — reviewers switch between French, English and Spanish naturally; the brand should feel the same.
- Avoid generic "best Chinese food in Paris" claims. Prefer specific, sensory description sourced from real reviews (e.g. "juicy handmade dumplings," "garlic eggplant," "hand-pulled noodles").

### What NOT to do
- Don't invent a founder backstory, names, or year of opening — none is publicly documented. Use the honest "a couple who cook to order" framing already confirmed by reviews and listings, or leave a clearly marked placeholder for the owner to fill in personally.
- Don't use stock Chinese-restaurant clichés (dragons, red lanterns, takeout-box iconography). This is a modest, recently-renovated storefront — keep it clean and modern.
- Don't overstate: no Michelin claims, no "since 19xx" unless confirmed.

---

## 2. Logo & Signage Reference

Real signage (from storefront photo, `Gemini_Generated_Image` file):
- Blue rectangular sign, white/gold text: **"GOURMET TSINGTAO"**
- Chinese characters "青方澤" and "青岛岛料理" (Qingdao cuisine) appear alongside
- A small circular emblem/bird mark sits to the left of the name
- Storefront number: **12** (building marker) — trading address is 77 Rue Dunois

Use the real storefront photo as the definitive reference for logo lockup, color, and signage character forms. Do not redraw or reinterpret the Chinese characters — reproduce them from the photo asset only.

---

## 3. Color Palette

### Light Mode
| Role | Color | Hex |
|---|---|---|
| Background | White | `#FFFFFF` |
| Primary / Text-on-white | Tsingtao Blue | `#032185` |
| Accent | Gold | `#FFCC00` |

### Dark Mode
| Role | Color | Hex |
|---|---|---|
| Background | Tsingtao Blue | `#032185` |
| Accent | Gold | `#FFCC00` |
| Text-on-blue | White | `#FFFFFF` |

**Usage rules:**
- Gold (`#FFCC00`) is reserved for accents: CTAs, active states, dividers, hover highlights. Never use it as a large background field — it should feel like a spark, not a wash.
- Blue (`#032185`) is the brand anchor — it must appear in both modes (background in dark, text/accent in light) so the brand reads identically regardless of theme.
- Maintain WCAG AA contrast: white text on `#032185` passes; `#FFCC00` text on white does **not** — use gold only for buttons/icons with sufficient fill area or paired with a dark outline/background chip.

---

## 4. Typography

| Use | Font |
|---|---|
| Display / Headlines | **Tempting** (or closest freely-licensed alternative if unavailable, e.g. a script/display face — confirm the exact family name and license before shipping) |
| Body / UI | **Inter** |

- Headlines (hero hook, section titles) → Tempting, gold or white depending on background.
- Body copy, menu items, hours, contact details → Inter, for legibility at small sizes on mobile.
- **[TO CONFIRM]**: "Tempting" isn't a widely-distributed standard web font family under that exact name — before build, confirm the license source (Google Fonts / Adobe Fonts / custom file) so Antigravity loads a real, licensed font rather than substituting silently.

---

## 5. Real Content Inventory (use as-is, do not fabricate additions)

### 5.1 About Us — verified facts only
- Family/couple-run restaurant, food made by hand on-site, including bread and dumplings.
- Cuisine rooted in Shandong / Qingdao specialties, with Sichuan dishes on the menu too.
- Recently renovated, small dining room, quiet street setting near the Chevaleret / Dunois / Jeanne d'Arc area of the 13th arrondissement.
- Passersby can sometimes see the dumplings being hand-folded through the window.
- **[TO CONFIRM before launch]:** owners' names, year founded, personal migration/founding story, professional background. The legal name "AU DÉLICE CHEZ JIN" suggests an owner surname "Jin" but this must be confirmed directly with the restaurant, not assumed.

### 5.2 Real Storefront Image
- Use the provided photo (`Gemini_Generated_Image_odj6uqodj6uqodj6.png`) — blue signage, glass frontage, wood café tables/stools outside, address plaque "12."

### 5.3 Real Reviews (sample set to rotate in the carousel — verbatim, cite platform if used publicly)
1. "Personnel gentil, service au top, j'ai adoré les raviolis au bœuf et ciboulette, le riz sauté maison se mange tout seul, et les aubergines pleines de saveurs!"
2. "Très bon et savoureux. Haricots bien parfumés au goût du poivre de sichuan. Raviolis juteux fais maisons."
3. "Accueil souriant pour ce restaurant où tout est fait maison... même le pain !!!"
4. "Great little genuine Chinese restaurant, you would walk right by it though! Great food and good price!"
5. "Wonderful restaurant, very friendly service. Incredible homemade food. Will definitely go there on a regular basis."
6. "Chouette petit restaurant en retrait de la rue... cuisine chinoise familiale et authentique du Shandong."
7. "Une de mes pépites chinoises du 13ème... préparé maison par un couple aussi gentil que doué au fourneau."
(Full list of 30 reviews is in `Thunderbit_697f65_20260727_110432.json` — feed the whole file to Antigravity for rotation variety.)

### 5.4 Real Menu Dishes (extracted from menu photo + corroborating reviews — verify exact wording/prices against the photo before final copy)
**Entrées / Starters:** nems crevettes (shrimp spring rolls), méduse à l'ail et chou chinois (garlic jellyfish with Chinese cabbage), cacahuètes au vinaigre, oreilles de porc concombre-ail, algues façon Qingdao, tripes de porc
**Plats signature / Mains:** raviolis maison bœuf-ciboulette (handmade beef & chive dumplings), raviolis porc, aubergines à l'ail (garlic eggplant), rognons de porc, cœurs de poulet aux deux piments, bar à la vapeur, ciboulette chinoise sautée à l'œuf, poulet frit sauce aigre-douce, salade de poulet à la sichuanaise
**Riz & Nouilles:** riz sauté maison, nouilles sautées, nouilles Udon sautées, pain chinois maison (homemade Chinese bread)
**Soupes / Vapeurs:** potage pékinois, soupe vermicelles porc et tofu, marmite piquante poisson-tofu-chou (spicy fish, tofu & cabbage hot pot)

Use these as the real menu backbone; where the menu photo shows prices/dish names more precisely, those take priority — OCR the image directly in the build step rather than retyping from memory.

### 5.5 Real Contact & Location Data
- Address: 77 Rue Dunois, 75013 Paris, France
- Phone: +33 1 80 06 10 06
- Metro: Nationale (line 6), bus 27, near Chevaleret
- Hours: Monday 18:00–23:00 · Tuesday–Sunday 12:00–15:00 and 18:00–23:00
- Legal name for footer/mentions légales: AU DÉLICE CHEZ JIN, SARL — RCS Paris 807 600 556

---

## 6. Section-by-Section Brand Application

| Section | Brand rule |
|---|---|
| **Hero** | Hook sentence must be short, honest, sensory — no superlative claims that aren't sourced. Two CTAs: "Nous rendre visite" / "Visit us" (primary, blue/gold) and a rounded corner-pinned "Laisser un avis" / "Leave a review" button. |
| **About** | Real story only, framed around the couple, the homemade cooking, the Shandong/Qingdao roots. Real storefront photo required — no stock imagery. |
| **Reviews** | Auto-rotating carousel, rounded cards, sourced only from the JSON file provided — never generate synthetic testimonials. |
| **Menu** | Logical order: Entrées → Plats signature (dumplings/mains) → Riz & Nouilles → Soupes/Vapeurs. Cross-check final text against the real menu photo. |
| **Hours & Location** | Exact hours and address as verified above; embed a real map, not an illustrated one. |
| **Contact** | Phone, address, and (if the owner provides one) email/socials — no placeholder contact details. |
| **Footer** | Full legal name, RCS number, copyright year (2026), restaurant name set full-width in Tempting display type. |

---

## 7. Outstanding items to confirm with the restaurant before the site goes live
1. Owners' names and their personal story (currently undocumented publicly).
2. Confirmed license/source for the "Tempting" font.
3. Final, OCR-verified menu item names and prices from the actual menu photo.
4. Email address / social handles, if any exist beyond the phone line.
5. Whether the Google Business Profile link (`gourmet-tsingtao.business.site`) should be used as the canonical "leave a review" destination.
