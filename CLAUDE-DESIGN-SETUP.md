# PANELORA — Claude Design Setup Guide
## Jak vyplnit formulář na claude.ai/design

---

## POLE 1: "Company name and blurb"
*Zkopíruj toto doslovně:*

```
Panelora — Czech premium wall panel e-commerce (panelora.cz)

Products: PVC panels, 3D WPC bamboo/wood panels, PU Stone decorative stone panels.
Core USP: "Instalace za 1 den" — professional renovation result in 1 day, no contractor needed.
Target customer: Czech homeowners 30–55, renovating kitchen, bathroom, living room or outdoor.
Brand philosophy: Natural Premium · Warm Authority · Trust through materiality.
Price range: 499–989 Kč/m².
```

---

## POLE 2: "Link code from your computer"
*Přetáhni SLOŽKU obsahující tyto soubory:*

- **panelora-tokens.css** — všechny CSS custom properties (barvy, typografie, spacing)
- **panelora-components.css** — hotové CSS třídy komponent

*Případně přetáhni přímo soubor panelora-ds-v3.html (celý design systém).*

---

## POLE 3: "Any other notes?"
*Zkopíruj toto doslovně:*

```
DESIGN RULES — follow these strictly:

TYPOGRAPHY
- Headlines/logo: font-family 'Cinzel' (Roman authority, timeless)
- Quotes/editorial: font-family 'Cormorant Garamond' italic (luxury)
- UI/buttons/body: font-family 'Inter' (clarity)
- Google Fonts import: Cinzel + Cormorant Garamond + Inter
- Hero h1: clamp(3rem, 8vw, 6.5rem), font-weight 600, letter-spacing -0.02em
- Never use font-weight 400 for Cinzel headlines

COLOR RULES
- Primary brand: --brand-forest #2A5740 (forest green)
- CTA buttons: ALWAYS --cta-terra #7C3626 (terracotta) — NEVER red or blue
- Gold (#B8942A): decorative only, NEVER as text on white (fails WCAG)
- For gold text on white: use --gold-text #8B6914 instead
- Backgrounds: warm ivory #FDFAF6 — NEVER pure white #FFFFFF
- Dark sections: --brand-forest-deep #1C3D2E or --bg-espresso #1E1B17
- Section rhythm: Dark hero → Light products → Warm testimonials → Dark CTA

SECTION STRUCTURE (for landing pages)
1. Hero dark (full-screen, forest gradient bg, white text)
2. Marquee strip (social proof logos/stats, border top/bottom)
3. Light section (products/benefits, bg-parchment)
4. Warm section (testimonials, bg-warm gradient)
5. Dark CTA (urgency + countdown + trust signals)

COMPONENTS
- All buttons: border-radius 9999px (pill shape)
- Cards: border-radius 32px (--r-xl), hover: translateY(-6px)
- Section containers: max-width 1100px, margin auto
- Shadows: warm-tinted rgba(30,27,23,..) — never gray rgba(0,0,0,..)
- Borders: rgba(74,63,53,.12–.40) — never #ddd or #eee

NEUROMARKETING (always include on product/LP pages)
- Scarcity: "Zbývá X kusů" near add-to-cart
- Urgency: Countdown timer for discounts
- Social proof: Star rating + review count in hero
- Anchoring: Show original price struck through next to discounted price
- CTA copy: Loss aversion ("Zajistit si slevu" not "Koupit")
- Trust signals row: 🔒 Bezpečná platba · 🚚 48h · ↩️ 30 dní · ⭐ 4.9/840

MATERIAL TEXTURES (for product cards/panels)
- PVC: light gray crosshatch, subtle grid lines
- WPC: dark wood grain gradient #8B6914→#5A4210 with diagonal lines
- PU Stone: gray gradient #9E9189 with radial highlights (light reflection)

RESPONSIVE BREAKPOINTS
- Mobile first: 480px / 768px / 1024px / 1280px
- Hero: min-height 100vh desktop, auto mobile
- Grid: 1 col mobile → 2 cols 768px → 3 cols 1024px → 4 cols 1280px

ANIMATIONS
- Scroll reveal: opacity 0→1 + translateY(28px→0), threshold 0.08
- Stagger delay: nth-child × 120ms
- Hover spring: cubic-bezier(0.34, 1.56, 0.64, 1)
- CTA hover: translateY(-2px) scale(1.02) + stronger shadow
- Section transitions: clip-path diagonal (polygon 92%/4vw)

WHAT TO AVOID
- Pure black (#000) or pure white (#FFF) backgrounds
- Blue, purple, or cold-toned accents
- Aggressive red CTA buttons
- Generic sans-serif for headlines
- Flat, unshadowed cards
- More than 2 CTAs on one screen
- Centered text for body copy (only for hero/quote)
```

---

## JAK POUŽÍVAT PO NASTAVENÍ

### Příklady promptů které fungují perfektně:

**Landing page:**
```
Vytvoř hero sekci pro landing page produktu "WPC Bambus Ivory".
Použij dark forest hero variantu. Headline: "Bambusový dřevěný 
vzhled. Bez údržby. Navždy." Přidej 3 feature checkmarky, 
2 CTA buttony a floating trust pill se statistikami.
```

**Produktová karta:**
```
Vytvoř produktovou kartu pro "PVC Mramor Bílý, 589 Kč/m²".
Původní cena 749 Kč. Přidej anchoring, scarcity badge 
"Zbývá 8 kusů", hvězdičkové hodnocení 4.8 (124 recenzí),
material texture a hover efekt.
```

**Celá sekce:**
```
Vytvoř testimonials sekci (warm section layout) se dvěma 
recenzemi zákazníků a stats strip: 2400+ realizací, 98% 
spokojených, 4.9★. Použij design tokeny z Panelora DS.
```

**E-mail banner:**
```
Vytvoř HTML email header pro akci "-20% na WPC panely".
Panelora brand, terracotta CTA, countdown timer placeholder,
dark forest pozadí, gold accent text.
```

---

## RYCHLÝ REFERENČNÍ LIST (pro copy-paste do promptů)

```
Barvy: forest #2A5740 | terracotta CTA #7C3626 | gold dekor #B8942A | ivory bg #FDFAF6
Fonty: Cinzel (nadpisy) | Cormorant Garamond italic (editorial) | Inter (UI)
Radius: pill 9999px | karty 32px | panely 48px
Stín: 0 16px 48px rgba(30,27,23,.12)
Animace: cubic-bezier(0.22,1,0.36,1) ease-out | cubic-bezier(0.34,1.56,0.64,1) spring
USP: "Instalace za 1 den" — klíčová phrase ve všech materiálech
```
