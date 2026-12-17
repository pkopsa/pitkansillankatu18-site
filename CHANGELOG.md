# Muutosloki

## 6.0.5 – 2026-12-17

- **Jakoehdotus poistettu:** As Oy Kokkolan Pitkänsillankatu 18:n ylimääräinen yhtiökokous 16.12.2026 ei hyväksynyt LH 19:n jakoa. Kohdetta myydään ja vuokrataan yhtenä 225 m² kokonaisuutena.
- Poistettu sivulta jakoesitysosio (#jakoesitys), osakeryhmät, värikoodatut pohjapiirrokset ja PDF-linkit kaikilla kielillä; gallerian pohjakerroksen otsikosta ja tekstistä viittaus A 19B:hen; alatunnisteen vastuuvapauslausekkeesta maininta jakoesityksestä.
- Poistettu tiedostot: jakoehdotuksen julkinen yhteenveto-PDF, kaksi pohjapiirros-PDF:ää, neljä pohjapiirroskuvaa ja `scripts/generate-split-summary.py`. `SPLIT`- ja `SPLIT_SUMMARY_PDF`-asetukset poistettu `site.ts`:stä.
- **Taloyhtiö ja kiinteistön kunto -osio poistettu** (fi/sv/en): taloyhtiön investoinnit ja korjausnäkymät löytyvät Etuovi- ja Oikotie-ilmoituksista sekä välittäjältä. Myyntiosion maininta taloyhtiön asiakirjoista välittäjältä säilyy.
- UAT: jakoesityksen testit PK18-UAT-02…04 korvattu yhdellä testillä, joka varmistaa, ettei jakoehdotus näy sivulla ja vanhat PDF:t palauttavat 404.

## 6.0.4 – 2026-12-17

- **Hinta:** velaton hinta 89 000 € (oli 108 000 €): myyntihinta 52 011 € + velkaosuus 36 989 €. Petrin ja välittäjän vahvistama linja 17.12.2026; sama hinta Oikotiellä ja Kosekin toimitilarekisterissä.
- Neliöhinta pyöristetään kokonaisiin euroihin (89 000 / 225 → 396 €/m²) sivulla, metatiedoissa ja JSON-LD:n yksikköhinnassa.
- UAT-testi PK18-UAT-01 lukee hinnan ja neliöhinnan `src/config/site.ts`:stä kovakoodattujen lukujen sijaan.
- `LAST_UPDATED` 17.12.2026.

## 6.0.3 – 2026-11-30

- Omistajan yhteystiedot (vuokraus ja esittelyt): puhelin 041 328 7479 ja sähköposti petri.kopsa@gmail.com. Vanha numero 050 306 0635 päättyy 1.12.2026 ja info@terassitalo.com-postilaatikko päättyi 11.11.2026 (Petrin päätös 30.11.2026; korvaa `DECISIONS-v6.md`:n vaiheen 1 linjauksen omistajan sähköpostista).
- Esittelyvarauksen soittopainike lukee numeron `OWNER.phone`-arvosta (`telHref`, uusi `intlPhone`); kovakoodattu numero poistettu `ContactSection.tsx`:stä.
- Julkinen yhteenveto-PDF generoitu uudelleen: lisätietojen osoite päivitetty, muu sisältö ennallaan. Skripti käyttää Linuxissa Liberation Sans -fonttia (Arial-yhteensopivat mitat).
- `LAST_UPDATED` 30.11.2026.

## 6.0.2 – 2026-10-21

- Myyntipainikkeet ja Offerin url osoittavat Asunto Björndahlin julkaisemaan Kauppalehti Toimitilat -ilmoitukseen; footerin ja RealEstateAgentin linkki välittäjän kotisivulle (`BROKER.websiteUrl`).

## 6.0.1 – 2026-10-21 (UAT-korjaukset, ei vielä tuotannossa)

- 480 €/m² johdetaan myyntihinnasta ja yhtiöjärjestyspinta-alasta; lisätty sivulle, metatietoihin ja JSON-LD:n yksikköhintaan.
- Osakeryhmät 2226–2332 / 2333–2450 mukaan jakoesityksen kortteihin, ja käsittelyn tila täsmennetty lähdeasiakirjan mukaisesti.
- Julkinen yhteenveto-PDF osakkaan luonnoksesta; alkuperäisiä pohjakuvia ei muutettu, pöytäkirjaa tai kutsuluonnosta ei julkaistu.
- Laskuri huomioi pakettien kestorajat ja alv:n, tarjoaa erikseen hinnoiteltavan PMO/SAFe/AI-tarjousoption ja täyttää tarjouspyynnön.
- Kaikki 2400 px lightbox-kuvat uudelleen optimoitu alle 400 kt:uun logotarkistusta ohittamatta; versiotarkisteet päivitetty.
- FI/SV/EN saavat oman palvelimen html-kielen; kielivalitsin ja kiosk-kierto vaihtavat myös URLin/metatiedot.
- Schema erottaa RealEstateListing-, Place-, LocalBusiness- ja Offer-roolit. Sitemapissa x-default.
- Toistettavat desktop/mobiili-UAT-testit ja petrikopsa.comin synkronointisuunnitelma valmiilla React-osiolla.

## 6.0.0 – 2026-10-21

### Muutettu
- **Hinta:** velaton hinta 108 000 € (oli 119 000 €). Myynti Asunto Björndahl Kokkola LKV Oy / Petri Kaskilahti.
- **Viesti:** toimisto-, projekti- ja edustustila – vuokralle tai myyntiin. Uusi hero ja alaotsikko (FI/SV/EN).
- **Executive Suite / EH1–EH3** ovat nyt tilapaketteja (kenelle, tila, kesto, arviohinta €/kk + alv).
  Uusi paketti "Koko tila 225 m²" – pitkäaikainen vuokraus, pyydä tarjous.
- **Laskuri:** kuukausikustannuslaskuri vuokra-asiakkaalle (paketti, €/kk, €/hlö, vertailu coworkingiin).
- **Metatiedot:** title, description ja OpenGraph kolmella kielellä. Uudet reitit `/sv` ja `/en` (hreflang).
  JSON-LD: Offer Sell 108 000 € + Offer LeaseOut. Uusi og-image julkisivukuvasta.
- **Kartta:** OpenStreetMapin tiilet (CARTO vaati API-avaimen). Kartta ladataan vasta näkyvissä.
- ESLint-konfiguraatio FlatCompat-muotoon – `npm run lint` toimii taas.
- Paketin nimi `pitkansillankatu18-site`, versio 6.0.0.

### Lisätty
- **Kuvat:** 28 uutta kuvaa kolmessa galleriaosiossa (Ulkoa ja sijainti 4, Katutaso 19, Pohjakerros – A 19B 5),
  WebP 800/1200/1600 px + 2400 px lightboxiin. Rekisterikilvet sumennettu. Alt-tekstit FI/SV/EN.
- **Huoneiston jako -osio:** hallituksen käsittely 7.10.2026 (pöytäkirja 5/2026, § 4) ja 17.10.2026 esitys:
  LH 19A 107 m² ja A 19B 118 m² (yhtiöjärjestyksen vastikepinta-alat). Pohjapiirrokset kuvina ja PDF:inä.
- **Kohde myynnissä -osio** välittäjän yhteystiedoilla ja myynti-ilmoituslinkillä.
- **Ekosysteemilinkit:** petrikopsa.com, terassitalo.com (varauskalenteri), pitkansillankatu33.com.
- Kuvaskriptit: `npm run images`, `scripts/blur-plates.mjs`, `scripts/generate-og-image.mjs`, `scripts/render-pdf.swift`.
- .gitignore: `.DS_Store`, `.claude/`, `*.csv`, `*.zip`, `*.tsbuildinfo`.

### Poistettu
- VE2-banneri ja -osiot, "~131 m²" / "~94 m²", huonekohtaiset neliöt ja SVG-pohjapiirros.
- Sijoittaja- ja tuottolaskurit, sijoittajan tarkistuslista, vastikelaskelmat.
- Majoitus- ja yöhinnat (EH1–EH3), hotellivertailu, päivävuokrahinnat (→ terassitalo.com).
- Vanhat yhtiökokous- ja taloyhtiön PDF:t (`public/docs/`) sekä vanhat kip18-kuvat.
- Oikotie-linkki (vanha ilmoitus) ja vercel.json:n väärä pitkansillankatu33.com-ohjaus.

### Katselmointi 21.10.2026 (Petrin palaute)
- Björndahlin pyöreä punainen B-logo poistettu kuvista (julkisivu, näyteikkunat-2) – `scripts/remove-logos.py`.
- Hero: otsikko pienempi (myös ruotsiksi mahtuu), teksti ylempänä, taustakuva näkyy tekstin alla; painikkeet samankokoisia.
- "Kohde myynnissä": hinta skaalautuu laatikon leveyteen eikä katkea.
- Fonttikoot yhtenäistetty: osio-otsikot ja tunnisteet samankokoisia; "Miksi tämä toimitila" ei enää kahteen kertaan.
- Laskurin ja kasvutarinan tekstien ylivuodot kapeilla näytöillä korjattu.
- **Logot eivät palaa:** `scripts/check-logos.mjs` (ajetaan `npm run images` -ajossa ja ennen jokaista buildia),
  ja kuvaskripti vaatii logottoman version julkisivusta ja näyteikkunat-2:sta.
- **Välimuisti:** kuvien URL:iin sisällön tarkiste `?v=…` (myös og-image ja pohjapiirrokset) – päivitetty kuva näkyy heti
  eikä vanha versio jää selaimen vuoden välimuistiin.
- **Lisäkuvia-galleria:** v5.5-livesivuston 10 kuvaa omana osionaan, sävy ja valoisuus sovitettu ammattikuviin
  (`scripts/grade-v5-photos.py`), rekisterikilvet sumennettu.

### Korjattu
- Lomakkeen API: käyttäjän syöte koodataan HTML-sähköpostissa; sähköpostin muototarkistus.
- `npm audit fix`: Next.js 15.5.14 → 15.5.28 (kriittinen haavoittuvuus).
- Lightbox: dialog-rooli, fokuksen hallinta, käännetyt painiketekstit.
- Kontrastit ja kovakoodatut suomenkieliset tekstit sv/en-versioissa.
