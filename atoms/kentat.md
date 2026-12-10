# Kentät ja valikot

Kenttien ja valikoiden säännöt on päätetty 9.12.2026 Claude Design -kankaalla ("Videohaastattelunäkymä – V3", artboard *Kentät ja valikot*). Viitetoteutus CSS:nä on tiedostossa `kentat.css`. Se käyttää `tokens/recright-tokens.css`-tiedoston muuttujia ja painikkeiden luokkia (`painikkeet.css`).

## Yhteiset säännöt

Kentillä on yksi koko, 36 px. Kentissä ei ole varjoa.

| | |
|---|---|
| Korkeus | 36 px |
| Teksti | 14 px / 400 |
| Sivutäyte | 12 px |
| Pyöristys | 6 px (`--radius-md`) |
| Tausta | #FFFFFF (`--background-card`) |
| Reuna | 1 px `--border-default` #E8DFDE |
| Teksti | `--text-default` #32081C |
| Paikkamerkki | `--text-muted` #665159 |
| Ikoni | 16 px oikealla |
| Varjo | ei |
| Mobiili (kosketusnäyttö) | korkeus 44 px, teksti 16 px / 24 px |

- **Otsikko:** 14 px / 500, #32081C, normaali kirjoitusasu (iso alkukirjain). Kentän yläpuolella aina näkyvissä, väli 4 px. Isoin kirjaimin kirjoitettua tyyliä ei käytetä kenttien otsikoissa. Paikkamerkki ei korvaa otsikkoa. Koskee kaikkia lomakkeita, myös hakijan julkista lomaketta.
- **Pakollinen:** punainen tähti (*) otsikon perässä, `--status-danger` #D63E3F, 14 px / 500, väli 2 px. Tähdellä on `aria-hidden="true"`, ja kentässä on `required`-attribuutti, joten ruudunlukija kertoo kentän olevan pakollinen. Lomakkeen alussa kerrotaan kerran: *Tähdellä (\*) merkityt kentät ovat pakollisia.*
- **Ohjeteksti:** osa oletusta. Kentän alla, 12 px / 16 px `--text-muted` #665159, väli 4 px, liitetään kenttään `aria-describedby`-attribuutilla. Jos ohjetekstiä ei ole määritelty, se piilotetaan eikä sille jätetä tyhjää tilaa. Virheen aikana virheteksti näkyy ohjetekstin paikalla. Koskee kaikkia kenttiä, joilla on otsikko (kohdat 1, 2, 4, 5 ja 9). Hakukentällä ei ole ohjetekstiä.
- **Hover:** reuna `--border-strong` #D3C3C7.
- **Fokus:** näppäimistöllä valittaessa 2 px:n rengas `--focus-ring` #9A8F93, 2 px kentän ulkopuolella (`:focus-visible`).
- **Virhe:** reuna `--status-danger` #D63E3F ja kentän alla virheteksti 12 px / 16 px `--status-danger`, ikoni alert-circle 12 px vasemmalla. Kentällä `aria-invalid="true"`.
- **Ei käytössä:** peittävyys 50 %, `disabled`-attribuutti.
- **Leveys:** vapaa teksti (esim. nimi, sähköposti, kysymys, tekstialue) on lomakkeen palstan levyinen. Lyhyet ja vakiomuotoiset kentät ovat 160 px: päivämäärä, kellonaika, luku ja kenttäryhmä (esim. *7 päivää*). Leveys kertoo, kuinka pitkä vastaus odotetaan.
- **Vain luku:** tausta `--background-muted` #F6F0F0, reuna ja teksti ennallaan, ei himmennystä, `readonly`-attribuutti. Arvon voi valita ja kopioida.

## 1. Tekstikenttä

Yhteisten sääntöjen mukainen. Tilat: oletus, paikkamerkki, hover, fokus, virhe, ei käytössä, vain luku. Lisäksi ohjeteksti ja mobiilikoko. Päivämäärä ja kellonaika ovat omassa kohdassaan 9.

## 2. Tekstialue

Kuten tekstikenttä, myös kaikki tilat, ohjeteksti ja mobiili. Vähimmäiskorkeus 64 px, sivutäyte 8 px / 12 px. Laajennuskahva aina oikeassa alakulmassa.

## 3. Hakukenttä

Pilleri (`--radius-full`). Ainoa pyöreä kenttä, siitä haun tunnistaa. Korkeus 36 px (mobiilissa 44 px), hakuikoni 16 px vasemmalla, väli 8 px, sivutäyte 12 px. Muuten kuten tekstikenttä. Ei varjoa.

**Tyhjennysnappi:** kun kentässä on tekstiä, oikealla × 16 px `--text-muted`, kosketusalue 24 × 24 px (mobiilissa 44 × 44 px), hover `--text-default`, `aria-label="Tyhjennä haku"`. Esc tyhjentää myös. Tyhjennyksen jälkeen fokus palaa kenttään.

## 4. Valintalista

Kuten tekstikenttä, myös kaikki tilat (virhe, ei käytössä, vain luku), ohjeteksti ja mobiili. Nuoli alas 16 px oikealla. Myös rivien sisällä (esim. *Vastausaika enintään*, *Hakijan vaihe*) sama 36 px ja pyöristys 6 px.

**Valintalista vai alasvetovalikon avaaja:** molemmat avaavat kohdan 8 valikon, ero on avaajassa.

- Lomakkeen arvo, jonka käyttäjä täyttää → valintalista: kulmikas 6 px, otsikko yläpuolella, valittu arvo näkyy kentässä.
- Suodatus, toiminto tai näkymän vaihto → alasvetovalikon avaaja (kohta 6): pilleripainike.

## 5. Kenttäryhmä

Yksi kehys kuten tekstikenttä. Yksikkö tai lisäteksti kehyksen sisällä oikealla, väri `--text-muted` #665159 (esim. *7 päivää*). Leveys 160 px. Fokusrengas kiertää koko kehyksen. Otsikko, tilat, ohjeteksti, pakollinen-merkintä ja mobiili kuten tekstikentässä (kohta 1).

## 6. Alasvetovalikon avaaja

Toissijainen painike, pieni tai suuri (`painikkeet.md`, kohta 2). Mitat, värit ja tilat ovat painikkeissa. Lisäksi nuoli alas oikealla, saman kokoinen kuin painikkeen ikoni. Auki: nuoli osoittaa ylös, `aria-expanded="true"`. Mikäli muuta ei ole päätetty, valikoiden välistys 12 px. Käytetään suodatukseen, toimintoihin ja näkymän vaihtoon. Lomakkeen arvo valitaan valintalistalla (kohta 4).

## 7. Avautuvan osion avaaja

Haamupainike, sävy Hillitty, pieni tai suuri (`painikkeet.md`, kohta 3). Pelkkä ikoni `painikkeet.md`-kohdan 6 mukaan. Mitat, värit ja tilat ovat painikkeissa. Lisäksi nuoli oikealla. Auki: nuoli kääntyy ylös, `aria-expanded="true"`. Näyttää tai piilottaa sisällön samassa kohdassa. Käytetään, kun kenttä sisältää tietoja joita voi olla paikallaan piilottaa jotta näkymä ei veny liian pitkäksi.

## 8. Avautuva valikko ja paneeli

**Paneeli**

| | |
|---|---|
| Tausta | #FFFFFF (`--background-card`) |
| Reuna | 1 px `--border-default` #E8DFDE |
| Pyöristys | 6 px |
| Varjo | `--shadow-popover` |
| Sisennys | 4 px (valikko) tai 16 px (paneeli, jossa otsikko tai valintaruudut) |

**Rivi**

| | |
|---|---|
| Korkeus | 32 px (mobiilissa 44 px) |
| Sivutäyte | 8 px |
| Teksti | 14 px / 400 |
| Ikoni | 16 px vasemmalla, väli 8 px |
| Pyöristys | 4 px |
| Hover ja fokus | tausta `--background-accent` #FED6D2, kaikissa riveissä |
| Valittu | ✓ 16 px vasemmalla |
| Määrä | oikealla, `--text-muted` #665159 |

- **Ryhmäotsikko:** 12 px / 500, isoin kirjaimin, #665159.
- **Erotin:** 1 px #E8DFDE.

**Toiminta**

| | |
|---|---|
| Paikka | 4 px avaajan alapuolella, tasattu avaajan vasempaan reunaan. Jos tila ei riitä, avautuu ylös tai tasataan oikeaan reunaan. |
| Leveys | Vähintään avaajan levyinen ja aina vähintään 160 px. Valintalistan valikko on kentän levyinen. |
| Korkeus | Enintään 320 px, sen jälkeen vieritys. |
| Sulkeminen | Esc sulkee ja fokus palaa avaajaan. Klikkaus valikon ulkopuolelle sulkee. Toimintovalikko sulkeutuu valinnan jälkeen. Suodatin, jossa voi valita useamman kohdan, pysyy auki. |
| Näppäimistö | Nuolet liikkuvat riveillä, Home ja End ensimmäiseen ja viimeiseen riviin, Enter tai välilyönti valitsee, kirjain hyppää riviin, joka alkaa sillä, Tab sulkee. |

Nämä ovat Mantinen Menu- ja Combobox-komponenttien oletuksia. Mantinessa asetetaan `offset={4}`.

## 9. Päivämäärä ja kellonaika

Ensisijaisesti MantineHubin valitsin: kalenteri tai kellonajan valinta avautuu kentästä.

| | |
|---|---|
| Muoto | pp.kk.vvvv (esim. 2.11.2026) ja hh:mm (24 h) |
| Leveys | 160 px |
| Ikoni | 16 px oikealla, `--text-muted` #665159: kalenteri tai kello |

Kehys, otsikko, tilat (hover, fokus, virhe, ei käytössä, vain luku), ohjeteksti, pakollinen-merkintä ja mobiilikoko ovat samat kuin tekstikentässä (kohta 1). CSS: `.input-icon .input-icon--short`.
