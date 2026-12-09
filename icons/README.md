# Ikonit

Recright Nova käyttää Lucide-ikonikirjastoa. Kansiossa `lucide/` ovat kaikki kirjaston 2104 ikonia SVG-tiedostoina. Se on sama sarja kuin Claude Design -kankaan artboardeilla *Lucide-ikonit A–L* ja *Lucide-ikonit M–Z*.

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

Prototyypissä on Lucide-ikonien lisäksi omia ikoneita, esimerkiksi Recright-logo, tekoälyn kipinä ja vaiheen tilan ikonit. Niitä ei ole vielä tässä kansiossa.
