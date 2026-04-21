# PANELORA Design System v3
## Award-winning Edition · 2026

> **Renovace, která promění váš prostor za jediný den.**
> Natural Premium · Warm Authority · Neuromarketing-optimized

**Produkt:** panelora.cz — český e-commerce prodejce PVC, 3D WPC a PU Stone obkladových panelů  
**USP:** Instalace za 1 den bez bourání, bez prachu, bez řemeslníka  
**Cílová skupina:** Čeští majitelé domů 30–55 let renovující koupelnu, kuchyni, obývák nebo exteriér  
**Rozsah:** 30 sekcí · 25+ komponent · CSS-only animace · Plně interaktivní · WCAG 2.1 AA  

---

## Obsah

1. [Design Philosophy](#1-design-philosophy)
2. [Barevný systém](#2-barevný-systém)
3. [Typografický systém](#3-typografický-systém)
4. [Spacing — 8px grid](#4-spacing--8px-grid)
5. [Border Radius](#5-border-radius)
6. [Stíny & Hloubka](#6-stíny--hloubka)
7. [Komponenty](#7-komponenty)
8. [Materiálové textury (CSS)](#8-materiálové-textury-css)
9. [Formuláře & Inputs](#9-formuláře--inputs)
10. [Cenové karty & Pricing](#10-cenové-karty--pricing)
11. [FAQ Accordion](#11-faq-accordion)
12. [Color Usage Matrix](#12-color-usage-matrix)
13. [Pohyb & Animace](#13-pohyb--animace)
14. [Page Layout](#14-page-layout)
15. [Do / Don't](#15-do--dont)
16. [Product Detail Page (E-shop)](#16-product-detail-page-e-shop)
17. [Search · Filter · Product Grid](#17-search--filter--product-grid)
18. [Neuromarketing E-shop Patterns](#18-neuromarketing-e-shop-patterns)
19. [Hero Varianty — Landing Page](#19-hero-varianty--landing-page)
20. [Text Animace & Visual Accents](#20-text-animace--visual-accents)
21. [Section Rhythm Guide + Clip-path](#21-section-rhythm-guide--clip-path)
22. [Marquee Logo Strip](#22-marquee-logo-strip)
23. [Before / After Slider](#23-before--after-slider)
24. [Parallax Quote Section](#24-parallax-quote-section)
25. [Ad Templates](#25-ad-templates)
26. [Finální LP CTA Blok](#26-finální-lp-cta-blok)
27. [Scroll Progress + Mobile Nav + Sticky CTA](#27-scroll-progress--mobile-nav--sticky-cta)
28. [Neuromarketing Patterns v2](#28-neuromarketing-patterns-v2)
29. [Pricing Tiers + Decoy Effect](#29-pricing-tiers--decoy-effect)
30. [Accessibility Audit — WCAG 2.1 AA](#30-accessibility-audit--wcag-21-aa)
31. [CSS Export — Custom Properties](#31-css-export--custom-properties)
32. [CSS Classes Reference](#32-css-classes-reference)
33. [JavaScript Komponenty](#33-javascript-komponenty)

---

## 1. Design Philosophy

> *Proč každé rozhodnutí vypadá takto.*

### 🌿 Přírodní materiálnost
Lesní zeleň jako primární brand barva přímo odkazuje na přírodní materiály (kámen, dřevo, PVC z přírody). Teplé krémové pozadí místo studené bílé evokuje mramor a kámen — přesně to, co Panelora prodává.

### 🎯 Teplá naléhavost
Terakotová CTA (ne agresivní červená) stimuluje akci teplou energií. Psychologicky spojená s hlínou, keramikou a přírodním stavebnictvím. Konvertuje lépe u prémiových produktů než studené barvy.

### ✦ Prémiové signály
Zlatá používána minimalisticky jako "premium indicator". Cormorant Garamond pro editorial text — stejný font jako Hermès a Cartier — nevědomě signalizuje luxusní pozici. Espresso text místo černé = sofistikace.

### Filosofické principy

| Princip | Implementace | Důvod |
|---------|-------------|-------|
| Přírodní materiálnost | Forest green primary, teplé pozadí | Barva odkazuje na materiál který prodáváme |
| Teplá naléhavost | Terracotta CTA místo červené | Přírodní materiál = teplejší psychologická akce |
| Prémiové signály | Cinzel + Cormorant + zlatá střídmě | Stejné fonty jako luxusní brandy |
| Materiálová hloubka | CSS textury bez fotek | Vizuální DNA produktu vždy přítomna |
| Velkorysé mezery | Min. 80px mezi sekcemi | Whitespace = luxus v percepci zákazníka |

---

## 2. Barevný systém

```
Google Fonts import (povinný):
<link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

### Brand Green — Lesní autorita & důvěra

| Token | Hex | Použití |
|-------|-----|---------|
| `--brand-forest-deep` | `#1C3D2E` | Logo, dark hero sections |
| `--brand-forest` | `#2A5740` | Primární brand barva, secondary buttons |
| `--brand-forest-mid` | `#3D7A5C` | Hover stavy, links |
| `--brand-forest-sage` | `#6BA889` | Světlý dekorativní akcent |
| `--brand-forest-pale` | `#E8F2EC` | Zelené tintové pozadí, badges |

### CTA Terracotta — Teplá akce, materiálová energie

| Token | Hex | Použití |
|-------|-----|---------|
| `--cta-terra` | `#7C3626` | Hlavní CTA tlačítko — VŽDY pro primární akci |
| `--cta-hover` | `#963E2B` | Hover stav CTA |
| `--cta-active` | `#5E2A1D` | Active/pressed stav |
| `--cta-pale` | `#F9EDE9` | CTA tint, pozadí urgency sekcí |

**Pravidlo:** Nikdy nepoužívej červenou (`#FF0000`) nebo modrou jako CTA. Terracotta je psychologicky spojena s hlínou a přírodním stavebnictvím — přímý odkaz na materiálový příběh značky.

### Gold Accent — Prémiový signál (používat střídmě)

| Token | Hex | Použití |
|-------|-----|---------|
| `--accent-gold` | `#B8942A` | **Dekorace pouze** — NIKDY jako text na bílé (2.8:1 FAIL) |
| `--accent-gold-light` | `#D4AE4E` | Světlá dekorace |
| `--accent-gold-pale` | `#FBF5E6` | Pale tint pozadí |
| `--gold-text` | `#8B6914` | Gold TEXT na bílém bg — AA 5.1:1 ✓ |
| `--gold-text-on-dark` | `#D4AE4E` | Gold text na tmavém bg — AA 6.2:1 ✓ |

### Backgrounds — Teplá neutrální stupnice

| Token | Hex | Použití |
|-------|-----|---------|
| `--bg-ivory` | `#FDFAF6` | Hlavní pozadí stránek — NIKDY čistá bílá |
| `--bg-cream` | `#F7F1E8` | Alternativní sekce, karty |
| `--bg-parchment` | `#F2EBD9` | Editorial sekce |
| `--bg-sand` | `#EEE4D4` | Produktové dlaždice |
| `--bg-warm` | `#EAE0CF` | Warm sekce |
| `--bg-warm-stone` | `#E4D5C1` | Silnější separator |
| `--bg-linen` | `#D4C0A8` | Nejsilnější neutrál |
| `--bg-forest` | `#2A5740` | Tmavá brand sekce |
| `--bg-espresso` | `#1E1B17` | Nejtmavší sekce |
| `--bg-deep` | `#100E0C` | Footer, modal overlay |

**Filosofie:** Teplá slonová kost místo studené bílé = luxusní vnímání. Každý krok je čitelný jako oddělená vrstva/sekce.

### Text — Teplá espresso škála

| Token | Hex | Kontrast | Použití |
|-------|-----|----------|---------|
| `--text-primary` | `#1E1B17` | 16.5:1 AAA | Nadpisy, hlavní obsah |
| `--text-secondary` | `#4A3F35` | 9.1:1 AAA | Perex, popisky |
| `--text-muted` | `#6B5F56` | 4.6:1 AA | Metadata, labely |
| `--text-faint` | `#7A6E64` | 3.9:1 AA-Large | Placeholdery |
| `--text-disabled` | `#A89D94` | 2.5:1 ❌ | **Pouze disabled stav — NIKDY pro čitelný text** |
| `--text-on-dark` | `#F7F1E8` | — | Text na tmavém pozadí |
| `--text-on-dark-soft` | `rgba(247,241,232,.72)` | — | Soft text na tmavém |
| `--sage-text` | `#3D7A5C` | 5.4:1 AA | Sage zelený text na bílém bg |

**Filosofie:** Espresso (`#1E1B17`) místo čisté černé = teplejší, luxusnější. Všechny prémiové brandy (Hermès, Aesop) se vyhýbají `#000000`.

### Borders

| Token | Hodnota | Použití |
|-------|---------|---------|
| `--border-subtle` | `rgba(74,63,53,.12)` | Jemný oddělovač |
| `--border-light` | `rgba(74,63,53,.15)` | Lehký border |
| `--border-medium` | `rgba(74,63,53,.22)` | Standardní border |
| `--border-strong` | `rgba(74,63,53,.40)` | Silný border |
| `--border-forest` | `rgba(42,87,64,.25)` | Zelený border |
| `--border-gold` | `rgba(184,148,42,.35)` | Zlatý border |

---

## 3. Typografický systém

### Tři rodiny, každá s jasnou rolí

#### Display / Logo / Nadpisy — Cinzel
```
font-family: 'Cinzel', 'Trajan Pro', Georgia, serif;
--font-display
```
**Charakter:** Římské nápisy, věčnost, klasická architektura. Říká: *"trvá generace."*  
**Psychologie:** Podvědomě asociuje s trvalostí, řemeslnictvím a prémiovou kvalitou — ideální pro renovaci.  
**Použití:** Logo PANELORA, H1 hero, H4 product names, eyebrow labels  
**Nikdy:** Tělo textu pod 16px, lowercase pro logo

#### Editorial / Sekce / Perex — Cormorant Garamond
```
font-family: 'Cormorant Garamond', 'Georgia', serif;
--font-editorial
```
**Charakter:** Módní domy, editorial luxus. Hermès a Cartier používají podobné serify.  
**Psychologie:** Přidává literární sofistikaci a luxusní kvalitu k textovým sekcím.  
**Použití:** H2–H3 editorial nadpisy, perex/lead text, testimonials, quotes  
**Styl:** Vždy font-style: italic pro plný efekt, weight 300 (light)

#### UI / Tělo / Tlačítka — Inter
```
font-family: 'Inter', system-ui, -apple-system, sans-serif;
--font-ui
```
**Charakter:** Moderní, čitelný, neutrální. Kotví UI ve skutečnosti.  
**Použití:** Tělo textu, tlačítka, labely, navigace, formuláře, ceny, metadata

### Typová škála (Modular Scale 1.25 — Major Third)

| Token | Velikost | Font | Weight | Použití |
|-------|---------|------|--------|---------|
| `--text-2xs` | 10px | Inter | 700 | Právní text, mikrodetaily |
| `--text-xs` | 12px | Inter | 600 | Labely, meta, eyebrow |
| `--text-sm` | 14px | Inter | 400–600 | Sekundární UI, caption |
| `--text-base` | 16px | Inter | 400 | Tělo textu, UI default |
| `--text-md` | 18px | Inter/Cormorant | 300–500 | Perex, větší UI |
| `--text-lg` | 20px | Cormorant | 300 | Zvýrazněný perex, lead text |
| `--text-xl` | 24px | Cinzel | 600 | Malé nadpisy, H4 |
| `--text-2xl` | 30px | Cinzel | 600 | H4 sekce, product names |
| `--text-3xl` | 38px | Cormorant | 400 italic | H3 editorial |
| `--text-4xl` | 48px | Cormorant | 400 italic | H2 editorial |
| `--text-5xl` | 60px | Cinzel | 600 | H1 desktop sub |
| `--text-6xl` | 76px | Cinzel | 500 | H1 hero |
| `--text-7xl` | 96px | Cinzel | 600 | Mega display |

### Typografické tokeny

```css
/* Font weights */
--weight-light:    300;
--weight-regular:  400;
--weight-medium:   500;
--weight-semibold: 600;
--weight-bold:     700;

/* Line heights */
--leading-none:    1.0;   /* display, hero */
--leading-tight:   1.1;   /* display, hero h1 */
--leading-snug:    1.25;  /* nadpisy */
--leading-normal:  1.4;   /* editorial tělo */
--leading-relaxed: 1.6;   /* UI tělo */
--leading-loose:   1.8;   /* delší texty */

/* Letter spacing */
--tracking-tighter: -2px;
--tracking-tight:   -1px;
--tracking-normal:   0px;
--tracking-wide:     1px;
--tracking-wider:    2px;
--tracking-widest:   4px;   /* Cinzel logo pouze */
--tracking-caps:     0.08em; /* uppercase labels */
```

### Typografická hierarchie — příklady

```
H1 Hero:         Cinzel 76px, weight 500, tracking 4px, leading 1.0
H1 Sub:          Cinzel 60px, weight 600, tracking -1px, leading 1.1
H2 Editorial:    Cormorant 48px, italic, weight 400, leading 1.25
H3 Sekce:        Cormorant 38px, italic, weight 400, leading 1.25
H4 Produkt:      Cinzel 30px, weight 600, leading 1.25
Eyebrow Label:   Inter 11px, weight 700, uppercase, tracking 0.18em
Perex/Lead:      Cormorant 20px, italic, weight 300, leading 1.7
UI Body:         Inter 16px, weight 400, leading 1.6
Caption/Meta:    Inter 12–14px, weight 500–600
```

---

## 4. Spacing — 8px grid

**Principy:** Velkorysé mezery = prémiová percepce. Min. 80px (`--sp-20`) mezi hlavními sekcemi. Whitespace je luxus.

```css
--sp-1:   4px;   /* ikony, micro gap */
--sp-2:   8px;   /* tight padding, gap mezi labelem a hodnotou */
--sp-3:  12px;   /* inline, badge padding */
--sp-4:  16px;   /* základní UI jednotka */
--sp-5:  20px;   /* mírně větší gap */
--sp-6:  24px;   /* card body padding, section gap */
--sp-8:  32px;   /* container padding */
--sp-10: 40px;   /* section between components */
--sp-12: 48px;   /* page section header */
--sp-16: 64px;   /* section vertical padding */
--sp-20: 80px;   /* hero vertical, major sections */
--sp-24: 96px;   /* hero generous, full-page sections */
--sp-32: 128px;  /* page-level mega spacing */
--sp-40: 160px;  /* maximum luxury spacing */
```

---

## 5. Border Radius

**Principy:** 7 záměrných hodnot místo chaotických 14 z v1. Každá hodnota má jasnou hierarchii použití.

| Token | Hodnota | Použití |
|-------|---------|---------|
| `--r-xs` | 4px | Tagy, chip, mikro elementy |
| `--r-sm` | 8px | Badges, input pole, malé ikony |
| `--r-md` | 16px | CTA tlačítka, malé karty |
| `--r-lg` | 24px | Střední karty, panely |
| `--r-xl` | 32px | Velké karty, hero bloky |
| `--r-2xl` | 48px | Cover bloky, velké sekce |
| `--r-full` | 9999px | Navigace, pill buttons, ghost buttons |

---

## 6. Stíny & Hloubka

**Principy:** Teplé espresso tóny místo studených šedých. Nikdy `rgba(0,0,0,...)` — vždy `rgba(30,27,23,...)`. Vrstvené stíny = hloubka a materialita.

```css
--shadow-xs:     0 1px 3px rgba(30,27,23,.06),
                 0 1px 2px rgba(30,27,23,.04);
--shadow-sm:     0 2px 8px rgba(30,27,23,.08),
                 0 1px 3px rgba(30,27,23,.05);
--shadow-md:     0 8px 24px rgba(30,27,23,.10),
                 0 2px 8px rgba(30,27,23,.06),
                 inset 0 1px 0 rgba(255,255,255,.50);
--shadow-lg:     0 16px 48px rgba(30,27,23,.12),
                 0 6px 16px rgba(30,27,23,.07);
--shadow-xl:     0 24px 64px rgba(30,27,23,.14),
                 0 8px 24px rgba(30,27,23,.08);
--shadow-2xl:    0 40px 80px rgba(30,27,23,.18),
                 0 12px 32px rgba(30,27,23,.10);
--shadow-forest: 0 8px 32px rgba(28,61,46,.20),
                 0 2px 8px rgba(28,61,46,.12);
--shadow-cta:    0 8px 32px rgba(124,54,38,.28),
                 0 2px 8px rgba(124,54,38,.15);
--shadow-cta-hover: 0 16px 48px rgba(124,54,38,.40),
                    0 6px 16px rgba(124,54,38,.20);
```

| Token | Kdy použít |
|-------|-----------|
| `--shadow-xs` | Inline karty, jemné oddělení |
| `--shadow-sm` | Karty v klidu, navbary |
| `--shadow-md` | Navigace, panely (+ inset highlight) |
| `--shadow-lg` | Hover stav karet |
| `--shadow-xl` | Modály, dropdowns |
| `--shadow-2xl` | Hero bloky, full-screen prvky |
| `--shadow-forest` | Zelené karty, forest sekce |
| `--shadow-cta` | CTA tlačítka výchozí stav |
| `--shadow-cta-hover` | CTA hover stav |

---

## 7. Komponenty

### Navigace — Floating pill (frosted glass)

```
Pozadí: rgba(253,250,246,.88) + backdrop-filter: blur(20px)
Border: 1px solid rgba(74,63,53,.10)
Border-radius: --r-2xl (48px)
Shadow: --shadow-md
Position: sticky top: 24px
```

**Složky:**
- Logo: Cinzel 18px weight 600, letter-spacing 0.12em, color `--brand-forest`
- Nav links: Inter 14px, weight 500, border-radius `--r-pill`, hover bg `--bg-cream`
- CTA button: `--cta-terra` background, border-radius `--r-pill`, `--shadow-cta`

### Tlačítka — Kompletní systém

| Varianta | Pozadí | Radius | Psychologie | Použití |
|----------|--------|--------|-------------|---------|
| **Primary CTA** | `#7C3626 → #963E2B` | `--r-md` (16px) | Teplá naléhavost, přírodní materiál | Hlavní konverzní akce |
| **Secondary** | transparent + forest border | `--r-md` (16px) | Příroda, důvěra, 2. volba | Alternativní akce |
| **Ghost** | rgba white 12% | `--r-pill` | Frosted glass, moderní, prémiový | Na tmavém/foto bg |
| **Nav Pill** | transparent / cream | `--r-pill` | Přátelský, moderní, přístupný | Navigace, filtry, tagy |

```css
/* Hover chování */
.btn-cta:hover {
  background: var(--cta-hover);
  transform: translateY(-2px) scale(1.02);
  box-shadow: var(--shadow-cta-hover);
}
/* NIKDY: scale > 1.05, rotate, translateY dolů */
```

### Hero sekce

**Složení:**
1. Eyebrow label — Inter 11px, 700, uppercase, tracking 0.18em, `--brand-forest-mid`
2. H1 — Cinzel clamp(3rem, 8vw, 6.5rem), weight 600, leading 1.0, letter-spacing -0.02em
3. Perex — Cormorant italic 1.15–1.5rem, weight 300, leading 1.7, color `--text-secondary`
4. CTA row — Primary + Ghost button, gap `--sp-4`
5. Stats strip — Cinzel numbers + Inter labels, 4 KPI v řadě
6. Scroll indicator — linka + "scroll" label

**Animace při load:**
```
eyebrow:  fade-in 0.8s delay 0s
H1:       lp-fade-up 1s ease-out delay 0.15s
perex:    lp-fade-up 1s ease-out delay 0.3s
CTA row:  lp-fade-up 1s ease-out delay 0.45s
stats:    fade-in 1s delay 0.8s
```

### Produktové karty — 3 varianty

**Standard karta:**
```
background: white
border-radius: --r-xl (32px)
border: 1px solid --border-light
shadow: --shadow-sm
hover: translateY(-6px) + --shadow-xl
```

**Dark/Forest karta:**
```
background: linear-gradient(160deg, --brand-forest, --brand-forest-deep)
border: 1px solid rgba(255,255,255,.08)
color: --text-on-dark
```

**Prvky karty (shora dolů):**
1. Badge strip — `--cta-pale` urgency badge + wishlist icon
2. Materiálová textura (CSS) — height 180px, border-radius top
3. Material label — Inter 10px, weight 700, uppercase, tracking
4. Název produktu — Cinzel 18px, weight 600
5. Popis — Inter 14px, `--text-secondary`, leading 1.6
6. Feature badges — pill tags (vodotěsné, exteriér, prémiové)
7. Cena — Inter 20px, weight 700, `--text-primary`
8. CTA — full-width nebo pill button

### Badges & Tagy — kompletní sada

| Typ | Barva | Příklad |
|-----|-------|---------|
| Success/Feature | `--brand-forest-pale` + forest | `✓ Instalace za 1 den` |
| Premium | `--accent-gold-pale` + gold-text | `✦ Prémiová kvalita` |
| Sale/Akce | `--cta-pale` + cta-terra | `🔥 Akce −20 %` |
| Brand | `--brand-forest-pale` + forest | `PANELORA` |
| Neutral | `--bg-sand` + text-muted | `PVC · WPC · Stone` |
| Nature | forest-pale + forest | `🌿 Bez bouracích prací` |
| Dark | espresso + on-dark | na tmavých površích |

### Feature Boxy — USP komunikace

6 standardních USP bloků:

| Icon | Název | Popis |
|------|-------|-------|
| ⚡ | Instalace za 1 den | Bez bourání, bez prachu. Kompletní proměna za méně než 8 hodin. |
| 🛡️ | Životnost 20+ let | Prémiové materiály odolné vodě, nárazu i každodennímu použití. |
| ✦ | Prémiový vzhled | Velkoformátové obklady v desítkách dekorů — mramor, kámen, dřevo. |
| 💧 | 100% vodotěsné | Ideální do koupelen, kuchyní i venkovních prostor. |
| 📐 | Snadná montáž | Systém per-drážka. Zvládne sám i bez zkušeností. |
| 🌿 | Ekologické materiály | Bez formaldehydu, recyklovatelné. CE a REACH certifikace. |

**Layout:** CSS grid 3×2 na desktop, 2×3 na tablet, 1×6 na mobil

### Testimonials

```
Layout: karta na bílém bg, border-radius --r-xl
Star rating: 5 hvězdiček, --accent-gold
Quote: Cormorant italic, 1rem, leading 1.7, --text-secondary
Avatar: 40px kruh, bg --brand-forest-pale (nebo foto)
Jméno: Inter 14px, weight 600, --text-primary
Popis: Inter 12px, --text-muted
```

### Toast Notifikace

| Typ | Ikona | Barva | Příklad |
|-----|-------|-------|---------|
| Success | ✅ | forest-pale | Objednávka #1042 přijata |
| Info/Shipping | 📦 | bg-cream | Balíček odeslán, sledovat |
| Promo | ✦ | gold-pale | Akce −20 %, kód PANELORA20 |
| Error | ✗ | cta-pale | Chyba při zpracování |

**Animace:** `toast-in` — slide ze spodní části + fade, 220ms ease-out. Auto-dismiss po 4s.

---

## 8. Materiálové textury (CSS)

> *CSS Art — vizuální DNA každého produktu bez fotografií*

### PVC — Hladký povrch, světlý
```css
background: linear-gradient(135deg, #e8e4df 0%, #d4cfc9 50%, #c9c3bd 100%);
/* Jemná křížová mřížka přes ::before pseudo-element */
/* Varianta: bílý mramor, antracit, imitace betonu */
/* Kontext: Koupelny · Kuchyně · WC */
```

### 3D WPC — Tmavé dřevěné vlákno
```css
background: linear-gradient(160deg, #8B6914 0%, #6B4F0E 40%, #8B6914 70%, #5A4210 100%);
/* Diagonální dřevěné vlákno přes ::before pseudo-element */
/* Varianta: dub, ořech, bamboo, antik */
/* Kontext: Obývák · Exteriér · Terasa */
```

### PU Stone — Organická kamenná textura
```css
background: linear-gradient(135deg, #9E9189 0%, #7A6E64 35%, #8D8078 60%, #6E625A 100%);
/* Radiální gradienty simulující světelné odrazy kamene */
/* Varianta: béžový pískovník, šedý kvarcit, slate */
/* Kontext: Fasáda · Krbové okolí · Loft */
```

**Pravidla použití:**
- Každý materiál má vlastní CSS identitu — PVC čistá & světlá, WPC tmavá & strukturovaná, PU Stone teplá & organická
- Nikdy nemixuj PVC (světlé) pozadí s WPC (tmavým) kartami na jedné stránce
- Každý materiál má vlastní sekcový kontext
- Vždy `position: relative; overflow: hidden` na kontejneru textury
- `::before` musí mít `pointer-events: none`

---

## 9. Formuláře & Inputs

**Filosofie:** Teplé, přátelské, jasné — snižují friction při nákupu.

### Input spec

```css
border: 1.5px solid var(--border-medium)
border-radius: var(--r-md) /* 16px */
focus ring: 3px rgba(42,87,64,.12) + border: --brand-forest
font: --font-ui 16px regular
padding: 12px 16px
color: --text-primary
background: white
```

### Stavy inputů

| Stav | Border | Ring | Label |
|------|--------|------|-------|
| Default | `--border-medium` | none | `--text-muted` |
| Focus | `--brand-forest` | `rgba(42,87,64,.12) 3px` | `--brand-forest` |
| Success | `--brand-forest-mid` | forest ring | `✓` zelená zpráva |
| Error | `#E53E3E` | red ring | `✗` červená zpráva |
| Disabled | `--border-subtle` | none | `--text-disabled` |

### Select / Dropdown

```
Výchozí option: placeholder v --text-faint, italic
Aktivní option: --text-primary
Šipka: SVG v --text-muted
```

### Checkbox & Radio

```
Unchecked: border --border-medium, bg white
Checked: bg --brand-forest, border --brand-forest, ✓ bílá
Focus: ring 3px rgba(42,87,64,.12)
Border-radius: 4px (checkbox) / 50% (radio)
```

### Formulář layout — příklad "Nezávazná konzultace"

```
1. Vaše jméno (text input)
2. E-mail (email input) — s validací
3. Telefon (tel input) — s validací
4. Zájem o materiál (select)
5. Popis projektu (textarea — min-height 100px)
6. GDPR checkbox — odkaz na podmínky
7. Newsletter checkbox (volitelný)
8. Submit CTA — "Odeslat poptávku →" (full-width)
```

---

## 10. Cenové karty & Pricing

### Standardní pricing karta

```
Layout: 3 karty vedle sebe (grid), střední zvýrazněná
Featured: border --brand-forest, bg forest-pale gradient
Badge "Nejoblíbenější": absolute top: -14px, center
Hover: translateY(-6px) + --shadow-xl
```

**Složení karty:**
1. Material icon/label
2. Název produktu (Cinzel)
3. Cena "od X Kč/m²" (Cinzel číslo, Inter jednotka)
4. Feature list s ✓ checkmarky
5. CTA tlačítko (full-width)

| Produkt | Cena od | Zákazníci |
|---------|---------|-----------|
| PVC Classic | 890 Kč/m² | Koupelny, kuchyně |
| 3D WPC Premium | 1 190 Kč/m² | Obývák, exteriér (Nejoblíbenější) |
| PU Stone Lux | 1 490 Kč/m² | Fasáda, loft, prestiž |

---

## 11. FAQ Accordion

```css
/* Trigger */
border-top: 1px solid --border-subtle
padding: --sp-5 0
font: --font-ui 16px weight 500 --text-primary
cursor: pointer
```

**Chování:**
- Klik otevře odpověď (max-height transition: 0 → auto)
- Zavře všechny ostatní (accordion pattern)
- Ikona: `+` → `×` rotation 45deg při open
- Odpověď: Inter 15px, `--text-secondary`, leading 1.7, padding `--sp-3 0 --sp-5`

**Standardní FAQ otázky (Panelora):**
1. Jak dlouho trvá kompletní instalace? — Průměrná koupelna 4–6h, obývák 6–8h
2. Jsou obklady vhodné do vlhkých prostor? — Ano, PVC a PU Stone 100% vodotěsné
3. Mohu nainstalovat obklady sám? — Ano, systém per-drážka, DIY s PDF + video
4. Jaká je životnost a údržba? — PVC 15+, WPC 20+, PU Stone 25+ let, vlhký hadřík

---

## 12. Color Usage Matrix

### Kontrast kombinace — WCAG 2.1 AA

| Pozadí | text-primary | text-secondary | text-on-dark | brand-forest |
|--------|-------------|----------------|--------------|--------------|
| `bg-ivory` #FDFAF6 | ✓ 16.5:1 AAA | ✓ 9.1:1 AAA | ✗ Fail | ✓ AA |
| `bg-cream` #F7F1E8 | ✓ 15.3:1 AAA | ✓ 8.9:1 AAA | ✗ Fail | ✓ AA |
| `bg-forest` #2A5740 | ✗ Fail | ✗ Fail | ✓ 8.0:1 AAA | ✗ Fail |
| `bg-espresso` #1E1B17 | ✗ Fail | ✗ Fail | ✓ 11.5:1 AAA | ✗ Fail |

**Pravidla:**
- Na světlých pozadích (ivory, cream, sand) → vždy `text-primary` nebo `text-secondary`
- Na tmavých (forest, espresso) → výhradně `text-on-dark` (#F7F1E8)
- Nikdy `text-primary` (#1E1B17) na tmavém bg — kontrast selže WCAG AA
- `brand-gold` (#B8942A) NIKDY jako text na bílém — pro text použij `--gold-text` (#8B6914)

---

## 13. Pohyb & Animace

### Easing funkce

```css
--ease-out:    cubic-bezier(0.22, 1, 0.36, 1);    /* karty, panely, nav */
--ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1); /* CTA hover, scale — mírný překmit */
--ease-modal:  cubic-bezier(0.45, 0, 0.55, 1);    /* modály, page transitions */

--transition-fast: 120ms var(--ease-out);
--transition-ui:   220ms var(--ease-out);
--transition-slow: 380ms var(--ease-out);
```

### Hover pravidla

```css
/* Karty */
hover: translateY(-4px) + --shadow-lg (transition: 220ms ease-out)

/* CTA tlačítka */
hover: translateY(-2px) scale(1.02) + --shadow-cta-hover

/* Nav links */
hover: background fade pouze (--bg-cream)

/* NIKDY */
✗ rotate jakéhokoliv prvku
✗ scale > 1.05
✗ translateY dolů (negativní pohyb narušuje percepci)
```

### Scroll Reveal systém

```css
.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity .7s cubic-bezier(0.22,1,0.36,1),
              transform .7s cubic-bezier(0.22,1,0.36,1);
}
.reveal.revealed { opacity: 1; transform: none; }
```

IntersectionObserver: threshold 0.08, rootMargin `0px 0px -40px 0px`

### Stagger animace

```css
.lp-stagger > *:nth-child(1) { transition-delay: 0s; }
.lp-stagger > *:nth-child(2) { transition-delay: .12s; }
.lp-stagger > *:nth-child(3) { transition-delay: .24s; }
.lp-stagger > *:nth-child(4) { transition-delay: .36s; }
.lp-stagger > *:nth-child(5) { transition-delay: .48s; }
.lp-stagger > *:nth-child(6) { transition-delay: .60s; }
```

### CSS Keyframes

```css
@keyframes fade-up        { from { opacity:0; transform:translateY(32px); } to { opacity:1; transform:none; } }
@keyframes shimmer-text   { from { background-position: -200% center; } to { 200% center; } }
@keyframes marquee-scroll { from { transform: translateX(0); } to { translateX(-50%); } }
@keyframes pulse-dot      { 0%,100% { opacity:1; transform:scale(1); } 50% { opacity:.6; scale(1.3); } }
@keyframes skeleton-shimmer { 0% { bg-pos: -200%; } 100% { bg-pos: 200%; } }
@keyframes orb-float-1    { 0%,100% { transform:translate(0,0) scale(1); } 50% { translate(30px,-20px) scale(1.05); } }
@keyframes toast-in       { from { opacity:0; transform:translateY(20px) scale(.95); } }
@keyframes lp-clip-reveal { from { clip-path: inset(0 100% 0 0); } to { inset(0 0% 0 0); } }
@keyframes accent-line-grow { from { transform: scaleX(0); } to { scaleX(1); } }
@keyframes glitch-1/2     { clip-path + translateX distortion efekt }
@keyframes page-fade-in/out { opacity + translateY page transitions }
```

---

## 14. Page Layout

### Mřížka systém

```css
.grid-2 { grid-template-columns: repeat(2,1fr); }
.grid-3 { grid-template-columns: repeat(3,1fr); }
.grid-4 { grid-template-columns: repeat(4,1fr); }

/* Responsive breakpoints */
@media (max-width: 480px)  { .grid-2 → 1fr; }
@media (max-width: 768px)  { .grid-3 → repeat(2,1fr); }
@media (max-width: 1024px) { .grid-4 → repeat(2,1fr); }
@media (max-width: 640px)  { .grid-2, .grid-3, .grid-4 → 1fr; }
```

### Breakpoints

| Breakpoint | Hodnota | Popis |
|-----------|---------|-------|
| Mobile | 480px | Základní mobilní layout |
| Tablet | 768px | Tablet/phablet |
| Desktop | 1024px | Standardní desktop |
| Wide | 1280px | Široký desktop |
| Max width | 1100–1160px | Maximální šířka obsahu |

### Typická stránková struktura

```
1. Sticky navbar (frosted glass pill)
2. Hero sekce (100vh)
3. Stats strip (4 KPI)
4. Feature boxy (3×2 grid)
5. Produktové karty (3-column grid)
6. Testimonials (2-column)
7. Pricing (3 tiers)
8. FAQ Accordion
9. CTA sekce (dark bg)
10. Footer
```

---

## 15. Do / Don't

### ✅ DO — Typografie
- Cinzel pro H1/H4/Logo — velká písmena, letter-spacing 4px, weight 500. Přírodní autorita, věčnost.
- Cormorant pro perex a H2 — italic, light 300, velikost 20–48px. Editorial luxus.
- Inter pro UI, tlačítka, labely — weight 400–700, čistý a čitelný.

### ❌ DON'T — Typografie
- Nepoužívej Cinzel na tělo textu — čitelnost pod 16px klesá, serif smíchaný s body textem působí chaoticky.
- Nepoužívej více než 3 font rodiny — čtvrtý font ničí konzistenci.
- Nepíš Cinzel lowercase — font je navržen pro kapitálky.

### ✅ DO — Barvy
- Terakota CTA (#7C3626) pro primární akce — jedna hlavní akce na stránce.
- Forest green pro brand elementy — logo, ikony, eyebrow labely, secondary buttons.
- Gold střídmě pro prémiové signály — max 1–2× na stránce.

### ❌ DON'T — Barvy
- Nepoužívej forest green jako CTA — psychologicky působí jako brand/info barva. Konverze klesá.
- Nepřeháněj zlatou — při overuse ztrácí prémiový signál smysl.
- Nepouži text-primary (#1E1B17) na tmavém bg — kontrast selže WCAG AA.
- Nikdy čistě bílé (#FFF) pozadí — narušuje teplou harmonii palety.

### ✅ DO — Spacing & Layout
- Velkorysé mezery = prémiová percepce — min. 80px mezi hlavními sekcemi.
- Zaoblené rohy konzistentně — karty r-xl (32px), tlačítka r-md (16px), nav r-pill. Hierarchie je záměrná.
- Hover vždy translateY nahoru — karty -4px, CTA -2px. Nikdy dolů.

### ❌ DON'T — Spacing & Layout
- Nepoužívej random border-radius — jen 7 záměrných hodnot.
- Neskládej CTA vedle CTA — jedna primární akce na section.
- Nepoužívej studené šedé stíny — rgba(30,27,23,.) vždy, ne rgba(0,0,0,.).
- Nikdy scale > 1.05 — přehnané zvětšení na hover.

---

## 16. Product Detail Page (E-shop)

### Breadcrumb navigace

```
Panelora › 3D WPC obklady › Tmavé dekory › WPC-307 Tmavý dub 3D
Separator: › (chevron), barva --text-muted
Aktuální: --text-primary, bez odkazu
Hover: --brand-forest
```

### Layout (2 sloupce)

**Galerie (levá část):**
- Hlavní obrázek/textura — velká, border-radius `--r-xl`
- Badge overlay: `-20%` urgency pill + wishlist icon
- Thumbnails: 4 miniatury pod hlavním obrázkem
- Zoom na hover: scale 1.02 s transition

**Info panel (pravá část):**
1. Material label + collection name (Inter uppercase, `--text-muted`)
2. Název produktu (Cinzel 28px, weight 600)
3. Popis produktu (Inter 14px, `--text-secondary`)
4. Star rating + počet recenzí + "Ověřeno" badge
5. **Anchoring cena:** přeškrtnutá původní cena → aktuální cena + "Ušetříte X Kč"
6. **Scarcity:** "Pouze X m² skladem · 3 zákazníci si ho prohlížejí právě teď"
7. **Urgency timer:** "Akce končí za HH:MM:SS"
8. Výběr dekoru (barevné chipsety)
9. Výběr délky (60/120/180/240 cm)
10. Quantity picker (−/+/ks)
11. "🛒 Přidat do košíku" CTA (full-width, terracotta)
12. Secondary akce: wishlist + "Vypočítat potřebné množství"
13. **Trust badges:** Doprava zdarma · Vrácení 30 dní · Bezpečná platba · Záruka 5 let

### Trust Badges

| Icon | Nadpis | Detail |
|------|--------|--------|
| 🚚 | Doprava zdarma | Od 3 000 Kč · DPD/PPL · do 3 dnů |
| ↩️ | Vrácení 30 dní | Bez udání důvodu · Celý obal |
| 🔒 | Bezpečná platba | SSL · Visa · Mastercard · PayPal |
| 🛡️ | Záruka 5 let | Certifikace CE · REACH · ISO |

---

## 17. Search · Filter · Product Grid

### Search Bar

```
Tvar: pill (border-radius 9999px)
Pozadí: rgba(255,255,255,.85) + backdrop-filter blur(16px)
Border: 1px solid --border-light
Icon: 🔍 vlevo
Placeholder: Inter 14px italic --text-faint
```

### Filter Sidebar

Sekce filtrů:
- **Materiál:** 3D WPC (24) · PVC (31) · PU Stone (18) — checkbox
- **Použití:** Interiér · Exteriér · Fasáda · Koupelna — checkbox
- **Cena za m²:** Range slider 890–1800 Kč
- **Barevnost:** Tmavé tóny · Světlé tóny · Přírodní — checkbox
- Reset button: "Resetovat filtry" — ghost variant

### Product Grid

```
Layout: 3 sloupce (1024px+), 2 sloupce (768px), 1 sloupec (mobile)
Sort bar: "Nalezeno 24 produktů" + sort dropdown (Nejprodávanější/Cena/Novinky)
Gap: --sp-5
```

**Skeleton loading stav:**
```css
background: linear-gradient(90deg, --bg-sand 25%, --bg-warm-stone 50%, --bg-sand 75%);
background-size: 200% 100%;
animation: skeleton-shimmer 1.5s ease-in-out infinite;
```

### Pagination

```
Pill buttons: 40×40px, border-radius --r-md
Active: bg --brand-forest, color white
Hover: bg --bg-cream, border --border-medium
Prev/Next: šipka + text, padding 0 --sp-4
```

---

## 18. Neuromarketing E-shop Patterns

### Social Proof Toast (Live Purchase Popup)

Rotující notifikace každých 6–8s:
```
Avatar: 40px kruh, inicializace nebo emoji
Jméno + město (CZ flag)
Akce: "právě koupila / si prohlíží / přidala do košíku"
Produkt: tučně zvýrazněný
Čas: "před X minutami / právě teď"
```

**Psychologie:** Sociální důkaz aktivuje tribal instinct — "ostatní to dělají = je to bezpečné". Nikdy nezobrazovat při page load, počkat min. 5s.

### Mini Cart — slide-in panel

```
Trigger: klik na košík ikonu v navbar
Animace: translateX(100% → 0), 300ms ease-out
Overlay: rgba(0,0,0,.4) backdrop
```

Složení:
1. Header "🛒 Váš košík (3 položky)"
2. Položky: produkt, varianta, množství, cena, × smazat
3. **Reciprocity trigger:** "🎁 Přidejte ještě X Kč a máte dopravu zdarma!"
4. Celkem bez dopravy
5. "Pokračovat k platbě →" — full-width CTA
6. "Upravit košík" — text link

### FOMO Live Counter

```css
.fomo-strip { červená pulsující tečka + číslo + text }
/* Varianty: */
"47 lidí si právě prohlíží tuto stránku" (light)
"23 lidí si tento produkt přidalo dnes"  (dark hero)
"Zbývá jen 3 kusy na skladě"              (scarcity)
```

JS: číslo fluktuuje ±2–5 každých 4s pro věrohodnost.

### Loss Aversion Copy

| ❌ Slabé | ✅ Silné (loss aversion) |
|----------|------------------------|
| „Přidat do košíku" | „Zajistit si slevu -20 %" |
| „Koupit" | „Ušetřit 178 Kč · koupit nyní" |
| „Objednat" | „Naplánovat renovaci dnes" |
| „Více informací" | „Vzít vzorek zdarma (bez závazků)" |

**Principl (Kahneman):** Ztráta 100 Kč bolí 2× více než zisk 100 Kč. Loss aversion CTA konvertuje o 15–25 % lépe.

---

## 19. Hero Varianty — Landing Page

### Hero A: Full-screen Dark (Homepage)

```css
min-height: 100vh
background: linear-gradient(145deg, #1C3D2E 0%, #0f2319 60%, #1a1a0e 100%)
Mesh overlay: 2× radial-gradient (forest + gold)
Grid pattern: rgba(255,255,255,.04) 1px grid, 80px size
```

**Složení (stagger animace):**
1. Eyebrow badge — gold border pill + pulse dot
2. H1 — Cinzel clamp(3rem, 8vw, 6.5rem), bílý, `em` tag = shimmer-text-light
3. Perex — Cormorant italic, rgba(255,255,255,.65)
4. CTA row — terracotta primary + ghost secondary
5. Trust pills — frosted glass, avatary + hodnocení/doprava
6. Scroll indicator — linka + "scroll" text

### Hero B: Split-screen (Produktová LP)

```
Layout: grid 1fr 1fr (→ 1fr na mobile, min-height 100vh)
Levá část: bg-cream, textový obsah
Pravá část: forest gradient, materiálová textura/visual
Dělící linka: 1px linear-gradient (transparent → gold → transparent)
```

**Levá část obsahuje:** eyebrow → H1 (může obsahovat .lp-shimmer-text) → popis → feature checkmarky → CTA

### Hero C: Centered Minimal (Brand/About)

```
bg: bg-parchment
radial-gradient overlay: rgba(42,87,64,.06)
text-align: center
```

**Složení:** overline → Cinzel H1 (em = italic Cormorant) → gold accent line → italic perex → tag pills → CTA

---

## 20. Text Animace & Visual Accents

### Shimmer Gradient Text

```css
/* Na tmavém pozadí */
.lp-shimmer-text {
  background: linear-gradient(120deg, #2A5740 0%, #B8942A 30%, #3D7A5C 50%, #B8942A 70%, #2A5740 100%);
  background-size: 200% auto;
  -webkit-background-clip: text;
  animation: shimmer-text 4s linear infinite;
}

/* Na světlém pozadí */
.lp-shimmer-text-light {
  /* bílá → gold → e8d5a0 → gold → bílá */
  animation: shimmer-text 3.5s linear infinite;
}
```

### Clip-path Reveal

```css
.lp-clip-reveal { clip-path: inset(0 100% 0 0); transition: clip-path 1s ease-out; }
.lp-clip-reveal.revealed { clip-path: inset(0 0% 0 0); }
```

### Visual Accent System

```css
.lp-accent-line        { width: 64px; height: 2px; background: linear-gradient(90deg, --brand-gold, transparent); transform-origin: left; }
.lp-accent-line-center { width: 48px; margin: auto; gradient: transparent → gold → transparent; }
.lp-dot-grid           { background-image: radial-gradient(circle, --border-light 1px, transparent 1px); background-size: 28px 28px; }
```

### Eyebrow + Accent Line Pattern

```
[zlatá linka 64px]
NAŠE PRODUKTY        ← Inter 11px, uppercase, gold, tracking 0.18em
Materiály pro každý styl  ← Cinzel 1.8rem, weight 600
```

### 3D Card Tilt (JS)

```javascript
/* mousemove na .card-3d */
card.style.transform = `perspective(800px) rotateY(${x*14}deg) rotateX(${-y*14}deg) scale3d(1.04,1.04,1.04)`;
/* .card-3d-shine radial-gradient sleduje kurzor */
```

### Word-by-word Reveal

```html
<h2 class="lp-word-reveal reveal">
  <span class="word">Renovace</span>
  <span class="word"> která </span>
  ...
</h2>
```
JS: `setTimeout(() => word.style opacity/transform, i * 80ms)`

---

## 21. Section Rhythm Guide + Clip-path

### Doporučené pořadí sekcí na LP

| Pořadí | Typ | CSS třída | Psychologický efekt |
|--------|-----|-----------|---------------------|
| 1 | Dark Hero | `.sr-dark` | Imprezia · Autorita · Wow |
| 2 | Marquee Strip | — | Důvěra · Loga · Social proof |
| 3 | Light — Produkty/výhody | `.sr-light` | Racionalita · Přehlednost |
| 4 | Warm — Testimonials | `.sr-warm` | Emoce · Identifikace zákazníka |
| 5 | Dark CTA — Urgency | `.sr-dark` | Konverze · Akce · Scarcity |

### Clip-path Přechody

```css
.sr-clip-down { clip-path: polygon(0 0, 100% 0, 100% 92%, 0 100%); margin-bottom: -4vw; }
.sr-clip-up   { clip-path: polygon(0 4vw, 100% 0, 100% 100%, 0 100%); margin-top: -4vw; padding-top: calc(80px + 4vw); }
```

Kombinace `sr-clip-down` na dark sekci + `sr-clip-up` na light sekci = plynulý diagonální přechod.

### Sekční třídy

```css
.sr-dark    { background: linear-gradient(160deg, --brand-forest-deep, #0a1510); color: white; padding: 80px 32px; }
.sr-light   { background: --bg-parchment; padding: 80px 32px; }
.sr-warm    { background: linear-gradient(160deg, --bg-warm-dark, --bg-warm); padding: 80px 32px; }
.sr-accent  { background: linear-gradient(135deg, --brand-forest-pale, rgba(184,148,42,.08)); padding: 64px 32px; }
```

---

## 22. Marquee Logo Strip

```css
.marquee-wrap  { overflow: hidden; border-top/bottom: 1px solid --border-light; }
.marquee-track { display: flex; width: max-content; animation: marquee-scroll 28s linear infinite; }
.marquee-track:hover { animation-play-state: paused; }
.marquee-item  { padding: 16px 32px; font: Inter 13px 600 uppercase, letter-spacing .08em; color: --text-faint; }
```

**Obsah (duplikovat pro seamless loop):**
```
🏆 Bydlení & Renovace · 📐 Stavba & Interiér · 🌿 EkoDesign Award · 
🇨🇿 Made in CZ · 🏠 Ideal Home CZ · ⭐ Top Produkt 2025 · 🔨 Dům & Zahrada · 💎 Premium Partner
```

**Stat strip varianta:**
```
2 400+ realizací · 98% spokojených · 4.9★ hodnocení · 48 h dodání · 1 den instalace · 10 let záruka
```

---

## 23. Before / After Slider

```css
.ba-slider { position: relative; overflow: hidden; cursor: col-resize; aspect-ratio: 16/9; }
.ba-after  { position: absolute; inset: 0; /* forest gradient bg */ }
.ba-before { position: absolute; inset: 0; overflow: hidden; width: 50%; /* JS controls */ border-right: 3px solid white; }
.ba-handle { position: absolute; left: 50%; width: 3px; background: white; /* centered handle button */ }
```

**JS interakce:**
```javascript
mousedown/mousemove/mouseup → updateSlider(clientX)
touchstart/touchmove/touchend → updateSlider(touch.clientX)
// Omezení: min 5%, max 95%
```

**Neuromarketing hodnota:** Before/After slider aktivuje vizuální kortex a imaginaci — zákazník si mentálně promítá výsledek do vlastního prostoru. Zvyšuje konverzní míru o **15–30 %** oproti statickým fotkám.

---

## 24. Parallax Quote Section

```css
.lp-parallax { background: --brand-forest-deep; padding: 96px 32px; overflow: hidden; }
.lp-parallax-bg { position: absolute; inset: -20%; /* mesh gradient */ will-change: transform; }
/* JS scroll: bg.style.transform = translateY(${progress * 60}px) */

.lp-parallax-quote { font-family: --font-editorial; font-style: italic; font-size: clamp(1.5rem,3.5vw,2.6rem); color: rgba(255,255,255,.9); }
```

**Příklad citátu:**
> „Věříme, že krásné bydlení by nemělo být výsadou jen těch, kdo mají čas a prostředky na rozsáhlou rekonstrukci. S Panelora to zvládnete za jediný den — sami, s hrdostí."

---

## 25. Ad Templates

### Instagram Story 9:16 (1080×1920)

```
.ad-story { width: 240px; aspect-ratio: 9/16; border-radius: 24px; }
Pozadí: forest deep gradient + radial green glow
```

**Složení (shora dolů):**
1. Logo (Cinzel bílý + gold span)
2. Vizuál produktu (CSS textura panel)
3. Claim: "Renovace za **1 den.**" (Cinzel 20px, em = gold)
4. Sub: Cormorant italic, rgba bílá
5. CTA pill: "Vybrat materiál →" (terracotta, full-width)

### Facebook/Instagram Square 1:1 (1080×1080)

```
.ad-square { width: 280px; aspect-ratio: 1/1; border-radius: 16px; }
Header: forest green bg (logo + badge "Akce -20%")
Body: bg-parchment (claim + features + CTA)
```

### Google Display Banner 728×90

```
.ad-banner { max-width: 728px; height: 90px; border-radius: --r-md; }
Levá část (forest bg): Logo + tagline
Pravá část (parchment bg): Claim + CTA button
Split: 40/60% grid
```

### Ad Design Pravidla Panelora

**✅ Vždy používat:**
- Číslo „1 den" — klíčová USP
- Cinzel pro brand logo
- Forest green pozadí nebo Terracotta CTA
- Gold akcent pro premium feel
- Konkrétní benefit v titulku (ne vágní „kvalita")
- Material texture jako vizuální prvek

**❌ Nikdy:**
- Čistě červená CTA
- Studená modrá nebo šedá paleta
- Vágní headline „Nejlepší panely"
- Více než 1 CTA na ad
- Komprimované nebo zdeformované logo
- Text pod 12px v displayu

---

## 26. Finální LP CTA Blok

**Pozice:** Vždy poslední sekce před patičkou.

### Složení

```
Pozadí: linear-gradient(160deg, #1C3D2E, #0a1510, #150f08)
Dot grid overlay: rgba(255,255,255,.04)
Mesh radial gradienty
```

1. **Urgency badge** — červená pulsující tečka + "Akce platí do vyprodání zásob"
2. **Shimmer headline** — Cinzel clamp, `.lp-shimmer-text-light` na klíčovém slovu
3. **Perex** — Cormorant italic, rgba bílá, max-width 560px
4. **CTA row** — terracotta primary (velký) + ghost secondary
5. **Countdown timer** — Cinzel čísla (HH:MM:SS) v frosted glass kontejneru
6. **Trust signals row** — 🔒 Bezpečná platba · 🚚 Doprava do 48h · ↩️ 30 dní na vrácení · ⭐ 4.9/840

### Neuromarketing breakdown

| Prvek | Efekt |
|-------|-------|
| Urgency timer | Scarcity mindset — mozek přechází do rozhodovacího módu |
| Shimmer headline | Pohybující gradient přitahuje vizuální pozornost |
| Trust signals | 4 micro-signály snižují kognitivní riziko těsně před konverzí |
| Dark kontrastní bg | Vizuální tečka — jasný konec scrollu = čas jednat |

---

## 27. Scroll Progress + Mobile Nav + Sticky CTA

### Scroll Progress Bar

```css
.scroll-progress { position: fixed; top: 0; left: 0; right: 0; height: 3px; z-index: 9998; }
.scroll-progress-fill { background: linear-gradient(90deg, --brand-forest, --brand-gold, --cta-terra); }
/* JS: width = (scrollY / (docHeight - windowHeight)) * 100% */
```

### Sticky Floating CTA Bar

```css
.sticky-cta-bar {
  position: fixed; bottom: 24px; left: 50%; transform: translateX(-50%);
  background: --brand-forest-deep; border-radius: 9999px;
  backdrop-filter: blur(20px);
  /* Zobrazit po 40% scrollu, skrýt u footeru */
}
```

**Složení:** Text "Sleva -20% · do vyprodání" + CTA button + ✕ dismiss  
**Mobil:** full-width pill, skrýt text, zobrazit jen CTA

### Mobile Navigation Drawer

```css
.mobile-nav-panel {
  position: fixed; right: 0; top: 0; bottom: 0;
  width: min(320px, 85vw);
  transform: translateX(100%);  /* closed */
  transition: transform 400ms cubic-bezier(0.22,1,0.36,1);
}
.mobile-nav-drawer.open .mobile-nav-panel { transform: translateX(0); }
```

**Hamburger animace:**
```css
.open .hamburger-line:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
.open .hamburger-line:nth-child(2) { opacity: 0; width: 0; }
.open .hamburger-line:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }
```

**Složení draweru:** Header (logo + ✕) → Nav links (min. 44px touch target) → Divider → Footer (CTA + secondary link)  
**JS:** Escape key zavírá, overlay click zavírá, `document.body.style.overflow = 'hidden'` při open

---

## 28. Neuromarketing Patterns v2

### Social Proof Toast Notifikace

```javascript
// Rotace každých 8s, první po 5s
toasts = [
  { name: "Jana K. z Prahy",    akce: "zakoupila",        produkt: "WPC Bambus Ivory" },
  { name: "Martin S. z Brna",   akce: "přidal do košíku", produkt: "PU Stone Antique" },
  { name: "Eva P. z Ostravy",   akce: "objednala",        produkt: "PVC Mramor 3m²"  },
  { name: "Tomáš R. z Plzně",   akce: "si prohlíží",      produkt: "3D WPC Dub Sonoma"},
  { name: "Lucie M. z Liberce",  akce: "zakoupila",        produkt: "PVC Beton šedý"  },
]
// Auto-dismiss po 4s
```

**Psychologie:** Tribal instinct — "ostatní to dělají = bezpečné."

### FOMO Live Counter

```css
.fomo-strip { červená tečka (pulse) + číslo + text }
/* Varianty: prohlíží stránku / přidalo dnes / kusů na skladě */
```

JS: `base += delta (±2)` každých 4s, číslo animuje scale(1.2) při změně.

### Anchoring Pricing

```html
<span class="price-original">890 Kč/m²</span>  <!-- přeškrtnuté -->
<span class="price-current">712 Kč</span>
<span class="price-save">🏷 Ušetříte 178 Kč</span>
<span class="price-unit">za m² · min. 2 m²</span>
```

**Principl:** Přeškrtnutá vyšší cena nastaví referenční bod v mozku — aktuální cena pak vypadá jako výhodná koupě.

### Progress Funnel — Zeigarnik Efekt

```
✓ Vybrat materiál → ✓ Přidat do košíku → [3] Zadání adresy → [4] Platba → [5] Hotovo
```

Progress bar zvyšuje dokončení checkout o **20–30 %**. Mozek tíhne k dokončení nedokončených úkolů.

### Loss Aversion Copy

| ❌ Neutrální | ✅ Loss Aversion |
|-------------|-----------------|
| „Přidat do košíku" | „Zajistit si slevu -20 %" |
| „Koupit" | „Ušetřit 178 Kč · koupit nyní" |
| „Objednat" | „Naplánovat renovaci dnes" |
| „Více informací" | „Vzít vzorek zdarma (bez závazků)" |

---

## 29. Pricing Tiers + Decoy Effect

### Tříúrovňová architektura

| Tier | Název | Cena | Cíl |
|------|-------|------|-----|
| 1 | Starter | 499 Kč/m² | Anchor — dělá Premium atraktivním |
| 2 ✦ | **Premium** | ~~799~~ **639 Kč/m²** | **Cíl konverze** — 60–70% zákazníků volí střed |
| 3 | Elite | 989 Kč/m² | Luxus Decoy — dělá Premium ještě lepším |

### Vizuální pravidla pro Featured Tier

```css
.pricing-tier-featured {
  border-color: --brand-forest;
  background: linear-gradient(160deg, --brand-forest-pale, white);
  box-shadow: --shadow-lg;
  transform: /* mírně větší nebo výraznější */
}
.pricing-badge { /* "✦ Nejoblíbenější" absolutně top center */ }
```

### Decoy Effect principl

- **Starter** (levný): Existuje aby Premium vypadal jako "rozumná volba uprostřed"
- **Premium** (cíl): Vizuálně zvýrazněný, badge "Nejoblíbenější", přeškrtnutá cena — 60–70 % zákazníků
- **Elite** (drahý): Dělá Premium atraktivnějším — "za málo navíc dostanu tolik více"

---

## 30. Accessibility Audit — WCAG 2.1 AA

### Kontrast Ratio (opraveno v v3.1)

| Kombinace | Ratio | WCAG | Status |
|-----------|-------|------|--------|
| text-primary na bg-ivory | 16.5:1 | AAA | ✓ |
| text-secondary na bg-cream | 9.1:1 | AAA | ✓ |
| cta-terra na bílé | 8.4:1 | AAA | ✓ |
| bílá na brand-forest | 8.0:1 | AAA | ✓ |
| bílá na forest-deep | 11.5:1 | AAA | ✓ |
| gold-text (#8B6914) na bílé | 5.1:1 | AA | ✓ |
| brand-gold (#B8942A) na bílé | 2.8:1 | ❌ | Pouze dekorativní |
| text-faint (#A89D94) na bílé | 2.5:1 | ❌ | Pouze disabled stav |

### Implementováno

```css
/* Focus visible */
:focus-visible { outline: 3px solid --brand-forest-mid; outline-offset: 3px; }

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
  .marquee-track { animation: none; }
}

/* High contrast mode */
@media (forced-colors: active) {
  .btn, .btn-cta { border: 2px solid ButtonText; }
  .lp-shimmer-text { -webkit-text-fill-color: unset; background: none; }
}

/* Screen reader only */
.sr-only { position: absolute; width: 1px; height: 1px; clip: rect(0,0,0,0); }

/* Skip link */
.skip-link { position: fixed; top: -100%; /* zobrazí se při :focus */ }
```

### Zbývá implementovat

- `aria-label` na všechny ikonové buttony
- `role="region"` + `aria-labelledby` na sekce
- Alt text strategie pro produktové fotky
- Live region (`aria-live`) pro social proof toasty
- Focus trap v mobile nav drawer
- Escape key zavírání modálů/draweru
- Before/After slider klávesnicové ovládání (Arrow keys)
- `prefers-color-scheme` dark mode tokeny

---

## 31. CSS Export — Custom Properties

```css
/* PANELORA Design System v3 — kompletní :root export
   Google Fonts: Cinzel + Cormorant Garamond + Inter    */

:root {

  /* BRAND GREEN */
  --brand-forest-deep:   #1C3D2E;
  --brand-forest:        #2A5740;
  --brand-forest-mid:    #3D7A5C;
  --brand-forest-sage:   #6BA889;
  --brand-forest-pale:   #E8F2EC;

  /* CTA TERRACOTTA */
  --cta-terra:           #7C3626;
  --cta-primary:         #7C3626;
  --cta-hover:           #963E2B;
  --cta-active:          #5E2A1D;
  --cta-pale:            #F9EDE9;

  /* GOLD ACCENT */
  --accent-gold:         #B8942A;  /* dekorace pouze */
  --accent-gold-light:   #D4AE4E;
  --accent-gold-pale:    #FBF5E6;
  --brand-gold:          #B8942A;
  --gold-text:           #8B6914;  /* gold text na bílé, AA 5.1:1 */
  --gold-text-on-dark:   #D4AE4E;  /* gold text na tmavém, AA 6.2:1 */

  /* BACKGROUNDS */
  --bg-ivory:            #FDFAF6;
  --bg-cream:            #F7F1E8;
  --bg-parchment:        #F2EBD9;
  --bg-sand:             #EEE4D4;
  --bg-warm:             #EAE0CF;
  --bg-warm-dark:        #E0D3BE;
  --bg-warm-stone:       #E4D5C1;
  --bg-linen:            #D4C0A8;
  --bg-forest:           #2A5740;
  --bg-espresso:         #1E1B17;
  --bg-deep:             #100E0C;

  /* TEXT */
  --text-primary:        #1E1B17;  /* AAA 16.5:1 */
  --text-secondary:      #4A3F35;  /* AAA 9.1:1  */
  --text-muted:          #6B5F56;  /* AA  4.6:1  */
  --text-faint:          #7A6E64;  /* AA-Large   */
  --text-disabled:       #A89D94;  /* disabled only */
  --text-on-dark:        #F7F1E8;
  --text-on-dark-soft:   rgba(247,241,232,.72);
  --text-forest-on-pale: #1C3D2E;
  --sage-text:           #3D7A5C;  /* AA 5.4:1 */

  /* BORDERS */
  --border-subtle:       rgba(74,63,53,.12);
  --border-light:        rgba(74,63,53,.15);
  --border-medium:       rgba(74,63,53,.22);
  --border-strong:       rgba(74,63,53,.40);
  --border-forest:       rgba(42,87,64,.25);
  --border-gold:         rgba(184,148,42,.35);

  /* FONTS */
  --font-display:    'Cinzel', 'Trajan Pro', Georgia, serif;
  --font-editorial:  'Cormorant Garamond', 'Georgia', serif;
  --font-ui:         'Inter', system-ui, -apple-system, sans-serif;

  /* TYPE SCALE */
  --text-2xs:  10px;  --text-xs:   12px;  --text-sm:   14px;
  --text-base: 16px;  --text-md:   18px;  --text-lg:   20px;
  --text-xl:   24px;  --text-2xl:  30px;  --text-3xl:  38px;
  --text-4xl:  48px;  --text-5xl:  60px;  --text-6xl:  76px;
  --text-7xl:  96px;

  /* WEIGHTS */
  --weight-light: 300;  --weight-regular: 400;  --weight-medium: 500;
  --weight-semibold: 600;  --weight-bold: 700;

  /* LINE HEIGHTS */
  --leading-none: 1.0;  --leading-tight: 1.1;   --leading-snug: 1.25;
  --leading-normal: 1.4;  --leading-relaxed: 1.6;  --leading-loose: 1.8;

  /* LETTER SPACING */
  --tracking-tighter: -2px;  --tracking-tight: -1px;   --tracking-normal: 0px;
  --tracking-wide: 1px;      --tracking-wider: 2px;    --tracking-widest: 4px;
  --tracking-caps: 0.08em;

  /* SPACING */
  --sp-1: 4px;   --sp-2: 8px;   --sp-3: 12px;  --sp-4: 16px;
  --sp-5: 20px;  --sp-6: 24px;  --sp-8: 32px;  --sp-10: 40px;
  --sp-12: 48px; --sp-16: 64px; --sp-20: 80px; --sp-24: 96px;
  --sp-32: 128px; --sp-40: 160px;

  /* BORDER RADIUS */
  --r-xs: 4px;  --r-sm: 8px;   --r-md: 16px;  --r-lg: 24px;
  --r-xl: 32px; --r-2xl: 48px; --r-full: 9999px;

  /* SHADOWS (teplé tóny, nikdy rgba(0,0,0,...)) */
  --shadow-xs:    0 1px 3px rgba(30,27,23,.06), 0 1px 2px rgba(30,27,23,.04);
  --shadow-sm:    0 2px 8px rgba(30,27,23,.08), 0 1px 3px rgba(30,27,23,.05);
  --shadow-md:    0 8px 24px rgba(30,27,23,.10), 0 2px 8px rgba(30,27,23,.06),
                  inset 0 1px 0 rgba(255,255,255,.50);
  --shadow-lg:    0 16px 48px rgba(30,27,23,.12), 0 6px 16px rgba(30,27,23,.07);
  --shadow-xl:    0 24px 64px rgba(30,27,23,.14), 0 8px 24px rgba(30,27,23,.08);
  --shadow-2xl:   0 40px 80px rgba(30,27,23,.18), 0 12px 32px rgba(30,27,23,.10);
  --shadow-forest: 0 8px 32px rgba(28,61,46,.20), 0 2px 8px rgba(28,61,46,.12);
  --shadow-cta:   0 8px 32px rgba(124,54,38,.28), 0 2px 8px rgba(124,54,38,.15);
  --shadow-cta-hover: 0 16px 48px rgba(124,54,38,.40), 0 6px 16px rgba(124,54,38,.20);

  /* TRANSITIONS */
  --ease-out:    cubic-bezier(0.22, 1, 0.36, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-modal:  cubic-bezier(0.45, 0, 0.55, 1);
  --transition-fast: 120ms cubic-bezier(0.22, 1, 0.36, 1);
  --transition-ui:   220ms cubic-bezier(0.22, 1, 0.36, 1);
  --transition-slow: 380ms cubic-bezier(0.22, 1, 0.36, 1);
}
```

---

## 32. CSS Classes Reference

### Layout
```
.page                max-width 1160px, margin auto, padding 32px 24px
.section             margin-bottom 96px
.grid-2/3/4/5/6      CSS grid, gap 16px
.section-inner       max-width 1100px, margin auto, padding 0 24px
.ds-section          DS dokumentační sekce wrapper
```

### Typografie
```
.display-1           Cinzel, clamp(3rem, 8vw, 6.5rem), weight 600
.display-2           Cinzel, clamp(2.2rem, 5vw, 3.8rem), weight 600
.display-3           Cinzel, clamp(1.8rem, 4vw, 3rem), weight 600
.eyebrow             Inter 11px, 700, uppercase, tracking 0.18em, gold-text
.editorial           Cormorant italic, weight 300, leading 1.7
.shimmer-text        Gold shimmer gradient (dark bg)
.lp-shimmer-text     LP varianta (forest → gold shimmer)
.lp-shimmer-text-light  White → gold shimmer (dark bg)
.gradient-editorial  Linear gradient text (dark→forest→dark)
.gradient-conic-gold Conic gradient text (gold → sage → terra)
.glitch-text         CSS glitch efekt (data-text attr)
```

### Tlačítka
```
.btn-cta             Terracotta, pill, shadow-cta, spring hover
.btn-outline         Forest border, transparent bg
.btn-ghost           rgba white 12%, pill, frosted
.btn-magnetic        JS magnetic effect + radial spotlight
.hero-full-cta       Hero terracotta CTA
.hero-full-cta-ghost Hero ghost CTA
.sticky-cta-btn      Sticky bar CTA
.mobile-nav-cta      Drawer CTA
```

### Karty
```
.card                Bílá, r-xl, border-light, hover translateY(-6px)
.card-forest         Forest gradient, bílý text
.card-3d             3D tilt JS efekt
.card-3d-shine       Radial shine overlay
.pricing-tier        Pricing karta, hover spring
.pricing-tier-featured  Featured s forest borderem
```

### Hero
```
.hero-full           Full-screen dark (100vh)
.hero-full-grid      Subtilní grid pattern overlay
.hero-full-inner     Centrovaný obsah
.hero-full-eyebrow   Gold badge s pulse dot
.hero-full-h1        Cinzel clamp hero headline
.hero-full-sub       Cormorant italic perex
.hero-full-actions   CTA row flex
.hero-full-stats     Stats strip
.hero-full-scroll    Scroll indicator
.hero-split          Grid 1fr 1fr split hero
.hero-split-left     Parchment textová strana
.hero-split-right    Forest vizuální strana
.hero-minimal        Centrovaný minimal
.hero-minimal-h1     Cinzel 2.8→6rem, weight 400
```

### Sekce a layout
```
.sr-dark             Tmavá sekce (forest deep)
.sr-light            Světlá sekce (parchment)
.sr-warm             Teplá sekce (warm gradient)
.sr-accent           Akcent sekce (pale + gold tint)
.sr-clip-down        Clip-path diagonální přechod ↘
.sr-clip-up          Clip-path diagonální přechod ↗
.section-dark        Alias sr-dark
.section-light       Alias sr-light
.clip-down           Alias sr-clip-down
.clip-up             Alias sr-clip-up
.gradient-mesh-1     Mesh gradient světlý (ivory bg)
.gradient-mesh-dark  Mesh gradient tmavý (forest deep)
.noise-overlay::after  Noise texture přes ::after
```

### Animace
```
.reveal              Scroll reveal (opacity 0 + translateY 28px)
.reveal.revealed     Aktivovaný stav
.lp-stagger          Stagger děti, nth-child × 120ms delay
.lp-clip-reveal      Clip-path reveal
.lp-word-reveal .word  Word-by-word reveal
.lp-accent-line      Zlatá linka (scaleX grow)
.lp-accent-line-center  Centrovaná linka
.lp-dot-grid         Dot grid overlay
.lp-trust-pill       Frosted trust badge
.lp-trust-floating   Absolutně pozicovaný trust pill
```

### Materiály
```
.mat-pvc             PVC textura (světlá mramorová)
.mat-wpc             WPC textura (tmavé dřevo)
.mat-stone           PU Stone textura (kamenný gradient)
```

### Neuromarketing
```
.urgency-badge       Červená pulsující dot + text
.urgency-dot         Pulsující červená tečka
.scarcity-bar        Progress bar skladu
.scarcity-fill       Výplň scarcity baru
.fomo-strip          FOMO counter (světlý)
.fomo-strip-dark     FOMO counter (tmavý)
.fomo-dot            Červená tečka
.fomo-count          Číslo s animací
.anchor-price-wrap   Anchoring obal
.anchor-original     Přeškrtnutá původní cena
.anchor-price        Aktuální cena (Cinzel)
.anchor-save         "Ušetříte X Kč" pill
.sp-toast-container  Toast kontejner (fixed bottom-left)
.sp-toast            Social proof toast
.sp-toast.show       Zobrazený stav
.sp-toast.hide       Skrytý stav
.funnel-steps        Progress funnel
.funnel-step.done    Splněný krok (forest fill)
.funnel-step.active  Aktivní krok (forest outline)
```

### E-shop
```
.breadcrumb          Drobečková navigace
.prod-gallery        Produktová galerie
.pd-layout           2-column product detail grid
.var-swatch          Variantní swatch klikatelný
.qty-row             Quantity picker
.trust-badge-row     Trust badges pod CTA
.cart-drawer         Mini cart slide-in panel
.cart-item           Položka košíku
.filter-sidebar      Filter sidebar
.product-grid        3-sloupcový produktový grid
.skeleton            Loading skeleton
.pagination          Stránkování
```

### Navigace
```
.navbar              Floating pill navbar
.toc-strip           Sticky DS TOC bar
.toc-link            TOC odkaz
.mobile-nav-toggle   Hamburger button
.hamburger-line      Čára hamburgeru (3×)
.mobile-nav-drawer   Overlay + panel
.mobile-nav-panel    Slide-in drawer panel
.mobile-nav-link     Navigační odkaz v draweru
.sticky-cta-bar      Floating CTA pill (fixed bottom)
.scroll-progress     Fixed top scroll bar
.scroll-progress-fill  Gradient fill
```

### Kurzor
```
.cursor-dot          Malá tečka (fixed, blend-mode multiply)
.cursor-ring         Velký kruh (lag follow)
.cursor-ring.hover   Zvětšený stav na interaktivních prvcích
.cursor-ring.click   Zmenšený stav při kliknutí
```

### Přístupnost
```
.sr-only             Screen reader only (vizuálně skrytý)
.skip-link           Skip to content (zobrazí se při focus)
```

### Ad Templates
```
.ad-story            Instagram Story 9:16
.ad-square           Facebook/IG Square 1:1
.ad-banner           Google Display 728×90
```

### Misc
```
.snap-carousel       Scroll-snap carousel
.snap-slide          Snap slide (1/3 šířka)
.ba-slider           Before/After slider
.ba-before           Levý panel (width JS controlled)
.ba-handle           Středový handle
.marquee-wrap        Overflow hidden obal
.marquee-track       Animovaný track (28s)
.marquee-item        Položka pásu
.lp-parallax         Parallax sekce
.pricing-tiers       3-column pricing grid
.card-container      Container query wrapper
```

---

## 33. JavaScript Komponenty

### Scroll Reveal (IntersectionObserver)
```javascript
const revealObserver = new IntersectionObserver((entries) => {
  entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('revealed'); });
}, { threshold: 0.08, rootMargin: '0px 0px -40px 0px' });
document.querySelectorAll('.reveal').forEach(el => revealObserver.observe(el));
```

### Animated Number Counters
```javascript
function animateCounter(el, target) {
  const start = performance.now();
  const update = (now) => {
    const eased = 1 - Math.pow(1 - Math.min((now - start) / 1400, 1), 3);
    el.textContent = Math.round(eased * target);
    if (eased < 1) requestAnimationFrame(update);
  };
  requestAnimationFrame(update);
}
// Spustit přes IntersectionObserver na data-counter atributu
```

### FAQ Accordion
```javascript
document.querySelectorAll('.faq-trigger').forEach(btn => {
  btn.addEventListener('click', () => {
    const item = btn.closest('.faq-item');
    const isOpen = item.classList.contains('open');
    document.querySelectorAll('.faq-item').forEach(i => i.classList.remove('open'));
    if (!isOpen) item.classList.add('open');
  });
});
```

### Urgency Countdown Timer
```javascript
let total = 2 * 3600 + 47 * 60 + 33; // 2:47:33
setInterval(() => {
  if (total <= 0) return; total--;
  hEl.textContent = String(Math.floor(total/3600)).padStart(2,'0');
  mEl.textContent = String(Math.floor((total%3600)/60)).padStart(2,'0');
  sEl.textContent = String(total%60).padStart(2,'0');
}, 1000);
```

### Before/After Slider
```javascript
slider.addEventListener('mousedown', e => { isDragging = true; updateSlider(e.clientX); });
document.addEventListener('mousemove', e => { if (isDragging) updateSlider(e.clientX); });
// Touch: touchstart / touchmove / touchend
function updateSlider(clientX) {
  const pos = Math.max(5, Math.min(95, (clientX - rect.left) / rect.width * 100));
  beforePanel.style.width = pos + '%';
  handle.style.left = pos + '%';
}
```

### 3D Card Tilt
```javascript
card.addEventListener('mousemove', e => {
  const x = (e.clientX - rect.left) / rect.width - 0.5;
  const y = (e.clientY - rect.top) / rect.height - 0.5;
  card.style.transform = `perspective(800px) rotateY(${x*14}deg) rotateX(${-y*14}deg) scale3d(1.04,1.04,1.04)`;
});
card.addEventListener('mouseleave', () => card.style.transform = '');
```

### Magnetic Button
```javascript
btn.addEventListener('mousemove', e => {
  const x = e.clientX - rect.left - rect.width/2;
  const y = e.clientY - rect.top - rect.height/2;
  btn.style.transform = `translate(${x*.25}px, ${y*.35}px)`;
  btn.style.setProperty('--mx', ((e.clientX - rect.left) / rect.width * 100) + '%');
  btn.style.setProperty('--my', ((e.clientY - rect.top) / rect.height * 100) + '%');
});
btn.addEventListener('mouseleave', () => btn.style.transform = '');
```

### CSS Parallax Scroll
```javascript
window.addEventListener('scroll', () => {
  const rect = section.getBoundingClientRect();
  const progress = -rect.top / (rect.height + window.innerHeight);
  parallaxBg.style.transform = `translateY(${progress * 60}px)`;
}, { passive: true });
```

### Custom Cursor
```javascript
// dot sleduje myš přímo, ring sleduje se zpožděním (lag: 0.12)
function animateRing() {
  ringX += (mouseX - ringX) * 0.12;
  ringY += (mouseY - ringY) * 0.12;
  ring.style.left = ringX + 'px'; ring.style.top = ringY + 'px';
  requestAnimationFrame(animateRing);
}
// Hover: ring.classList.add('hover') na interactive elements
// Deaktivace: pointer: coarse (touch devices)
```

### Scroll Progress Bar
```javascript
window.addEventListener('scroll', () => {
  const pct = window.scrollY / (document.documentElement.scrollHeight - window.innerHeight) * 100;
  fill.style.width = pct.toFixed(1) + '%';
}, { passive: true });
```

### Sticky CTA Bar
```javascript
window.addEventListener('scroll', () => {
  if (dismissed) return;
  const scrollPct = window.scrollY / (docScrollHeight - windowHeight);
  const nearFooter = window.scrollY + window.innerHeight > docScrollHeight - 200;
  bar.classList.toggle('visible', scrollPct > 0.4 && !nearFooter);
}, { passive: true });
```

### Mobile Navigation Drawer
```javascript
function open()  { drawer.classList.add('open'); body.style.overflow = 'hidden'; }
function close() { drawer.classList.remove('open'); body.style.overflow = ''; }
hamburger.addEventListener('click', () => drawer.classList.contains('open') ? close() : open());
document.addEventListener('keydown', e => { if (e.key === 'Escape') close(); });
overlay.addEventListener('click', close);
```

### Social Proof Toast Rotator
```javascript
// 5 zpráv, první po 5s, pak každých 8s
// Auto-dismiss po 4s, slide-in/slide-out animace
// Přidat .show class přes rAF double-frame trick pro CSS transition
```

### FOMO Counter Fluctuation
```javascript
setInterval(() => {
  base = Math.max(30, Math.min(70, base + Math.floor(Math.random()*5) - 2));
  el.textContent = base;
  el.style.transform = 'scale(1.2)';
  setTimeout(() => el.style.transform = '', 300);
}, 4000);
```

### Word-by-word Reveal
```javascript
const words = entry.target.querySelectorAll('.word');
words.forEach((word, i) => {
  setTimeout(() => { word.style.opacity = '1'; word.style.transform = 'none'; }, i * 80);
});
```

### Smooth Scroll TOC
```javascript
document.querySelectorAll('.toc-link').forEach(link => {
  link.addEventListener('click', e => {
    e.preventDefault();
    document.querySelector(link.getAttribute('href'))?.scrollIntoView({ behavior: 'smooth', block: 'start' });
  });
});
```

### Active TOC Highlight
```javascript
const tocObserver = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      tocLinks.forEach(l => { l.style.background = ''; l.style.color = ''; });
      const active = document.querySelector(`.toc-link[href="#${e.target.id}"]`);
      if (active) { active.style.background = '--brand-forest-pale'; active.style.color = '--brand-forest'; }
    }
  });
}, { threshold: 0.3 });
```

---

*PANELORA Design System v3 · Award-winning Edition · 2026*  
*Natural Premium · Warm Authority · Neuromarketing-optimized*  
*Awwwards ready · CSS Design Awards ready · WCAG 2.1 AA*
