# Päivityshistoria

Uusin versio on ylhäällä. Asennusohjeet ovat [etusivulla](README.md). Päivitys asennetaan
samalla tavalla kuin ensiasennus: asenna uusi IPA vanhan päälle samalla Apple ID:llä, niin
tietoja ei menetä. Lopeta ensin näytön tallennus ja aloita se päivityksen jälkeen uudelleen.

## 1.2 (31.12.2026)

- **Kisa jatkuu katkon jälkeen.** Jos näytön tallennus loppuu kesken kisan (esim. puhelu tai näytön lukitus),
  kalat palautuvat, kun käynnistät tallennuksen uudelleen tunnin sisällä. Uusi kisa nollaa laskurin kuten ennenkin.
- **Pieni ikkuna kertoo katkosta:** ikkuna muuttuu punaiseksi ja siinä lukee "Tallennus katkesi".
- Tulostasot päivitetty Tulospalvelun uusimmilla kisoilla.

## 1.1 (27.12.2026)

- **Tulostaso myös 1 tunnin kisalle.** Ennen tasoa ei näytetty tunnin kisoissa lainkaan. Taso on arvio, joka
  lasketaan 30 minuutin kisojen tuloksista.
- Mukana ovat myös 1.0:aan 26.–27.12. tehdyt tulostasojen tarkennukset.

## 1.0 (25.12.2026)

- **Tulostasot tarkennettu 27.12.2026 (versionumero sama):** etenkin kappalekisojen tasoja on tarkennettu,
  ja taso näytetään vain kisatyypeille, jotka järvellä voi valita. Mukana on myös 26.12. tehty Siika-Valkeisen korjaus.
  Jos latasit 1.0:n aiemmin, lataa IPA uudelleen ja asenna vanhan päälle.
- **Pieni ikkuna päivittyy itsestään** pelin päällä (ennen se saattoi jäätyä). Siinä näkyvät myös
  tulostaso ja ilmoitus tallennetusta kalapaikasta.
- **Punnituksen tarkistus:** kisan lopussa tuloslistaa verrataan laskuriin.
- **Tauko:** sama kala ei enää laskeudu uudelleen, kun peli on ollut tauolla.
- **Kello:** 2 tunnin kisan kello luetaan, ja siirtyminen pitkästä kisasta lyhyempään huomataan.
- **Uusi kuvake**, ja versionumero näkyy sovelluksen otsikossa.

## 0.13 (25.12.2026)

- **Tulostaso:** rastita tulossivulla "Näytä tulostaso", niin näet, miten tuloksesi vertautuu järven
  tavalliseen tasoon (keskitaso, hyvä ja kärkitaso). Sama väripalkki näkyy pienessä ikkunassa.
  Järvi tunnistetaan latausruudusta tai minimapista, tai sen voi valita käsin. Luvut ovat Tulospalvelun
  julkisista tuloksista, ja ≈ tarkoittaa arviota. Oletuksena pois päältä.
  Ei ole vielä kokeiltu iPhonella.

## 0.12 (24.12.2026)

- **Kalapaikat:** uusi kohta sovelluksen etusivulla: mapit, syvyyskartat ja kalalajien ottialueet.
- **Omat paikat:** avaa pelissä minimap reiällä näytön tallennuksen ollessa päällä, niin reiän
  kalat merkitään kartalle. Palaa sovellukseen tallennuksen vielä ollessa päällä, jotta paikat haetaan.
  Minimapin lukua ei ole vielä kokeiltu iPhonella, joten kerro, jos paikka ei tallennu.
- Mapit ja karttakuvat © Procyon Products, käytetty luvalla.

## 0.11 (22.12.2026)

- **Kiiski:** "KUSKI"-lukuvirhe tunnistetaan kiiskeksi.

## 0.10 (24.11.2026)

- **Lajin korjaus:** jos sama kala luetaan ensin väärällä lajilla ja hetken päästä oikein,
  se lasketaan yhtenä kalana (ennen se saattoi laskeutua kahdesti).
- **Ä-kirjaimen lukuvirheet:** esim. puronieriä ja harmaanieriä tunnistetaan, vaikka ä luettaisiin väärin.
- **Siika:** "SUKA"-lukuvirhe tulkitaan siiaksi eikä sulkavaksi.

## 0.9 (10.11.2026) – ensimmäinen julkinen testiversio

- Kalat (laji ja paino) luetaan pelin ruudulta ja lasketaan kisan sääntöjen mukaan.
- 30 kisatyyppiä tunnistetaan automaattisesti, ja kisatyypin voi valita myös käsin.
- Järvi tunnistetaan latausruudusta ja tulosnäytöstä, ja sen voi valita käsin.
- Laskuri nollautuu uuden kisan alussa.
- Tuntemattoman lajin kala lasketaan pelin aikana lajilla "tuntematon", jotta kokonaispaino täsmää.
- Osittain näkyvä paino (viesti vielä liukumassa paneeliin) hylätään.
- Pieni kelluva ikkuna: pisteet, kappaleet ja viimeisin kala.
- Lokin kopiointi ja jakaminen vikaraporttia varten.
