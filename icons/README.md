# Ikonit

Recright Nova käyttää Lucide-ikonikirjastoa ja muutamaa omaa ikonia. Kansiossa `lucide/` ovat kaikki kirjaston 2104 ikonia SVG-tiedostoina. Se on sama sarja kuin Claude Design -kankaan artboardeilla *Lucide-ikonit A–L* ja *Lucide-ikonit M–Z*.

| | |
|---|---|
| Kirjasto | Lucide, versio 1.79.0 (npm-paketti `lucide-static`) |
| Lisenssi | ISC, ks. `LICENSE-lucide` |
| Ikoneita | 2104 |
| Tiedostonimi | ikonin Lucide-nimi, esim. `lucide/star.svg` |
| Piirtoalue | 24 × 24 px (`viewBox="0 0 24 24"`) |
| Viiva | 2 px, pyöristetyt päät ja kulmat |
| Väri | `currentColor`, eli ikoni saa värinsä ympäröivän tekstin väristä |

Kirjaston vanhoja alias-nimiä ei ole mukana, vain jokaisen ikonin varsinainen nimi.

## Käyttö

Ikonin koko asetetaan `width`- ja `height`-määreillä, ja väri tulee tekstin väristä. Esimerkki:

```html
<svg width="16" height="16" …>…</svg>
```

Painikkeiden ikonikoot on määritelty tiedostossa `atoms/painikkeet.md` ja kenttien tiedostossa `atoms/kentat.md`.

## Omat ikonit

Kansiossa `recright/` ovat ikonit, joita Lucide-kirjastossa ei ole. Ne on otettu prototyypistä sellaisinaan.

| Tiedosto | Käyttö | Koko | Väri |
|---|---|---|---|
| `recright-logo.svg` | Recright-logo, yläpalkki ja hakijan julkinen sivu | 147 × 30, korkeus 20 px (yläpalkki) tai 32 px (julkinen sivu) | #D63E3F |
| `vaihe-uusi.svg` | Vaihe Uusi | 14 px | rengas #9A8F93 |
| `vaihe-kesken.svg` | Keskeneräiset vaiheet (esim. Käsitellyt, Esihenkilölle, Epäselvä, Soveltuu) | 14 px | puolirengas #3B5BDB, pohja #C9D3F2 |
| `vaihe-palkattu.svg` | Vaihe Palkattu | 14 px | #2E7D4F, valkoinen ✓ |
| `vaihe-hylatty.svg` | Vaihe Hylätty | 14 px | #D63E3F, valkoinen × |
| `vaihe-vetaytynyt.svg` | Vaihe Vetäytynyt | 14 px | #D9730D |

Vaiheikonien värit vastaavat tokeneita `--stage-new`, `--stage-in-progress`, `--stage-in-progress-track`, `--stage-hired`, `--stage-rejected` ja `--stage-withdrawn`. Toisin kuin Lucide-ikoneissa, väri on kiinteä eikä tule tekstin väristä.

Tekoälyn kipinä on Lucide-ikoni `sparkles`.
