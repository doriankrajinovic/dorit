# Dorit — Landing Page

Marketing landing page za **Dorit** — manji, specijalizirani tim za podatkovne sustave, integracije i automatizacije.

## Pokretanje lokalno

Stranica je statička. Najlakše ju je servirati lokalnim HTTP serverom:

```bash
python3 -m http.server 8000
```

Zatim posjeti [http://localhost:8000](http://localhost:8000).

Alternativno, otvori `index.html` direktno u browseru.

## Struktura

```
.
├── index.html              # Glavna landing stranica
├── styles.css              # Stilovi (zajednički sa svim sub-stranicama)
├── projekt.md              # Projektna dokumentacija
└── usluge/                 # Detaljne stranice po usluzi
    ├── pravi-temelj.html
    ├── povezivanje-sustava.html
    ├── automatizacija.html
    ├── pouzdani-podaci.html
    ├── predvidjanje.html
    ├── izvjestaji.html
    └── brzi-sustavi.html
```

## Tech stack

- HTML, CSS, vanilla JavaScript
- Inter (Google Fonts)
- Bez framework-a, bez build sustava

## Dizajn

Minimalistički s toplom zemljanom paletom — kremasta podloga, sage zelena kao primarni accent, sedam dodatnih boja (terakota, dusty plava, gorušica, žalfija, šljiva, taupe, maslinasta) za razlikovanje servisnih kategorija.

---

© Dorit
