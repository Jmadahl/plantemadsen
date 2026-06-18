# Plantemadsen — designretninger

Tre stilretninger presentert før bygging. **Valgt: 1. Botanical Elegance.**

---

## 1. Botanical Elegance (valgt)

**Følelse:** boutique, premium, voksen plante-entusiast.

**Palett:**
- Bakgrunn: off-white varm (#f5f1e8)
- Primærtekst: dyp skoggrønn (#1a2e1f)
- Aksent: varmt rav-gull (#c9a961)
- Mørk seksjon: samme skoggrønn

**Typografi:**
- Display: Playfair Display
- Body: Cormorant Garamond

**Layout-kjennetegn:**
- Mye white-space, smale gutters
- Serif over alt — selv små caption-tekster i italic
- Mørk hero-seksjon (om-meg) som kontrast
- Gull-streker som skillelinjer (1px, korte)
- Runde hjørner (4px) — subtile, ikke "moderne SaaS"-runde
- Ingen ikoner/emoji i UI — bare små SVG-glyphs (Instagram-ikon)

**Bilde-håndtering:**
- 4:5 aspect-ratio (portrett) for å matche feeden
- Myk skalering på hover (1.04x)
- Gull-boks rundt hero-bildet (subtil 1px ramme)

**Bruk:** rolig, sofistikert, tidløs. Passer for en samler som vil fremstå som kuratert.

---

## 2. Greenhouse Modern (lagret for senere)

**Følelse:** fresh, nordisk, lett å scrolle, tilgjengelig.

**Palett:**
- Bakgrunn: ren hvit (#ffffff) eller svakt grønnskjær (#fafbf9)
- Primærtekst: nesten sort (#0d0d0d)
- Aksent: frisk grønn (#2d6a4f)
- Lys grå skillelinjer

**Typografi:**
- Display: Inter eller DM Sans
- Body: Inter (regular/medium)

**Layout-kjennetegn:**
- Fullbredde grid, tette gutters
- Sans-serif overalt — ryddig og nøytralt
- Lys, luftig hero uten mørk seksjon
- Runde hjørner (8-12px) på alt
- "Tags" / chips for plantetyper: `#alocasia #monstera`
- Produkt-kort med tydelig CTA ("Kjøp", "Se pris") på hvert kort
- Mulighet for synlig pris-liste

**Bilde-håndtering:**
- Auto-scrolling bilde-karusell på toppen
- Like aspect-ratioer (4:4 kvadrat) for konsistens

**Bruk:** når "butikk" skal føles tydeligere; passer for plantebutikk med priser.

---

## 3. Tropical Lush (lagret for senere)

**Følelse:** tropisk, innbydende, personlig, hjertet av plantemiljøet.

**Palett:**
- Bakgrunn: krem-varme (#f7efe1)
- Primærtekst: dyp skoggrønn (#1f3a2e)
- Aksent: terracotta (#c46a3f)
- Sekundær-aksent: dyp grønn (#3a5a40)
- Mørk seksjon: samme skoggrønn som primary

**Typografi:**
- Display: Fraunces (serif med quirky detaljer) eller Recoleta
- Body: Karla (humanistisk sans)

**Layout-kjennetegn:**
- Asymmetrisk hero: tekst venstre, bilde høyre, men med overlapp/offset
- Mer avrundede former (12-16px border-radius)
- Myke illustrasjoner eller botaniske strektegninger som dekor
- Kanskje "historie"-seksjon: "Hei, jeg er Mads. Jeg startet fordi…"
- "Plant of the week" uthevet
- Subtile teksturer (papir, blad-fiber) i bakgrunn

**Bilde-håndtering:**
- Blanding av størrelser — noen store, noen små
- "Polaroid"-stil ramme på enkelte bilder
- Bilde-tittel-overlay (italic serif) på galleri-bilder

**Bruk:** når det skal føles personlig og varmt, med karakter. Passer for "dette er en lidenskap"-tonalitet.

---

## Bytte mellom retninger

For å bytte senere trenger jeg kun å endre:
- `styles.css` — farge-tokens i `:root` og typografi-variabler
- `index.html` — typografiske valg (italic vs. regular, store/små headings)
- Bildehåndtering krever små endringer i CSS (border-radius, hover-effekter)

Ingen redesign fra bunnen av nødvendig.
