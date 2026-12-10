# Muut atomit

Säännöt on päätetty 9.12.2026 Claude Design -kankaalla ("Videohaastattelunäkymä – V3", artboard *Muut atomit – nykytila*). Viitetoteutus CSS:nä on tiedostossa `muut-atomit.css`. Se käyttää `tokens/recright-tokens.css`-tiedoston muuttujia.

Ruuduissa esiintyvä vanha viini #3B061E on korvattu tokenilla `--text-default` #32081C.

## Mikä valitaan milloin

Yksi sääntö kaikille valintakomponenteille. Kohdat 1, 2 ja 3 viittaavat tähän.

| Tilanne | Komponentti |
|---|---|
| Päällä tai pois, vaikuttaa heti | kytkin (kohta 3) |
| Useita toisistaan riippumattomia valintoja | valintaruutu (kohta 1) |
| Yksi 2–5 lyhyestä vaihtoehdosta, jotka mahtuvat riville | valintanappi (pilleri, kohta 2), sekä näkymän vaihtoon että lomakkeen arvoon |
| Yksi yli viidestä tai pitkät vaihtoehdot | valintalista (`kentat.md`, kohta 4) |
| Yksi vaihtoehto, joka tarvitsee kuvauksen | valintakortti (`painikkeet.md`, kohta 9) |
| Siirtyminen osiosta toiseen | välilehti (kohta 12) |

## 1. Valintaruutu

Yksi valintaruutu.

**Käyttö:** ks. *Mikä valitaan milloin*. Yksittäinen ruutu on kyllä/ei-valinta (esim. ehtojen hyväksyntä), ja valinta tulee voimaan, kun lomake tallennetaan.

| | |
|---|---|
| Koko | 16 × 16 px |
| Pyöristys | 4 px (`--radius-sm`) |
| Reuna | 1 px `--brand-primary` #D63E3F |
| Tausta | `--background-card` #FFFFFF |
| Valittu | tausta `--brand-primary` #D63E3F, ✓ 12 px `--text-on-primary` #FFFFFF |
| Väli tekstiin | 8 px |
| Varjo | ei |
| Fokus | 2 px:n rengas `--focus-ring` neutral-500 #9A8F93, 2 px ruudun ulkopuolella (`:focus-visible`) |
| Ei käytössä | peittävyys 50 %, kursori `not-allowed` |
| Osittain valittu | tausta `--brand-primary` #D63E3F, valkoinen viiva 12 px `--text-on-primary`, `indeterminate` / `aria-checked="mixed"` (esim. *Valitse kaikki*, kun osa riveistä on valittu) |
| Virhe | virheteksti 12 px / 16 px ja alert-circle 12 px `--status-danger` #D63E3F ruudun alla, väli 4 px, ruudulla `aria-invalid="true"`, virheteksti liitetään `aria-describedby`-määreellä. Kuten kentät (`kentat.md`, Virhe; CSS `.field__error`). |

Toteutetaan oikeana `<input type="checkbox">`-elementtinä, jolla on `<label>`. Koko rivi (ruutu ja teksti) on klikattava, joten kohde on vähintään 24 px korkea (WCAG 2.5.8), mobiilissa 44 px.

## 2. Valintanappi (pilleri)

**Käyttö:** ks. *Mikä valitaan milloin*. Sopii sekä heti vaikuttavaan näkymän vaihtoon (esim. *Lista / Kortit*) että lomakkeen arvoon (esim. *Ei kysytä / Valinnainen / Pakollinen*). Klassista pyöreää radio-nappia (ympyrä ja piste) ei käytetä. Valintakortti ja tähtiarvio ovat `painikkeet.md`-tiedostossa.

| | |
|---|---|
| Kehys | pilleri (`--radius-full`), reuna 1 px `--border-default` #E8DFDE, tausta `--background-card` #FFFFFF, sisennys 4 px, väli 4 px |
| Vaihtoehto | korkeus 32 px, sivutäyte 12 px, 14 px / 600, pilleri |
| Ikoni | valinnainen, 16 px vasemmalla, väli 6 px |
| Määrä | tekstin perässä samalla värillä (esim. *Suosikit 3*) |
| Valittu | tausta `--background-inverse` #32081C, teksti `--text-on-primary` #FFFFFF (README: Valittu tila, segmentoitu valinta) |
| Ei valittu | teksti `--text-muted` #665159, ei taustaa |
| Hover | tausta `--background-accent` #FED6D2, teksti `--text-default` (README: pienet kohteet) |
| Fokus, ei käytössä | Perusteiden mukaan (README) |
| Mobiili | korkeus 44 px |

Toteutetaan `role="radiogroup"`- ja `role="radio"`-elementteinä (`aria-checked`), ja nuolinäppäimet vaihtavat valintaa. Mantinessa `SegmentedControl`. Käytössä: videokirjasto (*Suosikit / Kaikki*), työpöytä (*Lista / Kortit*), lisäkentät (*Ei kysytä / Valinnainen / Pakollinen*).

## 3. Kytkin

**Käyttö:** ks. *Mikä valitaan milloin*.

Tila näkyy sekä nupin paikasta että taustan väristä. Ohjelmallinen tila (`aria-checked`) vastaa aina näkyvää tilaa.

| | Päällä | Pois |
|---|---|---|
| Koko | 36 × 20 px, pilleri | 36 × 20 px, pilleri |
| Nuppi | 16 px #FFFFFF, oikealla | 16 px #FFFFFF, vasemmalla |
| Sisennys | 2 px | 2 px |
| Tausta | `--background-inverse` #32081C | `--text-subtle` #9A8F93 |
| Tila | `aria-checked="true"` | `aria-checked="false"` |
| Fokus | Perusteiden mukaan (README, `--focus-ring`) | sama |
| Ei käytössä | peittävyys 50 %, kursori `not-allowed` | sama |

Toteutetaan `<button role="switch">`-elementtinä. Otsikko on vasemmalla tekstinä (esim. *Vastaus on pakollinen*) ja kytkin rivin oikeassa reunassa. Koko rivi otsikkoineen on `<label>` ja klikattava, joten kohde on vähintään 24 px korkea (WCAG 2.5.8) ja mobiilissa 44 px. Kytkimen näkyvä koko pysyy 36 × 20 px:nä.

**Tallennus:** muutos tallentuu heti. Jos tallennus epäonnistuu, kytkin palaa edelliseen tilaan ja virheilmoitus näytetään.

## 4. Tagit

Lyhyt tila- tai tyyppimerkintä tekstin seassa. Neljä tyyliä. Yhteistä kaikille:

| | |
|---|---|
| Muoto | pilleri (`--radius-full`) |
| Teksti | 12 px / 16 px, paino 500 |
| Sivutäyte | 8 px / 2 px (punainen 10 px / 2 px) |

| Tyyli | Tausta | Teksti | Reuna |
|---|---|---|---|
| Neutraali | `--background-muted` #F6F0F0 | `--text-default` #32081C | ei |
| Huomio | `--background-attention` #32081C12 | `--text-default` #32081C | 1 px `--border-default` #E8DFDE |
| Korostus | `--background-accent` #FED6D2 | `--text-default` #32081C | ei |
| Uusi | `--brand-primary` #D63E3F | `--text-on-primary` #FFFFFF | ei |

**Mikä tyyli milloin.** Jokaisella tyylillä on oma merkityksensä: tyyli valitaan sen mukaan, mitä tagi kertoo käyttäjälle, ei ulkonäön mukaan.

| Tyyli | Milloin | Miksi tämä tyyli | Missä |
|---|---|---|---|
| Neutraali | Tyyppi tai tieto, joka ei vaadi toimintaa. | Hillitty, koska näitä on paljon ja ne kulkevat tekstin seassa. Ei kilpaile toimintojen kanssa. | Haastattelun osien kestot (*20 min*), tiimin jäsenen tila (*Kutsuttu*), haastattelun tyyppi (*Videohaastattelu*) |
| Huomio | Puuttuva tieto, jonka käyttäjä voi itse täydentää. | Reuna erottaa sen neutraalista ilman uutta väriä. Kertoo, että jotain on kesken, mutta ei ole virhe. | Hakijalista ja hakijan profiili (*Oma arvio puuttuu*) |
| Korostus | Käyttäjän hakijaan lisäämä oma merkintä (tägi). | Erottuu järjestelmän tiedoista, koska sen on lisännyt ihminen. Vaaleanpunainen on brändin oma korostusväri. | Hakijan profiili, Tägit-osio (*Kysy asiakkaalta*) |
| Uusi | Uutta sisältöä, joka odottaa käyttäjää. | Punainen vetää katseen, koska käyttäjän pitää huomata, että jotain on tapahtunut. | Videohaastattelun yleiskatsaus (*Uusia vastauksia*), kysymysten lisääminen (*Kysymysehdotuksia*) |

Videon päällä olevat merkit eivät ole tageja, ks. kohta 11.

## 5. Lukumäärämerkki

Punainen pilleri luvulla, esimerkiksi ilmoituskellon päällä. Yksi koko.

| | |
|---|---|
| Korkeus | 16 px, vähintään 16 px leveä |
| Teksti | 10 px / 600, `--text-on-primary` #FFFFFF |
| Tausta | `--brand-primary` #D63E3F |
| Sivutäyte | 4 px |
| Paikka | painikkeen oikeassa yläkulmassa 4 px ulkopuolella (`painikkeet.md`, kohta 6) |

## 6. Vaiheen tila

Ikoni ja vaiheen nimi. Ikonit ovat kansiossa `icons/recright/` (`vaihe-*.svg`).

| | |
|---|---|
| Ikoni | 14 px |
| Väli | 8 px |
| Teksti | 14 px |

| Vaihe | Ikoni | Väri |
|---|---|---|
| Uusi | rengas | `--stage-new` #9A8F93 |
| Välivaihe (*Käsitellyt* ja käyttäjän luomat vaiheet) | rengas, joka täyttyy k/n (ks. alla) | täyttö `--stage-in-progress` #3B5BDB, ura `--stage-in-progress-track` #C9D3F2 |
| Palkattu | täytetty ympyrä ja ✓ | `--stage-hired` #2E7D4F |
| Hylätty | täytetty ympyrä ja × | `--stage-rejected` #D63E3F |
| Vetäytynyt | rengas ja vinoviiva | `--stage-withdrawn` #D9730D |

Ikoni on koristeellinen (`aria-hidden="true"`), koska vaiheen nimi on aina tekstinä vieressä.

**Välivaiheiden täyttö.** *Käsitellyt* ja käyttäjän itse luomat vaiheet ovat välivaiheita *Uuden* ja *Palkatun* välissä. Jos välivaiheita on n kappaletta, järjestyksessä k:nnen vaiheen rengas täytetään sinisellä k/n verran. Täyttö alkaa ylhäältä (klo 12) ja etenee myötäpäivään, ja viimeinen välivaihe on kokonaan sininen.

- Esimerkki: kolme välivaihetta → 1/3, 2/3 ja täysi.
- Järjestys on vaiheiden asetusten järjestys. Kun vaihe lisätään, poistetaan tai siirretään, täytöt lasketaan uudelleen.
- *Uusi* on aina tyhjä rengas. *Hylätty*, *Vetäytynyt* ja *Palkattu* eivät kuulu laskuun.
- Toteutus: SVG 24 × 24, rengas `r="8"`, viiva 3 px. Ura on koko ympyrä, täyttö piirretään `stroke-dasharray`-arvolla (ympärysmitta × k/n) ja käännetään −90°, jotta se alkaa ylhäältä. Tiedosto `vaihe-kesken.svg` on esimerkki yhdestä täytöstä, ei kaikista.

## 7. Työkaluvihje

Yksi oma tumma vihje. Se korvaa selaimen oman vihjeen (`title`-määre), jonka ulkoasuun ei voi vaikuttaa.

| | |
|---|---|
| Tausta | `--background-tooltip` #2B2326 |
| Teksti | `--text-on-tooltip` #FFFFFF, 12 px / 16 px, paino 500 |
| Sivutäyte | 10 px / 6 px |
| Pyöristys | 6 px (`--radius-md`) |
| Paikka | 6 px kohteen alapuolella |

- Näkyy hoverissa ja näppäimistöfokuksessa.
- Vihje kytketään kohteeseen `aria-describedby`-määreellä. Pelkän ikonin painikkeessa sama teksti on myös `aria-label` (`painikkeet.md`, kohta 6).
- Enimmäisleveys 240 px, pidempi teksti rivittyy.
- Mantinessa `Tooltip`: `events={{ hover: true, focus: true }}` ja `position="bottom"`. Mantinen oletukset ovat toisin (ei fokusta, sijainti yläpuolella).

## 8. Linkki

Kolme tyyliä. Kaikissa alleviivaus on 2 px tekstin alapuolella (`text-underline-offset: 2px`). Fokus Perusteiden mukaan (README), pyöristys 4 px.

| Tyyli | Teksti | Alleviivaus | Milloin | Esimerkit |
|---|---|---|---|---|
| Punainen | 14 px / 500, `--brand-primary` #D63E3F | hoverissa | Siirtymä toiselle sivulle tai lisätietoon tekstissä | *Lue lisää*, myös leipätekstissä (*käyttöehdot*) |
| Tumma | 12 tai 14 px tekstin koon mukaan, paino 500, `--text-default` #32081C | hoverissa; leipätekstin sisällä aina | Siirtymä kohteeseen sisällön sisällä | *Näytä koko yhteenveto*, *Organisaation henkilöt*, hakijan nimi listassa, *Muuta* |
| Harmaa | 14 px / 400, `--text-muted` #665159 | hoverissa | Toissijainen toiminto, joka ei saa vetää huomiota | *Poista käytöstä* |

Tumma linkki on samanvärinen kuin leipäteksti, joten tekstin sisällä se erottuu vain alleviivauksesta. Siksi se on siellä aina alleviivattu.

- **Linkki vai painike:** linkki on yleensä lähde tai muu viittaus ulos, ja se toteutetaan linkkinä (`<a href>`). Toiminto, joka muuttaa jotain tällä sivulla (esim. *Muuta*, *Poista käytöstä*), toteutetaan painikkeena (`<button>`), vaikka se näyttää linkiltä.
- **Visited:** ei visited-tilaa, koska kyse on sovelluksesta eikä sisältösivustosta.
- **Ulkoinen linkki:** avautuu uuteen välilehteen (`target="_blank" rel="noopener"`). Tekstin perään external-link-ikoni 14 px (`aria-hidden`), ja ruudunlukijalle maininta *avautuu uuteen välilehteen* (esim. piilotettu teksti linkin sisällä).

## 9. Avatar

Nimikirjaimet ympyrässä. Yksi avatar, kaksi kokoa. Väri määräytyy pohjan mukaan, ei henkilön roolin. Nimikirjaimet ovat leipätekstin fontilla: kaksi isoa kirjainta, etunimen ja sukunimen ensimmäiset (esim. *Anni Virtanen* → AV).

| | Pieni | Suuri |
|---|---|---|
| Koko | 32 px | 44 px |
| Teksti | 12 px / 600 | 14 px / 600 |
| Käyttö | tiimin jäsenet, käyttäjä yläpalkissa | hakijalista, profiili |

| Pohja | Tausta | Teksti |
|---|---|---|
| Vaalea | `--background-muted` #F6F0F0 | `--text-default` #32081C |
| Tumma (esim. tumma yläpalkki) | `--background-accent` #FED6D2 | `--text-default` #32081C |

- Kun nimi näkyy avatarin vieressä, avatar on koristeellinen (`aria-hidden="true"`).
- Kun avatar on yksinään painikkeena, painikkeella on nimi, esim. `aria-label="Käyttäjävalikko"`.
- Mobiilissa painikkeen kosketusalue on 44 × 44 px. Avatar pysyy 32 px:nä.

## 10. Erotinviiva

| Tyyli | Arvo | Käyttö |
|---|---|---|
| Vaakaviiva | 1 px `--border-default` #E8DFDE | Osioiden ja listarivien väli, yleensä reunaviivana (`border-top` / `border-bottom`) |
| Valikon erotin | 1 px `--border-default` #E8DFDE | Avautuvan valikon ryhmien väli (`kentat.md`, kohta 8) |

## 11. Videon merkinnät

Merkit videon pikkukuvan tai soittimen päällä. Ne kertovat videosta itsestään, eivätkä ole tageja. Tausta on aina kuva, jonka sävy vaihtelee, joten merkillä on aina oma tausta.

| Merkki | Tausta | Teksti | Muoto | Paikka |
|---|---|---|---|---|
| Kysymys | `--background-card` #FFFFFF | 11 px / 600, `--text-default` #32081C | pilleri, sivutäyte 8 px / 2 px | vasen yläkulma, 8 px |
| Kesto | `--overlay` #14141473 | 11 px / 600, #FFFFFF | pyöristys 4 px (`--radius-sm`), sivutäyte 4 px | oikea alakulma, 6 px |

**Videon esikatselukuva** (siirretty painikkeista 10.12.2026): kuva toimii toistopainikkeena, esim. videokirjastossa.

| | |
|---|---|
| Muoto | 16:9, säiliön levyinen, pyöristys 12 px (`--radius-xl`) |
| Tausta | `--background-inverse` #32081C |
| Toistoikoni | 44 px:n rengas, 2 px `--text-on-primary` #FFFFFF, keskellä |
| Merkinnät | Kysymys ja Kesto kuten yllä |
| Nimi | `aria-label`, esim. "Toista video: Esittely" |
| Hover | `--overlay` #14141473 koko kuvan päälle |
| Fokus | Perusteiden mukaan (README) |

## 12. Välilehti

**Hyväksytty nykyisellään 10.12.2026 (asiakas).** Arvot ovat prototyypin ruutujen nykyiset.

Moduulinavigaation (*Rekrytoinnin modulit*) ja asetusten välilehdet ruudun yläosassa. Toteutus `<nav>`-elementtinä ja linkkeinä, valittu välilehti merkitään `aria-current="page"`.

| | Valittu | Ei valittu |
|---|---|---|
| Korkeus | 44 px | 44 px |
| Sivutäyte | 20 px / 12 px | 20 px / 12 px |
| Teksti | 14 px / 600 | 14 px / 400 |
| Pyöristys | ylhäällä 12 px | ylhäällä 12 px |
| Leveys | enintään 256 px | enintään 256 px |
| Tausta | surface #FFFBFC | ei |
| Tekstin väri | #3B061E (vanha viini, nyt `--text-default` #32081C) | `--text-muted` #665159 |
| Varjo | `--shadow-popover` (poikkeus varjosäännöstä, ks. README: Varjot) | ei |
| Hover | – | tausta surface #FFFBFC 60 %, teksti #3B061E |

**Rivi**

- Moduulinavigaatio (22 ruutua): alaviiva 2 px `--border-default` #E8DFDE, välilehtien väli 4 px, sisennys 4 px. Välilehdet venyvät sisällön mukaan. Viimeinen (*Valintaprosessi* tai *Asetukset*) on tasattu oikealle. Piilotettu kaikissa ruuduissa: *Yleiskatsaus*, *Esivalinta*, *Haastattelutapaaminen* (avaa valikon).
- Asetusten välilehdet (8 ruutua): tasaleveät, ei rivitystä. *Tili*, *Laskutus*, *Käyttäjähallinta*, *Brändi*, *Esivalinta*, *Videokirjasto*, *Haastattelut*, *Arviointirakenne* (*Statistiikka* yhdessä ruudussa).

**Käyttö:** valittu 30 kertaa 30 ruudussa, ei valittu 79 kertaa.

**Poikkeamat:** valitun tausta #F7F7F7 (2 ruutua). Välilehden sisällä *Avoinna*-merkki ja työkaluvihje (5 ruutua, värit #E9EEE7, #484848 ja #222222).

## Avoimet asiat

Ei avoimia asioita.
