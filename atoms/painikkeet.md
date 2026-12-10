# Painikkeet

Painikesäännöt on päätetty 9.12.2026 Claude Design -kankaalla ("Videohaastattelunäkymä – V3", artboard *Painikkeet – nykytila*) ja viety prototyypin kaikkiin käytössä oleviin ruutuihin. Viitetoteutus CSS:nä on tiedostossa `painikkeet.css`. Se käyttää `tokens/recright-tokens.css`-tiedoston muuttujia.

## Yhteiset säännöt

Jokainen painike on joko **pieni** tai **suuri**. Muita kokoja ei ole.

| | Pieni | Suuri |
|---|---|---|
| Korkeus | 32 px | 36 px |
| Teksti | 12 px / 16 px, paino 600 | 14 px / 20 px, paino 600 |
| Sivutäyte | 12 px | 16 px |
| Ikoni tekstin kanssa | 14 px | 16 px |
| Pelkkä ikoni | 32 × 32 px, ikoni 16 px | 36 × 36 px, ikoni 16 px |
| Painikkeiden välistys | 12 px | 16 px |

- **Muoto:** pilleri (`--radius-full`). Ikonin ja tekstin väli 6 px.
- **Varjo:** ei varjoa.
- **Koko:** suuri (36 px) näkymän, modaalin ja paneelin päätoiminnoille, kun painike on alueen tärkein toiminto ja ympärillä on tilaa (esim. sivun otsikkorivi, modaalin alareuna, lomakkeen lähetys). Pieni (32 px) tiiviissä paikoissa: kortit, listarivit, taulukot, työkalupalkit, suodatinrivit ja alapalkit. Saman ryhmän painikkeet ovat aina samaa kokoa.
- **Järjestys:** päätoiminto (esim. *Tallenna*) on oikealla, *Peruuta* sen vasemmalla puolella.
- **Ikonin paikka:** vasemmalla. Poikkeukset: eteenpäin vievä nuoli oikealla (*Seuraava →*), taaksepäin vievä nuoli vasemmalla (*← Edellinen*), avaajan nuoli oikealla (`kentat.md`, kohdat 6 ja 7).
- **Leveys:** sisällön mukainen. Ei koko levyisiä painikkeita. Poikkeus: Lisää-painike (kohta 8).
- **Välistys:** vierekkäisten painikkeiden väli on 12 px (pieni) tai 16 px (suuri), ellei muuta ole päätetty. CSS: `.btn-group` (pieni) ja `.btn-group--lg` (suuri).
- **Mobiili:** kosketusnäytöllä (puhelin ja tabletti) kaikki painikkeet ovat 44 px korkeita: teksti 14 px / 600, sivutäyte 16 px, ikoni 16 px, pelkkä ikoni 44 × 44 px, välistys 16 px. Lisää-painike (56 px) ja valintakortti pysyvät ennallaan. CSS: `@media (pointer: coarse)`.

### Tilat

Kaikilla painikkeilla on samat tilat. Lisää-painikkeen ja valintakortin tilat ovat kohdissa 8 ja 9.

| Tila | Sääntö |
|---|---|
| Hover | Ensisijainen `--brand-primary-hover` (90 %). Toissijainen `--background-accent`. Haamu sävyn mukaan (kohta 3). |
| Painettu | Hover-väri, ja painike siirtyy 1 px alaspäin (`:active`). Ei omaa väriä. |
| Fokus | 2 px:n rengas `--brand-primary` #D63E3F, 2 px painikkeen ulkopuolella (`:focus-visible`). |
| Ei käytössä | Peittävyys 50 % koko painikkeelle, kursori `not-allowed`. Toteutus `disabled`-attribuutilla: painike ei toimi hiirellä, näppäimistöllä eikä ruudunlukijalla, ja ruudunlukija kertoo, ettei se ole käytössä. `aria-disabled="true"` vain, kun painikkeen pitää pysyä fokusoitavana (esim. työkaluvihje kertoo syyn). Silloin klikkauksen käsittelijä ei saa käynnistää toimintoa, koska `aria-disabled` ei estä painamista. |
| Latautuu | Latausikoni (14 / 16 px, tekstin värinen) ikonin paikalla vasemmalla. Teksti ja leveys pysyvät, värit eivät himmene. Painike ei ota klikkauksia, `aria-busy="true"`. |

## 1. Ensisijainen

Näkymän tai alueen tärkein toiminto, joka pitää löytää ja tehdä. Vältä liian montaa punaista kohdetta samassa näkymässä.

| | |
|---|---|
| Tausta | `--brand-primary` #D63E3F |
| Teksti | `--text-on-primary` #FFFFFF |
| Reuna | ei |
| Hover | tausta 90 % (`--brand-primary-hover`) |

## 2. Toissijainen

Muut toiminnot ensisijaisen rinnalla.

| | |
|---|---|
| Tausta | `--background-card` #FFFFFF |
| Teksti | `--text-default` #32081C |
| Reuna | 1 px `--border-default` #E8DFDE |
| Hover | tausta `--background-accent` #FED6D2 |

Muodot: teksti, teksti + ikoni, pelkkä ikoni (esim. jakopainikkeet ja sivutuksen nuolet).

## 3. Haamu

Ei taustaa eikä reunaa. Väri valitaan **sävynä**, ei värinä.

| Sävy | Teksti / ikoni | Hover | Käyttö |
|---|---|---|---|
| Oletus | `--text-default` #32081C | tausta `--background-accent` #FED6D2 | Peruuta, Muokkaa, Sulje, Takaisin |
| Hillitty | `--text-muted` #665159 | tausta `--background-muted` #F6F0F0, teksti `--text-default` | Rivien ja listojen toistuvat aputoiminnot: Kopioi, Poista kenttä, Avaa profiili |
| Vaarallinen | `--brand-primary` #D63E3F | tausta `--background-accent` #FED6D2 | Pysyvä poisto, jota ei voi perua |
| Tummalla pohjalla | `--text-on-primary` #FFFFFF | tausta `--background-inverse-hover` #520A2A | Tumma yläpalkki, videosoitin |

Muodot: teksti, teksti + ikoni, pelkkä ikoni.

## 4. Täytetty vaalea – poistettu

Ei omaa painiketyyppiä, koska se teki saman työn kuin toissijainen. Aiemmat käytöt:

- Asetukset-sivun otsikkorivit → toissijainen, pieni
- *Nauhoita uudelleen* → toissijainen, suuri
- *Poista otos* → haamu, Vaarallinen, suuri
- Jakopainikkeet → toissijainen, pelkkä ikoni, suuri

## 5. Tumma

Hyväksytty nykyisellään (7 käyttöä). Tumma on valitun tilan väri: valittu suodatin tai päälle painettu painike. Videon esikatselukuva on siirretty kohtaan `muut-atomit.md`, kohta 11.

*Valitse kirjastosta* on toissijainen, pieni painike (kohta 2), joka avaa ja sulkee kirjaston. Kun kirjasto on auki, painike on tumma ja sillä on `aria-pressed="true"`. Uusi klikkaus sulkee kirjaston ja palauttaa nauhoituksen.

| Käyttö | Tausta | Teksti | Muoto |
|---|---|---|---|
| Valittu suodatin, esim. *Kaikki aktiiviset*, *Kortit* | `--background-inverse` #32081C | `--text-on-primary` #FFFFFF, 14 px / 400 | pilleri, sivutäyte 12 px |
| Päälle painettu toissijainen, esim. *Valitse kirjastosta* (`aria-pressed="true"`) | `--background-inverse` #32081C, reuna sama; hover `--background-inverse-hover` #520A2A | `--text-on-primary` #FFFFFF, 12 px / 600 | toissijainen, pieni |

## 6. Pelkkä ikoni

Haamu- tai toissijaisen painikkeen muoto. Aina pyöreä neliö: 32 × 32 px tai 36 × 36 px, ikoni 16 px.

Sävyt ovat samat kuin haamupainikkeessa, ja lisäksi yksi:

| Sävy | Tausta | Ikoni | Hover |
|---|---|---|---|
| Kuvan päällä | #FFFFFF | `--text-default` #32081C | tausta `--background-accent` #FED6D2 |

Kuvan päällä -sävyä käytetään kuvien ja videoiden päällä, joiden sävy vaihtelee (esim. videokirjaston pikkukuvien sydämet ja valikot).

**Sävyn valinta – ensimmäinen kyllä ratkaisee:**

1. Onko pohja kuva tai video, jonka sävy vaihtelee? → Kuvan päällä
2. Onko pohja tumma? → Tummalla pohjalla
3. Poistaako toiminto jotain pysyvästi? → Vaarallinen
4. Toistuuko painike jokaisella rivillä tai onko se aputoiminto? → Hillitty
5. Onko painike toissijaisten tekstipainikkeiden rinnalla tai sivutuksessa? → Toissijainen
6. Muuten → Oletus

**Täytetty tummalla pohjalla:** Tummalla pohjalla -sävyn ikonipainike voi olla myös täytetty, esimerkiksi yläpalkin ilmoituskello. Molemmat muodot ovat käytettävissä.

| | Läpinäkyvä | Täytetty |
|---|---|---|
| Tausta | ei | `--background-inverse-hover` #520A2A |
| Ikoni | `--text-on-primary` #FFFFFF | `--text-on-primary` #FFFFFF |
| Hover | tausta `--background-inverse-hover` #520A2A | tausta `--background-inverse-filled-hover` #67303F |

**Numeromerkki** (esim. ilmoitusten määrä): tausta `--brand-primary` #D63E3F, teksti `--text-on-primary` #FFFFFF 10 px / 600, korkeus 16 px, vähintään 16 px leveä, pilleri, painikkeen oikeassa yläkulmassa 4 px ulkopuolella.

**Valittu-tila** (päälle/pois-painikkeet, esim. suosikkisydän): ikoni täytetään ja väri vaihtuu `--brand-primary` #D63E3F:ksi. Hillitty-sävyssä väri vaihtuu `--text-default`-väriksi. Tila luetaan `aria-pressed="true"`-attribuutista.

**Nimi:** jokaisella pelkällä ikonipainikkeella on toiminnon nimi `aria-label`-attribuuttina ja työkaluvihjeenä.

### Tähtiarvio

Viiden tähden arviointi. Tähdet ovat tiiviimpiä kuin muut ikonipainikkeet, eikä niillä ole 32 / 36 px:n kokoja.

| | Pieni | Suuri |
|---|---|---|
| Tähti | 16 px | 20 px |
| Väli | 2 px | 2 px |

- **Ei valittu:** ääriviiva `--text-subtle` #9A8F93.
- **Valittu:** täytetty `--brand-primary` #D63E3F.
- **Hover:** tähdet täyttyvät punaisina osoitettuun tähteen asti.
- **Nimi:** jokaisella tähdellä oma nimi, esim. "3 tähteä".

## 7. Vaarallinen

Noudattaa haamupainikkeen Vaarallinen-sävyä (kohta 3): pieni tai suuri, teksti `--brand-primary` #D63E3F, hover tausta `--background-accent` #FED6D2.

## 8. Lisää-painike (katkoviiva)

Hyväksytty nykyisellään. Uuden kohteen lisäys listan loppuun (esim. *Lisää kysymys*, tiedostojen lisäys). Korkeus on tarkoituksella painikekokojen ulkopuolella.

| | |
|---|---|
| Korkeus | 56 px |
| Teksti | 14 px / 600, `--text-default` |
| Tausta | `--background-card` #FFFFFF |
| Reuna | 1 px katkoviiva `--border-default` #E8DFDE |
| Pyöristys | 8 px (`--radius-lg`) |
| Hover | tausta `--background-muted` #F6F0F0 |

### Tilat

- **Hover:** `--background-muted` #F6F0F0.
- **Painettu, fokus ja ei käytössä:** kuten kaikilla painikkeilla (Tilat).
- **Latautuu:** tila ei käytössä, koska valintakortti ei käynnistä odottavaa toimintoa.

## 9. Valintakortti

Hyväksytty nykyisellään. Suurikokoinen valinta, jossa on otsikko ja kuvaus (esim. *Tekstikysymys – Kirjoita kysymys tekstinä*).

| | |
|---|---|
| Otsikko | 16 px / 600 (`--text-base`), `--text-default` |
| Kuvaus | 14 px / 400 (`--text-sm`), `--text-muted` |
| Ikoni | 40 × 40 px pyöreä pohja `--background-muted`, ikonin ja tekstin väli 12 px, otsikon ja kuvauksen väli 4 px |
| Tausta | `--background-card` #FFFFFF; ikonin pohja `--background-muted` |
| Reuna | 1 px `--border-default` #E8DFDE |
| Pyöristys | 12 px (`--radius-xl`) |
| Hover | tausta `--background-muted` #F6F0F0 |
| Sivutäyte | 20 px |

### Tilat

- **Hover:** `--background-muted` #F6F0F0.
- **Painettu, fokus ja ei käytössä:** kuten kaikilla painikkeilla (Tilat).
- **Latautuu:** tila ei käytössä, koska valintakortti ei käynnistä odottavaa toimintoa.

## Avaajat

Avaajat käyttävät painikkeita: alasvetovalikon avaaja (esim. *Vaihe*, *Suodata*, *Järjestä*) on toissijainen painike (kohta 2) ja avautuvan osion avaaja (esim. *Litterointi*, *Näytä kysymysvideo*) haamupainike, sävy Hillitty (kohta 3). Avautumisen toiminta (nuoli, `aria-expanded`) on tiedostossa `kentat.md`, kohdat 6 ja 7.

## Ei painikkeita

Nämä näyttävät painikkeilta, mutta ne käsitellään omina atomeinaan:

- Valikon rivit (esim. *Lisää kysymys* -valikon vaihtoehdot)
- Segmenttivalinnat ja näkymän vaihtajat (*Ei kysytä / Valinnainen / Pakollinen*, *Kansiot / Lista*)
- Välilehdet ja navigaatio
- Tekstilinkit (*Lue lisää*, *Poista käytöstä*)
- Tunnisteen × → tunniste-atomi
- Salasanan näyttö -silmä → syöttökenttä-atomi
- Syöttökentän perässä oleva *Lisää* → syöttökenttä-atomi

## Avoimet asiat

Ei avoimia asioita painikkeissa.
