# Recright Nova – design system

Recright Nova -käyttöliittymän design systemin perusteet. Arvot on koottu 48 käytössä olevasta prototyyppiruudusta (Claude Design -kangas "Videohaastattelunäkymä – V3", 9.12.2026). Samoja arvoja käyttävä prototyyppirepo on `Weel4/tove-nova-prototype`.

## Tiedostot

| Tiedosto | Sisältö |
|---|---|
| `tokens/recright-tokens.json` | Kaikki tokenit W3C Design Tokens -muodossa (`$type`, `$value`, `$description`). |
| `tokens/recright-tokens.css` | Samat arvot CSS-muuttujina. Nimet vastaavat kankaan tokeneita yksi yhteen: `ryhmä.nimi` → `--ryhmä-nimi` (esim. `brand.primary` → `--brand-primary`, `text.on-dark` → `--text-on-dark`). |
| `atoms/painikkeet.md` | Painikkeiden säännöt: koot, tyypit, tilat, haamupainikkeen ja ikonipainikkeen sävyt, valittu-tila, tähtiarvio, Lisää-painike ja valintakortti (omat tilat kohdissa 8 ja 9). |
| `atoms/painikkeet.css` | Painikkeiden viitetoteutus tokenien CSS-muuttujilla. |
| `atoms/kentat.md` | Kenttien ja valikoiden säännöt: tekstikenttä, tekstialue, hakukenttä, valintalista, kenttäryhmä, avaajat, avautuva valikko ja paneeli. |
| `atoms/kentat.css` | Kenttien ja valikoiden viitetoteutus tokenien CSS-muuttujilla. |
| `atoms/muut-atomit.md` | Muiden atomien säännöt: valintaruutu, valintanappi (pilleri), kytkin, tagit, lukumäärämerkki, vaiheen tila, työkaluvihje, linkit, avatar, erotinviiva, videon merkinnät ja välilehti. |
| `atoms/muut-atomit.css` | Muiden atomien viitetoteutus tokenien CSS-muuttujilla. |
| `icons/lucide/` | Lucide-ikonikirjasto v1.79.0, 2104 ikonia SVG-tiedostoina (ISC-lisenssi, `icons/LICENSE-lucide`). Ohje: `icons/README.md`. |
| `icons/recright/` | Omat ikonit: Recright-logo ja vaiheen tilan ikonit. |

## Rakenne

Tokenit ovat kahdessa tasossa:

1. **Perusarvot** (`color.primitive.*`): väripaletti. Näitä ei käytetä suoraan käyttöliittymässä.
2. **Merkitysarvot** (`color.semantic.*`): viittaavat perusarvoihin ja kertovat käyttötarkoituksen, esimerkiksi `text.muted` tai `border.strong`. Käyttöliittymä käyttää vain näitä.

Lisäksi: typografia, fonttipainot, pyöristys, välit ja varjot.

## Perussäännöt

- **Värit:** käytä vain merkitysarvoja. Läpinäkyvät variantit (disabled-teksti 50 %, pääpainikkeen hover 90 %, vihreän tagin tausta 12 % ja reuna 18 %, modaalin taustahuntu 45 %) on määritelty omina tokeneinaan.
- **Fontit:** leipäteksti Open Sans, otsikot Reckless.
- **Fonttikoot:** 11 / 12 / 14 / 16 / 18 / 24 px. Jokaisella koolla on kiinteä riviväli.
- **Fonttipainot:** 400, 500 ja 600.
- **Pyöristys:** 4 / 6 / 8 / 12 px ja pilleri (9999 px).
- **Välit:** 4 px:n ruudukko, välisteppeinä 2, 6 ja 10 px.
- **Varjot:** kaksi varjoa: modaali ja sivupaneeli (`--shadow-modal`) sekä avautuva valikko ja paneeli (`--shadow-popover`). Painikkeissa, kentissä, korteissa, valintaruuduissa ja muissa atomeissa ei ole varjoa. Poikkeus: valittu välilehti käyttää `--shadow-popover`-varjoa (`atoms/muut-atomit.md`, kohta 12).
- **Vaiheiden värit:** Uusi harmaa, kesken sininen puolirengas, Palkattu vihreä, Hylätty punainen ja Vetäytynyt oranssi.

## Tekstin värit

- **Tummalla ja punaisella pohjalla:** pääteksti, joka on tärkein lukea, on valkoinen `--text-on-primary` #FFFFFF. Toissijainen teksti ja ikonit ovat `--text-on-dark` #FCF3F2.
- **Haalea teksti** `--text-subtle` #9A8F93 on vain matalan prioriteetin tiedolle, jota ilman käyttäjä pärjää: aikaleima, apuvihje. Sitä ei käytetä tärkeään tietoon, koska kontrasti on 3,1:1. Kenttien placeholder käyttää `--text-muted` #665159.
- **Ei käytössä:** kontrollit (painikkeet, kentät, valintaruudut, kytkimet) himmennetään kokonaan 50 %:iin (`opacity: 0.5`, kursori `not-allowed`), jolloin tausta, reuna ja teksti himmenevät yhdessä. Pelkkä teksti ilman kontrollia on `--text-disabled` (50 %).

## Hover, punainen, varoitus ja ei käytössä

| Asia | Tilanne | Token | Sääntö |
|---|---|---|---|
| Hover | Pienet kohteet: painikkeet, ikonipainikkeet, valikkorivit | `--background-accent` #FED6D2 | Accent on kirkas ja vetää huomion, joten se toimii vain pienissä kohteissa. |
| Hover | Listat ja taulukot | `--background-muted` #F6F0F0 | Listojen väritys on neutraali. Accent tekisi isoista ja toistuvista pinnoista levottomia. |
| Punainen | Toiminto: ruudun tärkein asia, joka pitää löytää ja tehdä | `--brand-primary` #D63E3F | Vältä liian montaa punaista kohdetta samassa näkymässä. |
| Punainen | Virhe: järjestelmän virhe | `--status-danger` #D63E3F | Aina ikoni ja teksti, ei pelkkä väri (WCAG 1.4.1). |
| Varoitus | Järjestelmän huomautus, joka ei estä jatkamista | `--status-warning` #D9730D | Ikonina, reunana tai taustana, ei tekstin värinä (kontrasti 3,3:1). Vaiheissa sama väri on hakijan vetäytyminen (`--stage-withdrawn`). |
| Ei käytössä | Kontrollit: painikkeet, kentät, valintaruudut, kytkimet | peittävyys 50 % koko elementille | Tausta, reuna ja teksti himmenevät yhdessä, joten punainenkin painike näyttää selvästi toimimattomalta. Kursori `not-allowed`. |
| Ei käytössä | Pelkkä teksti ilman kontrollia | `--text-disabled` #66515980 | |

## Valittu tila

Valittu tila kertoo yhden kolmesta asiasta. Jokaisella on oma tokeninsa.

| Mitä valinta kertoo | Token | Missä |
|---|---|---|
| **Sijainti:** missä olen. Ei vaadi toimintaa. | `--background-inverse` #32081C, teksti `--text-on-primary` #FFFFFF | navigaatio, segmentoitu valinta, tummat painikkeet |
| **Kohde:** mitä muokkaan. Tunnistettava nopeasti. | `--brand-primary` #D63E3F | valittu rivi listassa, esim. hakija jota muokataan |
| **Arvo valikossa:** mikä vaihtoehto on valittuna tai osoittimen alla | `--background-accent` #FED6D2 | avautuvan valikon rivit |

## Avoimet asiat

- Reckless on kaupallinen fontti. Fonttitiedostot ja lisenssi lisätään erikseen.
- Painikkeet on päätetty kokonaan (`atoms/painikkeet.md`).
- Kentät ja valikot on päätetty kokonaan (`atoms/kentat.md`).
- Muut atomit on päätetty kokonaan (`atoms/muut-atomit.md`). Välilehti (kohta 12) on hyväksytty nykyisellään.
- Muut komponenttisäännöt (modaalit, yläpalkki jne.) lisätään seuraavissa vaiheissa.
