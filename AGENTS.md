# AGENTS.md – Recright Nova design system

## Tarkoitus ja soveltamisala

Noudata näitä ohjeita kaikessa Recright Nova -käyttöliittymän suunnittelussa, toteutuksessa, muokkaamisessa ja katselmoinnissa, jossa käytetään tätä design systemiä. Ohje koskee myös uusia näkymiä ja olemassa olevien näkymien pieniä muutoksia.

Tämä tiedosto määrittelee agentin työskentelyprosessin. Se ei määrittele uusia visuaalisia arvoja, komponenttivariantteja tai poikkeuksia design systemiin.

## 1. Lue lähteet ennen toteutusta

- Lue [README.md](README.md) kokonaan ennen käyttöliittymätyön aloittamista. Tarkista erityisesti perussäännöt, semanttiset värit, valitun tilan merkitykset ja avoimet asiat.
- Tunnista tehtävän kaikki käyttöliittymäelementit, niiden käyttötarkoitukset ja tarvittavat tilat.
- Lue kutakin elementtiä koskeva Markdown-määrittely ja sen CSS-viitetoteutus kokonaisuudessaan. Seuraa määrittelyjen välisiä viittauksia. Pelkkä tiedoston nimi, hakutulos, kuvakaappaus tai aiempi muistikuva ei riitä.
- Tarkista käytettävät tokenit tiedostoista [recright-tokens.json](tokens/recright-tokens.json) ja [recright-tokens.css](tokens/recright-tokens.css).
- Tutki kohdesovelluksen olemassa olevat komponentit, tyylit, riippuvuudet ja testauskäytännöt ennen uuden koodin kirjoittamista. Käytä olemassa olevaa toteutusta, jos se vastaa design systemiä.
- Jos työ tehdään toisessa repossa, varmista, että käytössäsi on tämän design systemin kyseiseen tehtävään tarkoitettu versio. Jos versio on lukittu, älä vaihda sitä oma-aloitteisesti.

### Lähdekartta

| Käyttötarkoitus | Määrittely | Viitetoteutus tai resurssi |
|---|---|---|
| Yleiset periaatteet, värit, typografia, välistys, varjot ja avoimet asiat | [README.md](README.md) | [Tokenit (CSS)](tokens/recright-tokens.css), [tokenit (JSON)](tokens/recright-tokens.json) |
| Painikkeet, ikonipainikkeet, valitut suodattimet, tähtiarvio, Lisää-painike, valintakortti | [painikkeet.md](atoms/painikkeet.md) | [painikkeet.css](atoms/painikkeet.css) |
| Kentät, hakukenttä, kenttäryhmät, valintalistat, avaajat, valikot ja paneelit | [kentat.md](atoms/kentat.md) | [kentat.css](atoms/kentat.css) |
| Valintaruudut, segmenttivalinnat, kytkimet, tagit, lukumäärämerkit, vaiheen tilat, työkaluvihjeet, linkit, avatarit, erottimet, videon merkinnät ja välilehdet | [muut-atomit.md](atoms/muut-atomit.md) | [muut-atomit.css](atoms/muut-atomit.css) |
| Ikonit ja logo | [icons/README.md](icons/README.md) | `icons/lucide/` ja `icons/recright/` |

## 2. Lähteiden tulkinta ja ristiriidat

- README määrittelee yleiset suunnitteluperiaatteet.
- Komponenttikohtainen Markdown määrittelee komponentin käyttötarkoituksen, rakenteen, variantit, tilat, käyttäytymisen ja nimenomaiset poikkeukset yleissäännöistä.
- Token-tiedostot määrittelevät tokenien arvot. CSS-viitetoteutukset osoittavat, miten sääntöjä sovelletaan koodissa.
- Hyväksytty ruutukohtainen määrittely tai referenssi ohjaa sisällön järjestystä, komponenttien valintaa ja sommittelua. Se ei itsessään muuta design systemin perusmäärittelyjä.
- Noudata dokumentoitua komponenttikohtaista poikkeusta sen soveltamisalalla. Älä tulkitse prototyypin vanhoja arvoja tai dokumentoituja historiallisia poikkeamia uusiksi säännöiksi.
- Jos lähteissä on todellinen ristiriita (esimerkiksi tokenin arvo, Markdown-määrittely ja CSS eivät vastaa toisiaan), yksilöi tiedostot, kohdat ja ristiriitaiset arvot. Älä ratkaise ristiriitaa hiljaisesti, pelkän tiedoston muokkausajan perusteella tai muuttamalla design systemiä. Pyydä päätös, jos ristiriita vaikuttaa toteutukseen.
- Jos määrittely puuttuu tai asia on merkitty avoimeksi, älä esitä omaa ratkaisua hyväksyttynä design system -sääntönä. Hyödynnä mahdollisimman pitkälle olemassa olevia sääntöjä ja komponentteja. Erota mahdollinen väliaikainen ehdotus hyväksytyistä määrittelyistä.
- Jatka tehtävän ristiriidattomia osia, vaikka jokin yksittäinen päätös puuttuisi. Raportoi estynyt osa ja sen vaikutus.

## 3. Toteutuksen aikana

### Komponentit ja rakenne

- Valitse komponentti sen toiminnallisen ja semanttisen käyttötarkoituksen mukaan, ei pelkän ulkonäön perusteella. Noudata dokumentoituja valintataulukoita ja päätöspuita.
- Käytä olemassa olevia komponentteja ja niiden hyväksyttyjä variantteja ennen uusien komponenttien rakentamista. Jos komponentti puuttuu, toteuta se dokumentoidun määrittelyn mukaisesti.
- Noudata komponenttien määriteltyjä mittoja, sisäisiä välejä, reunaviivoja, pyöristyksiä, varjoja ja toimintojen järjestystä. Noudata myös erikseen dokumentoituja poikkeuksia.
- Toteuta toiminnalliset elementit toimivina kontrolleina, ei pelkkinä visuaalisina jäljitelminä.
- Älä muuta käyttöliittymän sisältöä, toiminnallisuutta, tietomallia tai käyttäjäpolkua ilman tehtävän edellyttämää syytä.

### Tokenit, typografia ja ikonit

- Käytä käyttöliittymässä semanttisia väritokeneita, älä suoraan väripaletin perusarvoja. Käytä määriteltyjä CSS-muuttujia kovakoodattujen vastaavien arvojen sijaan. Noudata mahdollisia nimenomaisesti dokumentoituja poikkeuksia.
- Käytä määriteltyjä fonttiperheitä, fonttikokoja, rivivälejä ja painoja. Painot 400, 500 ja 600 eivät ole keskenään vaihdettavia. Variable-fonttia käytettäessä varmista oikea painoakselin arvo.
- Jos määritelty fontti ei ole käytettävissä, älä esitä korvaavaa fonttia hyväksyttynä lopputuloksena. Noudata mahdollisia dokumentoituja teknisiä fallback-arvoja ja raportoi näkyvä poikkeama.
- Käytä repon Lucide-ikoneita ja Recrightin omia ikoneita niiden käyttötarkoituksen mukaan. Varmista ikonin varsinainen nimi, olemassaolo, koko ja väri. Älä piirrä korvaavaa ikonia tai käytä muuta ikonikirjastoa ilman hyväksyntää. Dokumentoidut dynaamiset ikonit toteutetaan määrittelynsä mukaisesti (esim. välivaiheen SVG-rengas, `atoms/muut-atomit.md`, kohta 6).

### Tilat, saavutettavuus ja responsiivisuus

- Toteuta komponentin käyttötapaukseen kuuluvat oletus-, hover-, fokus-, painettu-, valittu-, disabled-, lataus- ja virhetilat vain siltä osin kuin ne on määritelty ja soveltuvat komponenttiin.
- Pidä näkyvä tila ja ohjelmallinen tila yhdenmukaisina. Noudata määrittelyjen HTML-semantiikkaa, ARIA-attribuutteja, näppäimistökäyttäytymistä, fokuksen hallintaa ja kosketusalueita.
- Älä ilmaise tilaa pelkällä värillä, jos määrittely edellyttää myös tekstiä tai ikonia. Älä poista näkyvää näppäimistöfokusta.
- Noudata dokumentoituja mobiili- ja kosketusnäyttösääntöjä. Älä käsittele `@media (pointer: coarse)` -sääntöä automaattisesti samana asiana kuin kapea viewport.
- Varmista, että sisältö toimii määritellyillä näyttökoilla ja myös pitkien tekstien, vaihtelevan sisällön ja puuttuvien tietojen kanssa. Älä keksi uusia design system -breakpointteja tai komponenttikohtaisia mobiilivariantteja ilman hyväksyntää.
- Noudata dokumentoitua toiminnallista käyttäytymistä, mukaan lukien virhetilanteet, tallennus, sulkeminen ja valintojen muuttuminen.

## 4. Muutosten rajaus

- Toteuta vain käyttäjän pyytämä muutos ja sen välttämättömät riippuvuudet.
- Älä tee tehtävän ulkopuolisia visuaalisia muutoksia, refaktorointeja, uudelleennimeämisiä tai riippuvuuspäivityksiä.
- Älä muuta tokeneita, yhteisiä komponenttisääntöjä, CSS-viitetoteutuksia tai tätä ohjetiedostoa vain siksi, että yksittäinen näkymä olisi helpompi toteuttaa.
- Design systemin muuttaminen on erillinen päätös. Kun muutos on nimenomaisesti hyväksytty, tarkista siihen liittyvät Markdown-, token- ja CSS-määrittelyt ja pidä ne keskenään yhdenmukaisina.
- Säilytä olemassa olevat, tehtävään kuulumattomat käyttäjän muutokset.

## 5. Pakollinen tarkistus ennen toimitusta

Tarkista jokainen tehtävän aikana luotu tai muutettu komponentti ja tekstielementti sitä koskevaa määrittelyä vasten. Älä käytä pelkkää onnistunutta käännöstä tai virheetöntä työkalukutsua todisteena visuaalisesta tai toiminnallisesta oikeellisuudesta.

### Design system

- [ ] Käytetty komponentti ja variantti vastaavat käyttötarkoitusta.
- [ ] Värit, tokenit, fontit, fonttipainot, rivivälit, mitat, välistykset, reunat, pyöristykset, varjot ja ikonit vastaavat määrittelyä.
- [ ] Dokumentoidut poikkeukset on huomioitu oikeassa soveltamisalassa.
- [ ] Uusia hyväksymättömiä visuaalisia arvoja tai variantteja ei ole lisätty.

### Toiminnallisuus ja saavutettavuus

- [ ] Kontrollit toimivat ja tarvittavat tilat näkyvät oikein.
- [ ] Näkyvä tila vastaa ohjelmallista tilaa.
- [ ] Näppäimistökäyttö, fokus, saavutettavat nimet, semantiikka, virheviestit ja kosketusalueet on tarkistettu soveltuvin osin.
- [ ] Responsiivisuus ja sisällön mahtuminen on tarkistettu soveltuvilla näyttökoilla.

### Tekninen ja visuaalinen validointi

- [ ] Tarkista muutosten diffi ja varmista, että muutokset pysyvät tehtävän rajauksessa.
- [ ] Aja kohderepon käytössä olevat, muutokseen soveltuvat testit, linttaus, tyyppitarkistus ja build, jos ne ovat käytettävissä. Älä keksi testikomentoja tai väitä ajaneesi testejä, joita et ajanut.
- [ ] Renderöi toteutus ja tarkasta lopputulos visuaalisesti, jos ympäristö mahdollistaa sen.
- [ ] Jos hyväksytty kuvallinen referenssi on saatavilla, vertaa renderöityä näkymää siihen ja tarkista havaitut erot design systemin määrittelyjä vasten.
- [ ] Korjaa havaitut poikkeamat tehtävän rajauksen ja hyväksyttyjen sääntöjen puitteissa. Tarkista korjattu toteutus uudelleen.
- [ ] Merkitse jokainen tarkistamatta jäänyt tai estynyt kohta ja sen syy. Älä merkitse suorittamatonta tarkistusta hyväksytyksi.

Jos tarkistuksessa ilmenee ratkaisematon poikkeama, älä ilmoita toteutusta täysin design systemin mukaiseksi tai valmiiksi tarkistetuksi.

## 6. Toimitusraportti

Kerro lopuksi tiiviisti:

1. Mitä toteutettiin ja mitä tiedostoja tai komponentteja muutettiin.
2. Mitä design systemin määrittelyjä käytettiin.
3. Mitä tarkistuksia ja testejä suoritettiin ja mikä oli niiden tulos.
4. Mitkä poikkeamat, puuttuvat määrittelyt tai tarkistamatta jääneet kohdat mahdollisesti jäivät avoimiksi.

Erota varmistetut tulokset oletuksista. Jos kaikki soveltuvat tarkistukset eivät ole mahdollisia, toimita toteutettu osuus ja ilmoita rajoitteet selkeästi.
