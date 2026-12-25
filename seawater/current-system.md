# Vega — merivesilinjojen nykytila

> **Tila:** Runko, aloitettu 2026-12-07, päivitetty 2026-12-17 (EC100:n vesipuolelle ei ohitusta; merivaihteen jäähdyttimen pituus ja varaosanumero), 2026-12-09 (tyhjennys-T merivaihteen jäähdyttimen jälkeen), 2026-12-08 (myös ulostulo, EC100:n paikka ja lämpötila-anturien tarkennus). Mitat ovat ulkohalkaisijoita. Merivesilinjoja suunnitellaan; täydennä tietojen
> karttuessa.

Merivesipumppu ja piirin jäähdyttimet: ks. [vessel/README.md](../vessel/README.md).

## Linjan kulku (karkea suunnitelma 2026-12-08)

Omistajan kuvaus [omistaja 2026-12-08]:

1. Pohjan läpivienti (2") ja palloventtiili (Groco TH-2000, IBVF-2000 ja IBV-2000), jonka päälle
   tulee T-haara huoltosyöttöä varten [omistaja 2026-12-08]
2. Raakavesisuodatin
3. Moottorin polttoaineenjäähdytin
4. Moottorin raakavesipumppu, jolta linja haarautuu kahtia (pumppu ja haaroitus ovat yksi
   yhtenäinen kappale [omistaja 2026-12-08]):
   - **Päähaara (isompi linja):** moottorin lämmönvaihdin (ja ilmeisesti muutakin moottorissa,
     **⚠ tarkista**) → merivaihteen öljynjäähdytin → paluulinja (54 mm:n kupari)
   - **Pakosarjan haara (1"):** pakosarja → T-haara paluulinjaan
5. Paluulinja suoraan laidasta ulos (noin 40 cm vesilinjan yläpuolelta, ei venttiilejä)

**Korkeudet vesilinjaan nähden** [omistaja 2026-12-08]: moottorin lämmönvaihdin ja pakosarja ovat
vesilinjan yläpuolella, muu putkisto pitkälti sen alapuolella. Seuraukset [arvio]:

- Vesilinjan alapuolella olevat osat (suodatin, polttoaineenjäähdytin, pumppu, merivaihteen
  jäähdytin ja paluulinja) pysyvät täynnä vettä koneen sammuttua. Ne tyhjennetään talveksi.
- EC100 on paluulinjassa ennen ulostuloa, joten se on ulostuloa alempana ja **pysyy täynnä vettä**
  (EC100:n tarkka korkeus **⚠ tarkista**). Itsestään tyhjenevä asennus ei silloin tule kyseeseen.
- Pumppu on vesilinjan alapuolella, joten se saa veden ilman imukorkeutta.

**Päätetty:** EC100:n paikka linjan loppupäässä ennen laitaa [omistaja 2026-12-08]; vesipuolelle
ei ohitusta (päätös 2026-12-17). **Päättämättä:** pakosarjan T-haaran lopullinen paikka.

**Järjestys paluulinjassa** [omistaja 2026-12-08: helpointa on tuoda pakosarjan T-haara heti
merivaihteen jäähdyttimen jälkeen; arvio alla, ei vielä päätös]:

**moottori → merivaihteen jäähdytin → pakosarjan T-haara → EC100 (ei ohitusta, päätös 2026-12-17) → laita**

| Kohta | Paikka | Arvio [arvio] |
|---|---|---|
| a) Pakosarjan T-haara | **Heti merivaihteen jäähdyttimen jälkeen** [omistaja 2026-12-08] | Käy hyvin. Merivaihteen jäähdytin saa edelleen vain päähaaran veden ilman pakosarjan lämpöä |
| b) EC100 | **T-haaran jälkeen**, viimeisenä ennen laitaa | EC100 saa koko pumpun tuoton ja mukana pakosarjan lämpimän veden, ks. alla |
| c) Ohitus | **Ei ohitusta (päätös 2026-12-17).** Uuden jäähdyttimen kanssa ohitusta ei tarvita [omistaja 2026-12-17; arvio 2026-12-08]. Jos ohitus lisätään myöhemmin: yksi ohitus, vain EC100:n ympäri: T:t 54 × 42 × 54 mm, 42 mm:n kupariputki ja 1 1/2":n pronssinen palloventtiili (normaalisti kiinni). Ei sulkuventtiilejä jäähdyttimien linjaan | Mikään venttiilin asento ei voi katkaista koneen jäähdytysvettä. Merivaihteen jäähdytintä ei ohiteta: se on vaihteen vakio-osa 44 mm:n yhteillä, ja ohitettuna vaihde jäisi ilman jäähdytystä. Mitoitus: [oil-cooling](../hydraulics/design/oil-cooling.md#merivesi) |

Huomioita [arvio, laskelma]:

- **EC100 saa koko pumpun tuoton** (noin 75–190 l/min, **⚠ vahvistamatta**), koska haarat ovat
  yhdistyneet ennen sitä.
  - Tyhjäkäynnillä noin 75 l/min on lähellä 1-vetoisen suositeltua minimiä (85 l/min), mikä on
    keulapotkurin käytön kannalta hyvä.
  - 1800 rpm:llä noin 190 l/min ylittää rajan 170 l/min noin 10 %. Tämä on jo hyväksytty
    (päätös 2026-12-07). Ohitusta ei tehdä (päätös 2026-12-17), joten ylitys hyväksytään sellaisenaan.
  - Pakosarjan vesi lämmittää EC100:lle tulevaa vettä; määrä **⚠ ei tiedossa**. Matka-ajossa
    hydrauliikan lämpökuorma on alle 1 kW, joten sillä ei ole merkitystä, ja tyhjäkäynnillä
    pakosarjan lämpö on pieni.
  - EC100:n ja ohituksen vastus on yhteisessä linjassa, joten se ei muuta virtauksen jakoa
    koneen lämmönvaihtimen ja pakosarjan haaran välillä.
- **Vaihtoehto:** T-haara vasta EC100:n jälkeen. Silloin EC100 saisi vain päähaaran veden (alle
  170 l/min 1800 rpm:llä, mutta vain noin 55–65 l/min tyhjäkäynnillä) ilman pakosarjan lämpöä.
  Ero on pieni, joten putkituksen helppous saa ratkaista.
- **Merivaihteen jäähdytin saa vain päähaaran osuuden.** Jako on **⚠ ei tiedossa**. Jos 1":n
  haara vie arviolta 15–25 %, päähaarassa kulkee noin 55–65 l/min tyhjäkäynnillä ja noin
  140–160 l/min 1800 rpm:llä. Jäähdytin vaatii vähintään 50 l/min: tyhjäkäynnillä marginaali on
  pieni, mutta silloin vaihteen lämpökuormakin on pieni.
- **Merivaihteen jäähdytin on koneen lämmönvaihtimen jälkeen**, joten se saa koneen lämmittämää
  vettä. Manuaali vaatii vain vettä ≥ 3 t/h ja öljyn lämpötilan ≤ 80 °C, eikä anna veden
  tulolämpötilalle rajaa [manuaali Advance 300, tekniset tiedot kohdat 16–17]. Meriveden
  lämpenemä koneen läpi kuormalla on **⚠ ei tiedossa**; vaihteen öljyn lämpötilaa seurataan
  ensimmäisillä ajoilla. Jos öljy lämpenee liikaa, jäähdytin siirretään päähaarassa ennen koneen
  lämmönvaihdinta.
- **Koneen jäähdytys on turvallisuuskriittinen.** Pätevän henkilön (esim. Caterpillar-huolto)
  kannattaa tarkistaa kytkentä ennen rakentamista.

## Valvonta (ehdotus 2026-12-08, ei päätetty)

Kysymys [omistaja 2026-12-08]: kannattaako merivesilinjaan paineanturi tai pop up -tyyppinen
osoitin. Suositus [arvio; hinnat ja painetasot **⚠ ei tiedossa**]:

| Prioriteetti | Anturi | Paikka | Mitä se paljastaa |
|---|---|---|---|
| 1 | **Paineanturi**, 4–20 mA, alue noin 0–2,5 bar, merivettä kestävä | **päähaaran alkuun, heti pumpun ja haaroituskappaleen jälkeen** (ensimmäiseen omaan putkeen tai letkuliitokseen; korjattu 2026-12-08) | Paine alle odotetun: impelleri rikki, pohjaventtiili kiinni, suodatin tukossa tai imuvuoto. Paine yli odotetun: tukos pumpun jälkeen (esim. EC100 tai merivaihteen jäähdytin) |
| 2 | **Kaksi lämpötila-anturia** putken pintaan (tarkennettu 2026-12-08, ks. alla) | paluulinjan 54 mm:n kupariputki pakosarjan T-haaran jälkeen ennen ulostuloa; toinen imupuolelle ennen pumppua (meren lämpötila) | Lämpötilaero imu- ja paluupuolen välillä kasvaa samalla kuormalla, kun virtaus heikkenee (impelleri kuluu, linja tukkeutuu); halpa varmistus |
| 3 | **Alipaineanturi tai -mittari**, alue noin −1…+1 bar | **linjan alkupää: imupuoli suodattimen jälkeen**, ennen polttoaineenjäähdytintä | Suodattimen tukkeutuminen tai kiinni jäänyt pohjaventtiili näkyy alipaineen kasvuna ennen kuin jäähdytys kärsii. Helppo asentaa 2":n letkulinjaan |

- **Pumpun ja haaroituksen väliin ei saa anturia:** pumppu ja haaroitus ovat yksi yhtenäinen
  kappale [omistaja 2026-12-08]. Paineanturi tulee siksi päähaaraan heti kappaleen jälkeen; paine
  on siinä käytännössä sama kuin pumpun lähdössä [arvio]. Jos pumpun tai haaroituksen rungossa
  on valmis tulpattu kierreaukko, anturin voi kytkeä siihen (**⚠ tarkista**).
- **Valmis paikka koneessa, haku 2026-12-25:** vahvistettua paineenmittausaukkoa merivesipuolelta
  ei löytynyt. Paras ehdokas on **koneen lämmönvaihtimen sinkkianoditulpan reikä**. Caterpillarin
  3116/3126-ohjeen mukaan anoditulppia on lämmönvaihtimessa 3, jälkijäähdyttimessä 5 (vain 3126) ja
  pakokäyrässä 1, ja anodit on merkitty punaisella
  [ohje [Caterpillar SEBU6100, s. 91](https://oxfordyachtagency.com/wp-content/uploads/2018/08/3116_Maintenance.pdf)].
  Vegan 3126B voi poiketa tästä (**⚠ tarkista**). Tulpan kierre on lämmönvaihtimessa luultavasti
  1/4" NPT ([Boatzincs](https://boatzincs.com/6l2283-oem-zinc/), hakutuloksen tiivistelmä,
  **⚠ tarkista**). Anodia ei poisteta anturin tieltä, vaan reikään tulisi T-sovite, johon mahtuvat
  sekä anodi että anturi [arvio]. Reiän pitää olla lämmönvaihtimen meriveden tulopäässä.
- **Alipaineanturin T-kappale, haku 2026-12-25:** suodattimessa ei ole valmista kierrettä
  [omistaja 2026-12-25]. Oletus: suodattimen ja polttoaineenjäähdyttimen välisen letkun
  sisähalkaisija on 54 mm [omistaja 2026-12-25, oletus]. **Puristusliittimiä ei käytetä**
  [omistaja 2026-12-25]. Ehdotus [arvio]: **juotettava supistava kupari-T 54 × 22 × 54 mm**, haaraan
  22 mm × 1/2" sisäkierre -juotosyhde punametallista (esim. Viega 94270G) ja T:n päihin lyhyet
  pätkät omaa 54 mm:n kupariputkea, joiden päälle letku kiristetään. Osat juotetaan irrallaan
  ennen letkujen asennusta. T:n hinta noin 7–28 £ Isossa-Britanniassa
  ([Direct Plumbing Supplies](https://directplumbingsupplies.com/product/54mm-x-54mm-x-22mm-end-feed-branch-reducing-tee) 6,95 £,
  [BES](https://www.bes.co.uk/end-feed-reducing-tee-54mm-x-54mm-x-22mm-10007/) 19,21 £) tai 69,90 €
  Suomessa ([Putkiliike24](https://www.putkiliike24.fi/osasto/t-haarat/) "CU T-haara 54x22x54
  3-muhvi"; onko se juotettava, **⚠ tarkista**). Hinnat hakutulosten tiivistelmistä 2026-12-25,
  **⚠ tarkista**; kierreyhteen hinta **⚠ ei tiedossa**. Sama T käy myös paineanturille pumpun
  jälkeiseen 54 mm:n kupariputkeen.
- **Anturin valinta (2026-12-25)** [arvio]: kiinalainen 4–20 mA -anturi riittää valvontaan, jos
  vesikosketuksen materiaalit ovat kunnossa ja anturin edessä on sulkuventtiili. Vaatimukset:
  suhteellinen paine **−1…+1 bar** imupuolelle (alue 0…x bar ei mittaa alipainetta) ja 0…2,5 tai
  0…4 bar pumpun jälkeen; 2-johtiminen, syöttö 12–30 V DC; tarkkuus ≤ 0,5 % (imupuolella noin
  0,01 bar); G1/4; vähintään IP65. Kalvo ja kierreosa **316L, ei 304**. Myös 316L on altis piste- ja
  rakokorroosiolle merivedessä, joten se on kulutusosa; titaani tai Hastelloy kestää paremmin
  ([Honeywell](https://prod-edam.honeywell.com/content/dam/honeywell-edam/pmt/hps/products/pmc/field-instruments/smartline-pressure-transmitters/pmt-hps-34-st-07-02.pdf),
  hakutuloksen tiivistelmä). Ehdokas: SENDO SENSOR, 316L-kalvo, 12–30 V, IP65, alueet mm. −1…0 ja
  −1…+3 bar ([AliExpress](https://www.aliexpress.us/item/2251832477896853.html); hinta
  **⚠ ei tiedossa**, sivua ei avattu). HALMETin analogiatulot mittaavat jännitettä tai vastusta
  ([ohje](https://docs.hatlabs.fi/halmet/hardware/)), joten tarvitaan mittavastus: 150 Ω antaa
  0,6–3,0 V [laskelma]; tulon 10 mA:n virtalähde pidetään pois päältä.
- Imupuolen anturi ei yksin riitä: pumppu on vesilinjan alapuolella, joten imupaineen muutokset
  ovat pieniä, ja rikkoutunut impelleri näkyy siinä heikosti. Siksi paineanturi pumpun jälkeen on
  ensisijainen [arvio].
- Paine riippuu kierroksista (suunnilleen kierrosten neliössä), joten hälytysraja verrataan
  kierroslukuun. Normaalit painetasot mitataan käyttöönotossa ja ensimmäisellä kaudella.
- Anturit liitetään samaan tapaan kuin hydrauliikan anturit (ESP32 → Signal K → NMEA 2000), ks.
  [pressure-monitoring](../hydraulics/design/pressure-monitoring.md) ja NMEA 2000 -verkon
  ehdotettu solmu N-20 ([nmea2000-network](../electrics/design/nmea2000-network.md)).
- **Ei suositella:** mekaaninen pop up -osoitin (näkyy vain paikan päällä, ei hälytä) eikä
  siipityyppinen virtauskytkin (liikkuva osa likaantuu merivedessä ja kuristaa linjaa).
- Paineanturi pienentää myös EC100:n ohituksen tarvetta: tukkeutuminen näkyy paineen nousuna
  ennen kuin koneen jäähdytys kärsii.
- Koneen oma jäähdytysnesteen lämpöhälytys on edelleen viimeinen varmistus.

**Lämpötila-anturit, tarkennus 2026-12-08** [arvio; hinnat **⚠ ei tiedossa**, ei haettu]:

- **Putken pintaan, ei putken läpi:** linjaan ei tule uutta reikää eikä vuotokohtaa, eikä anturi
  ole meriveden kanssa tekemisissä. Kupariputki johtaa lämpöä hyvin, joten eristetty pinta-anturi
  näyttää arviolta 1–2 °C:n tarkkuudella veden lämpötilan.
- **Anturi:** DS18B20 ruostumattomassa kuoressa (muutama euro, samaa tyyppiä kuin veneen muut
  lämpöanturit). Vaihtoehto: lämmitysalan putken pintaan kiinnitettävä PT1000- tai NTC-anturi.
- **Kiinnitys:** anturi putken kylkeä vasten, väliin lämpötahnaa, kiinni kahdella kiristimellä
  tai putkikiinnikkeellä ja päälle putkieristettä, ettei konehuoneen ilma vääristä lukemaa.
- **Paikat:** (1) 54 mm:n kupariputki pakosarjan T-haaran jälkeen, jolloin mitataan koko linjan
  sekoittunut vesi. EC100 lämmittää vettä matka-ajossa vain noin 0,1 °C (alle 1 kW, noin
  150 l/min) [laskelma], joten lukema kertoo käytännössä myös EC100:lle tulevan veden lämpötilan.
  (2) Imupuoli ennen pumppua, jolloin mitataan meren lämpötila.
- **Kytkentä:** koneen anturinodeen S1 (merivesihälytys N-20). Tukeeko HALMET suoraan DS18B20:n
  1-Wire-väylää, **⚠ tarkista**; muuten PT1000 tai NTC HALMETin vastustuloon.
- **Hälytysrajat:** normaalit lämpötilat ja lämpötilaerot mitataan ensimmäisellä kaudella eri
  kierroksilla, ja rajat asetetaan vasta sitten.

## 1. Liitännät koneessa

| Kohde | Arvo | Lähde |
|---|---|---|
| Meriveden tulolinja (pohjaventtiililtä pumpulle) | **2"** (ulkohalkaisija oletettavasti kuten muissa mitoissa, **⚠ tarkista**). Tulolinja on pumpun lähtöputkea (44,5 mm) suurempi, mikä on imupuolella tavallista [arvio] | [omistaja 2026-12-07] |
| Merivaihteen (Advance 300) öljynjäähdyttimen merivesipäädyt | **44 mm** ulkohalkaisija. Lähes sama kuin pumpun lähtöputki (44,5 mm), joten molempiin sopii sama 1 3/4":n (noin 45 mm) letku [arvio] | [omistaja 2026-12-07] |
| Merivaihteen öljynjäähdytin | Valmistajan vakiojäähdytin **Q08—02—00A** (kiinaksi "yrityksen yleinen jäähdytin"), vaihteiston sivukannessa. Putkijäähdytin: valettu vaippa, irrotettava putkipaketti (Q08—02—100A), kaksi päätykantta (Q08—02—03A) O-renkain (Q08—02—02), tyhjennystulppa (Q08—02—05). Vesi tulee toisen päätykannen kautta ja lähtee toisesta, eli **1-vetoinen** (kansissa suora putkiyhde, ei väliseinää kuvassa). Vettä **vähintään 3 t/h (50 l/min)**. Öljy kulkee vaipan puolella: pumpulta jäähdyttimen ja suodattimen kautta jakajalle. **Sinkkianodia ei ole osaluettelossa.** Materiaalit, teho ja painehäviö **⚠ ei tiedossa**; kilpiä ei ole [omistaja 2026-12-07]. J300-versiossa on eri jäähdytin Q08—05—000 (ero **⚠ ei tiedossa**). **Vegan jäähdyttimen runko on noin 50 cm pitkä** [omistaja 2026-12-17]. Markkinoilla on samalla numerolla lyhyempiäkin: myyjät liittävät numeron Q08-02-00A Advancen 120C-, 135A-, 170-, 300- ja D300-vaihteisiin (esim. 120C-versio 4,5 kg, pakkaus 12 × 12 × 39 cm, noin 94 $; 300-versio noin 196–200 $) [hakutulos 2026-12-17, **⚠ tarkista**]. Q-alkuinen numero on manuaalin mukaan yrityksen yleisosa, joten numero ei yksin takaa oikeaa kokoa [arvio]; varaosa valitaan mittojen mukaan Talvella vesi tyhjennetään | [manuaali Advance 300, s. 36, 39, 42, 64, 94–95], [omistaja 2026-12-07] |
| Veden lähtö pakosarjalta | Letkulähtö **1"**, ulkohalkaisija; sille sopii 1":n (sisähalk. noin 25 mm) letku [arvio] | [omistaja 2026-12-07] |
| Merivesipumpulta lähtevä putki | **44,5 mm** ulkohalkaisija (= 1 3/4"); sille sopii 1 3/4":n (sisähalk. noin 45 mm) letku [arvio] | [omistaja 2026-12-07] |

### Suunnitellut liitokset

| Liitos | Suunnitelma | Lähde |
|---|---|---|
| Pohjaventtiilin rakenne (alhaalta ylös) | **Groco IBVF-2000** -laippa, jossa **Groco TH-2000** -läpivienti; sen päällä **Groco IBV-2000** -palloventtiili, jonka lähdössä on **2":n sisäpuolinen NPT-kierre**. Tuotteiden tietoja ei ole tarkistettu valmistajan sivuilta | [omistaja 2026-12-08] |
| Huoltosyötön T-haara pohjaventtiilin päälle | Venttiilin lähtöön tehdään **T-haara huoltosyöttöä varten** (makea vesi, glykoli jne.). T:n läpimenosta jatketaan **2":n letkukaralla** ja joustavalla letkulla raakavesisuodattimelle. Osat löytyvät luultavasti omasta takaa, paitsi 2":n letkukara. Osaluettelo ja huomiot: ks. [Huoltosyöttö](#huoltosyöttö-pohjaventtiilin-t-haara) | [omistaja 2026-12-08] |
| Merivesiläpivienti → tulolinja 2" | Läpivientiin tarvitaan **letkuyhde 2":n letkulle** (kirjattu sanelusta "Merviasi läpivientiin"; tulkittu meriveden tulon läpivienniksi, **⚠ tarkista**). Läpiviennin kierre **2" NPT** [omistaja 2026-12-07]. Sopiva letkuyhde: **Groco PTH-2000** [omistaja 2026-12-07]. NPT on amerikkalainen kartiokierre: eurooppalaiset veneosat ovat yleensä BSP-kierteisiä (2": 11 kierrettä/tuuma, NPT 11,5), eivätkä ne tiivisty keskenään, joten letkuyhteen pitää olla nimenomaan 2" NPT -ulkokierteinen [arvio]. Materiaaliksi pronssi tai DZR-messinki (ei tavallista messinkiä, joka sinkkikatoaa meressä) [arvio]. **Kierre tiivistetään pellavalla ja putkikitillä** (omasta takaa) [omistaja 2026-12-08]: ohut kerros pellavaa myötäpäivään, ensimmäinen kierre paljaaksi, pellavalle tarkoitettu kitti (esim. Unipak, Fermit), maltillinen kiristys, koska kartiokierre ja vedessä turpoava pellava voivat haljaista pronssiosan; liitos tarkistetaan vesillelaskun jälkeen [arvio] | [omistaja 2026-12-07], [omistaja 2026-12-08] |
| Hydrauliöljyn jäähdytin Bowman EC100 | **Sarjaan merivesipäälinjaan**, koko virtaus jäähdyttimen läpi; rinnakkaishaaraa ei tehdä (päätös 2026-12-07). 1-vetoinen; nykyiset valurautakannet romutetaan (päätös 2026-12-07), uusien kansien vesiyhteen koko **⚠ ei tiedossa**. **Paikka: merivesilinjan loppupää, juuri ennen laidan ulostuloa** [omistaja 2026-12-08]; putkisto on tässä kohdassa pitkälti vesilinjan alapuolella [omistaja 2026-12-08], joten jäähdytin on ulostuloa alempana, pysyy sammutettuna täynnä vettä ja tyhjennetään talveksi [arvio]. Vesipuolelle ei tehdä ohitusta (päätös 2026-12-17). Ks. [oil-cooling](../hydraulics/design/oil-cooling.md#merivesi) | [omistaja 2026-12-07], [omistaja 2026-12-08] |
| Meriveden ulostulo | Vesi johdetaan **54 mm:n kupariputkella laidan läpi ulos, arviolta noin 40 cm vesilinjan yläpuolelle** [omistaja 2026-12-08, arvio]. Linjan loppupää on 54 mm:n kupariputkea; letkua käytetään vain lyhyinä pätkinä liitoksissa. **Ulostulossa ei ole sulkuventtiiliä eikä takaiskuventtiiliä**, pelkkä suora putki ulos. Pakosarjan 1":n lähtö yhtyy samaan putkeen. Huom. [yleistieto, arvio]: noin 40 cm:n korkeudella ulostulo jää veden alle vain kovassa aallokossa tai suuressa kallistumassa, joten sulkuventtiili ei ole välttämätön; riski on pieni, kunhan liitosletkuissa on kaksi kiristintä ja ne tarkistetaan kausittain. Sulkuventtiili ulostulossa olisi lisävarmistus, mutta kiinni unohtuessaan se katkaisisi koneen jäähdytysveden | [omistaja 2026-12-08] |
| Pakosarjan lähtö (1") → kupariputki 54 mm | Pakosarjalta tuleva linja liitetään **T-haaralla** 54 mm:n kupariputkeen (sanelun "THR:llä" tarkoitti T-haaraa [omistaja 2026-12-08]). Käytetään **valmista supistavaa T:tä** (54 mm × noin 1") [omistaja 2026-12-08] | [omistaja 2026-12-07] |
| Tyhjennys merivaihteen jäähdyttimen jälkeen | Jäähdyttimen jälkeen putki kääntyy ylöspäin. **Mutkan tilalle tulee T-haara**, jonka pohjaan kierresovite tyhjennystä varten (talvisäilytys) [omistaja 2026-12-09]. Toteutus [arvio]: T:n läpimeno pystyyn (alas tyhjennys, ylös nouseva putki), haara vaakaan jäähdyttimeltä tulevalle putkelle. Tyhjennyksen koko vähintään 3/4", mieluummin 1", ettei hiekka ja kasvusto tuki sitä; sovitteeseen **palloventtiili ja tulppa** (pronssi tai DZR-messinki, ei tavallista messinkiä). T:n painehäviö on noin 1,3 m/s:n nopeudella (150 l/min, 54 mm) vain noin 0,01 bar suurempi kuin mutkan [laskelma]. **Turvallisuus:** kohta on vesilinjan alapuolella ja yhteydessä mereen pumpun kautta, kun pohjaventtiili on auki, joten tyhjennys avataan vain pohjaventtiili kiinni (kilpi venttiilin viereen) | [omistaja 2026-12-09] |

### Huoltosyöttö: pohjaventtiilin T-haara

Suunnitelma [omistaja 2026-12-08], osat ja huomiot [arvio]:

| Osa (alhaalta ylös) | Huomio |
|---|---|
| Groco IBV-2000, lähtö 2" NPT sisäkierre | olemassa |
| Kaksoisnippa 2" NPT (ulko–ulko), mahdollisimman lyhyt | pitää pinon matalana, jolloin venttiiliin kohdistuu vähemmän vääntöä |
| T-kappale 2" (kolme sisäkierrettä) | läpimeno pystyyn, haara sivulle |
| Läpimenoon: **letkukara 2" NPT ulkokierre × 2":n letku** (esim. Groco PTH-2000) | ainoa osa, jota ei ole omasta takaa; sama osa kuin aiemmin kirjattu letkuyhde |
| Haaraan: supistus (esim. 2" → 1" tai 1 1/4"), **oma sulkuventtiili** ja tulppa tai letkuliitin | haara on vesilinjan alapuolella, joten siihen kaksinkertainen sulku: venttiili ja tulppa |

- **Kaikkien kierteiden pitää olla NPT:tä.** Eurooppalaiset varaosat ovat yleensä BSP-kierteisiä,
  eikä 2":n BSP tiivisty NPT:hen (11 ja 11,5 kierrettä tuumalla). Omasta takaa löytyvien osien
  kierre **⚠ tarkista** ennen asennusta. Jos T on BSP-kierteinen, tarvitaan sovite heti venttiilin
  jälkeen (NPT-ulkokierre × BSP).
- **Ensin tarkistetaan omat varastot** sopivien liitoskappaleiden osalta, ennen kuin mitään
  tilataan [omistaja 2026-12-09].
- **NPT:n ja BSP:n erottaminen sisäkierteestä** [yleistieto]:
  - *Merkinnät:* NPT, G, Rp, Rc, R tai BSP osan kyljessä ratkaisee, jos sellainen on.
    Amerikkalaiset osat (Groco) ovat NPT:tä, eurooppalaiset LVI- ja veneosat yleensä BSP:tä.
  - *Nousu:* 2":n NPT:ssä on 11,5 kierrettä tuumalla (nousu 2,209 mm), BSP:ssä 11 (2,309 mm).
    Kierrekammalla ero näkyy heti. Ilman kampaa: mittaa viiden kierteen matka, NPT noin 11,0 mm
    ja BSP noin 11,5 mm.
  - *Kartio:* NPT-sisäkierre on kartiomainen (reikä kapenee sisäänpäin). BSP-sisäkierre on
    liitoskappaleissa yleensä suora (G tai Rp).
  - *Profiili:* NPT 60° ja tasaiset harjat, BSP 55° ja pyöristetyt harjat (kierrekampa näyttää).
  - *Sovituskoe:* tunnettu ulkokierre käsin sisään. Oikea pari kiertyy tasaisesti useita
    kierroksia ja kiristyy vähitellen; väärä pari menee 1–2 kierrosta ja jumittuu tai jää
    heilumaan.
  - *Halkaisijasta ei voi päätellä:* 2":n koossa NPT ja BSP ovat lähes saman kokoisia.
- **Materiaali:** pronssi tai sinkkikadonkestävä (DZR) messinki. Tavallinen messinki ja
  galvanoitu teräs eivät kelpaa vesilinjan alapuolelle.
- **Tiivistys:** pellava ja putkikitti kuten läpiviennin kierteessä (päätös 2026-12-08).
- **Käyttö:** pohjaventtiili kiinni, huoltohaara auki, ja kone imee veden tai glykolin
  astiasta. Pumppu ottaa tyhjäkäynnillä noin 75 l/min (**⚠ vahvistamatta**), eli tavallinen
  puutarhaletku (noin 15–20 l/min) ei riitä yksin: impelleri käy osin kuivana. Syöttö astiasta tai
  saavista väljällä letkulla (vähintään 1"), ja haaran koko sen mukaan.
- **Paineveden kytkeminen suoraan huoltohaaraan** (kysymys [omistaja 2026-12-09]; [arvio]):
  onnistuu makeavesihuuhteluun, mutta vain näillä ehdoilla:
  - **Vain koneen käydessä.** Seisova impelleripumppu ei päästä vettä läpi, joten verkoston
    paine (noin 3–6 bar) jäisi imupuolen osiin: suodattimeen, polttoaineenjäähdyttimeen,
    letkuliitoksiin ja pumpun akselitiivisteeseen. Niitä ei ole tehty paineelle (suodattimen
    painekesto **⚠ ei tiedossa**). Hana avataan vasta koneen käydessä ja suljetaan ennen
    sammutusta.
  - **Letku ei riitä pumpulle:** hanasta tulee noin 15–20 l/min, pumppu ottaa tyhjäkäynnillä
    noin 75 l/min. Pumppu käy vajaalla vedellä; lyhyt huuhtelu tyhjäkäynnillä käy, mutta
    kierroksia ei nosteta eikä konetta käytetä näin pitkään.
  - **Takaiskuventtiili** letkuun, ettei merivesikierron vesi pääse takaisin vesijohtoon.
  - Vegalla ei ole märkäpakoa, joten vesi ei voi nousta pakoputkea pitkin koneeseen.
  - **Suositus:** letku saaviin ja pumppu imee saavista. Silloin linjaan ei tule painetta,
    veden riittävyyden näkee pinnasta, ja sama järjestely käy glykolin syöttöön.
- **Vikatilanne:** jos huoltohaaran venttiili jää auki pohjaventtiilin ollessa auki, merivesi
  pääsee haarasta alukseen. Siksi haaraan venttiilin lisäksi tulppa, ja venttiili merkitään.
- Joustoletku tuetaan niin, ettei se väännä korkeaa venttiilipinoa.
- **2":n NPT–BSP-sovitenippa, hakutulokset 2026-12-08** (hakukoneen tiivistelmistä, sivuja ei
  avattu; hinnat ja saatavuus **⚠ tarkista**):
  - [Nero HN32TN](https://www.nero.co.uk/Catalogue/Fittings/Hydraulic/Hydraulic-Fittings-Seals/Hexagon-Nipple-BSPTNPT):
    2" BSPT × 2" NPT -kuusionippa, ruostumaton 316, noin 124 £ (alv 0 %), Iso-Britannia.
  - [McMaster-Carr 5832T13](https://www.mcmaster.com/products/brass-bspt-to-npt-pipe-adapters):
    2" BSPT × NPT -nippa, punamessinki (230), Yhdysvallat; hinta **⚠ ei tiedossa**.
  - [Zoro](https://www.zoro.com/zoro-select-hex-nipple-304-ss-2-mnpt-x-m-bspt-zusa-pf-8381/i/G300420918/):
    2" NPT × BSPT -kuusionippa, ruostumaton 304, noin 77 $, Yhdysvallat.
  - Pronssista 2":n sovitenippaa ei löytynyt. Suomalaisilta toimittajilta (Würth, Mittaletku)
    löytyi BSP–NPT-nippoja vain 1":n kokoon asti.
  - **Suositus [arvio]:** vältä sovite 2":n koossa. Letkukara tilataan joka tapauksessa, joten
    samalla voi tilata NPT-kierteisen pronssisen kaksoisnipan ja T-kappaleen. Kierre muunnetaan
    vasta pienessä huoltohaarassa (1":n NPT–BSP-nippoja saa Suomesta). Ruostumaton nippa
    pronssiosien välissä vesilinjan alapuolella on huonoin vaihtoehto (rakokorroosio kierteissä
    ja galvaaninen pari); 304 ei kelpaa meriveteen lainkaan.
- **Pronssinen T-kappale 1":n haaralla, hakutulokset 2026-12-09** (hakukoneen tiivistelmistä,
  sivuja ei avattu; hinnat, seos ja toimitus Suomeen **⚠ tarkista**):
  - [Legend Valve 2 × 2 × 1"](https://m.ferguson.com/product/legend-valve-fitting-2-x-2-x-1-in-threaded-bronze-reducing-tee-l310435nl/_/R-5077750):
    valettu lyijytön pronssi, kolme NPT-sisäkierrettä, Ferguson (Yhdysvallat). Juuri haettu
    osa; hinta **⚠ ei tiedossa**.
  - [LFS Marine: pronssinen T 2" NPT](https://www.lfsmarineoutdoor.com/Bronze-Pipe-Tees)
    (tasakokoinen, tuotenumero 44-258) ja West Marinen
    [Seafit-pronssi-T:t](https://www.westmarine.com/seafit-bronze-tee-fittings-npt-P011_332_001_011.html):
    venealan tasakokoisia NPT-T:itä; haara supistetaan pronssisella supistusnipalla 2" → 1".
  - Kaksoisnippa: [Groco PN-2000](https://www.lifeofsailing.com/products/groco-bronze-pipe-nipple-2-npt-pn-2000),
    pronssi, 2" NPT.
  - BSP-kierteisenä löytyi Maestrinin pronssisia tasakokoisia T:itä
    ([ASAP Supplies](https://asap-supplies.com/products/maestrini-bronze-equal-tee-fitting-female-ports-1-bsp-415105),
    Iso-Britannia), mutta ei 2":n T:tä 1":n haaralla.
  - **Suositus [arvio]:** tasakokoinen 2":n NPT-pronssi-T ja pronssinen supistusnippa on
    helpoimmin saatava yhdistelmä, ja sen voi tilata samalta venealan myyjältä kuin letkukaran
    ja kaksoisnipan.
- **Tasakokoinen pronssi-T 2 × 2 × 2" NPT, hakutulokset 2026-12-09** (Kahalta ei välttämättä
  löydy T:tä [omistaja 2026-12-09]; hakukoneen tiivistelmistä, sivuja ei avattu; hinnat ilman
  rahtia ja veroja, toimitus Suomeen **⚠ tarkista**; kaikki myyjät Yhdysvalloissa):
  - Midland Metal 44-258, pronssi, 125 lb: [NABCO Parts](https://www.nabcoparts.com/products/2-bronze-tee)
    noin 155 $, myös [LFS Marine](https://www.lfsmarineoutdoor.com/Bronze-Pipe-Tees) ja
    [boatid.com](https://boatid.com/midland-metal/2-npt-f-bronze-tee-fitting-mpn-44258.html).
  - Smith-Cooper 2" pronssi-T, luokka 125, lyijytön: [Zoro](https://zoro.com/smith-cooper-tee-2-125-brz-nl-4385008170/i/G1556033)
    noin 43 $.
  - Legend 310-108NL, valettu lyijytön pronssi, 125 lb: [G.T. Sanders](https://gtsanders.com/Product/BRASSTEEN).
  - [Buy Fittings Online](https://buyfittingsonline.com/pipe-fittings-bronze-npt-threaded-tees-ul-listed-2-inch-125-lb):
    2" NPT -pronssi-T, 125 lb, UL-listattu.
  - Eurooppalaista myyjää 2":n NPT-pronssi-T:lle ei löytynyt; Euroopan varastot ovat BSP-kierteisiä.
  - **Vaihtoehto ilman kierre-T:tä [arvio]:** venttiiliin vain letkukara (Groco PTH-2000) ja
    huoltohaara tehdään heti sen jälkeen **juotettavalla supistavalla kupari-T:llä**, samaan
    tapaan kuin pakosarjan haara paluulinjassa. Kupariputkea on omasta takaa, eikä NPT-osia
    tarvita letkukaran lisäksi. Haitta: yksi letkuliitos lisää imupuolella (pitää olla ilmatiivis,
    kaksi kiristintä), ja 2":n letkun sovitus 54 mm:n putkeen **⚠ tarkista**.
- Groco myy tähän tarkoitukseen myös valmista huoltosovitetta (SSC-sarja); sopivuus ja hinta
  **⚠ tarkista**, jos omista osista ei saada NPT-yhteensopivaa kokoonpanoa.

### Talvisäilytys: glykolitäyttö vai kuivaksi laskeminen

Kysymys [omistaja 2026-12-09]. Suositus [arvio, yleistieto; ei päätetty]: **huuhtelu makealla
vedellä ja täyttö laimennetulla propyleeniglykolilla** huoltosyötön T-haaran kautta.

| | Glykolitäyttö | Kuivaksi laskeminen |
|---|---|---|
| Jäätymissuoja | suojaa kaikkialla, minne seos kulkee, myös taskuissa | vain jos linja tyhjenee kokonaan; jäänyt vesi jäätyy ja voi rikkoa osia |
| Vegalla | onnistuu huoltosyötön kautta kone käyden | vaikea: suodatin, polttoaineenjäähdytin, pumppu, merivaihteen jäähdytin, EC100 ja paluulinja ovat vesilinjan alapuolella, ja niihin jää vettä ilman omia tyhjennystulppia |
| Korroosio | makea vesi ja inhiboitu glykoli seisovat putkissa; suolainen vesi on huuhdeltu pois | kuiva kupronikkeli ei syövy, mutta puolikuivaksi jäänyt suolainen linja on huonoin |
| Impelleri | pysyy kosteana | kuivana se jäykistyy ja voi tarttua; irrotetaan talveksi |
| Työ ja kulut | glykoli ja noin puolen tunnin työ | monta tyhjennyskohtaa avattava ja paineilmalla puhallettava |

Menettely [arvio]:

1. Pohjaventtiili kiinni, huoltohaara auki. Makeaa vettä astiasta kone tyhjäkäynnillä, kunnes
   ulostulosta tulee makeaa vettä.
2. Glykoliseos samalla tavalla, kunnes ulostulosta tulee seosta selvästi värjäytyneenä. Kone
   sammutetaan heti, ettei impelleri käy kuivana.
3. Huoltohaara kiinni ja tulppa paikalleen. Pohjaventtiili pysyy kiinni talven.
4. Ulostulosta tulevan seoksen pakkaskestävyys mitataan (refraktometri), koska linjaan jäänyt vesi
   laimentaa seosta.

- **Propyleeniglykoli, ei etyleeniglykolia:** seos päätyy keväällä ulostulosta ulos.
  Etyleeniglykoli on myrkyllistä. Seos otetaan silti talteen astiaan ulostulon alta sekä
  syksyllä että keväällä, eikä sitä lasketa mereen.
- **Vahvuus:** noin 50 % propyleeniglykolia jäätyy noin −34 °C:ssa, 40 % noin −21 °C:ssa
  [yleistieto, **⚠ tarkista** tuotteen taulukosta]. Mitoitetaan linjassa olevan, laimentuneen
  seoksen mukaan.
- **Määrä:** merivesikierron tilavuus **⚠ ei tiedossa**. Pumppu ottaa tyhjäkäynnillä noin
  75 l/min (**⚠ vahvistamatta**), joten astian pitää olla iso ja syöttöletkun väljä.
- **Polttoaineenjäähdytin ja suodatin** täyttyvät samalla, koska ne ovat huoltohaaran jälkeen.
- **Vega talvehtii vedessä** [omistaja 2026-12-09]. Pohjaventtiili pysyy siis kiinni ja veden
  alla koko talven, eikä sitä voi tyhjentää. Seuraukset [arvio]:
  - Venttiilin alapuoli on yhteydessä mereen ja pysyy suunnilleen meriveden lämpöisenä.
  - **Suljetun palloventtiilin pallon onteloon jää vettä**, johon glykoli ei ylety, koska
    venttiili suljetaan ennen glykolin syöttöä. Jos konehuone jäätyy, ontelon vesi voi jäätyä ja
    vaurioittaa venttiiliä. Onko Groco IBV-2000:ssa tyhjennystulppa tai muu keino ontelon
    suojaamiseen, **⚠ tarkista** valmistajan ohjeesta.
  - Varmin suoja on pitää konehuone talvella plussan puolella (ks. [heating](../heating/current-system.md))
    tai eristää venttiili ja läpivienti.
  - Venttiilin yläpuoli T-haaroineen täyttyy glykoliseoksella, kun seos syötetään huoltohaarasta.
- Jos konetta käytetään talvella, merivesi huuhtelee glykolin pois, ja täyttö tehdään uudelleen.
- EC100:n valmistajan (Bowman) talvisäilytysohje **⚠ tarkista**.
- **Tyhjennys merivaihteen jäähdyttimen jälkeen** (T-haara mutkan tilalla [omistaja 2026-12-09], ks.
  [Suunnitellut liitokset](#suunnitellut-liitokset)) [arvio]: glykolitäytössä siitä voi keväällä
  laskea seoksen talteen ja syksyllä ottaa näytteen pakkaskestävyyden mittausta varten.
  Kuivaksi laskemisessa se tyhjentää vain oman matalan kohtansa: EC100, pumppu, suodatin ja
  polttoaineenjäähdytin tarvitsevat silti omat tyhjennyksensä. Pohjalle kertyvä liete
  huuhtoutuu tyhjennyksestä pois samalla.

## 2. Veneellä olevat osat

| Osa | Tieto | Lähde |
|---|---|---|
| Kupariputket | Ulkohalkaisija **54 mm** (kupariputken vakiokoko; ulkohalkaisija oletettu, **⚠ tarkista**). Putkea on omasta takaa, eikä sitä tarvitse ostaa [omistaja 2026-12-08]. Pituudet ja seinämävahvuus **⚠ ei tiedossa**. **Putkisto merivaihteen jäähdyttimeltä ulostuloon on olemassa** (omasta takaa); tyhjennys-T tehdään siihen nousevan mutkan kohdalle [omistaja 2026-12-09] | [omistaja 2026-12-07], [omistaja 2026-12-08] |
| Joustoletku läpiviennistä raakavesisuodattimelle | Letku on omasta takaa [omistaja 2026-12-08]. Koko oletettavasti 2" kuten tulolinja, **⚠ tarkista**, että se sopii Groco PTH-2000:n letkukokoon. Raakavesisuodattimen malli ja liitännät **⚠ ei tiedossa** | [omistaja 2026-12-08] |

| Supistusletku (silikoni, sininen) ID 45/54 | Sisähalkaisijat 45 mm ja 54 mm: liittää 44–44,5 mm:n putket/päädyt 54 mm:n kupariputkeen. **Tarvitaan 3 kpl: 2 suoraa ja 1 silikoninen 90° supistuskäyrä 45/54** merivaihteen öljynjäähdyttimen **tulopuolelle** [omistaja 2026-12-08, omistaja 2026-12-09]. Lähtöpuolella on suora supistusletku ja sen jälkeen tyhjennys-T. Kuva: [img/reducer-hose-45-54.jpg](img/reducer-hose-45-54.jpg) | [omistaja 2026-12-07], [omistaja 2026-12-08] |

Huomioita [arvio]:
- 54 mm on hieman yli 2" (50,8 mm). Jos kupariputkea käytetään tulolinjassa, letkuliitoksiin tarvitaan
  noin 54–55 mm:n sisähalkaisijan letku tai supistus 2":iin. 45/54-supistusletku hoitaa
  liitoksen 44–44,5 mm:n osista kupariputkeen.
- Kupari kestää merivettä, mutta sitä ei pidä yhdistää suoraan ruostumattomaan teräkseen tai
  alumiiniin (galvaaninen korroosio). Pronssi- ja messinkiosat sopivat kuparin kanssa paremmin.

## 3. Avoimet kysymykset

- [x] Pakosarjan lähdön koko: 1" ulkohalkaisija [omistaja 2026-12-07]
- [x] Minne pakosarjalta lähtevä vesi johdetaan: **laidan läpi**, pakosarjan 1":n lähtö yhtyy samaan 54 mm:n kupariputkeen, joka johtaa ulos hieman vesilinjan yläpuolelle (ei märkäpakoa) [omistaja 2026-12-08]
- [ ] Päätä paluulinjan järjestys: helpoin merivaihteen jäähdytin → pakosarjan T-haara → EC100 (ei ohitusta, päätös 2026-12-17) → laita [omistaja 2026-12-08], ks. [Linjan kulku](#linjan-kulku-karkea-suunnitelma-2026-12-08)
- [ ] Virtauksen jako päähaaran ja pakosarjan 1":n haaran kesken
- [ ] Meriveden lämpenemä koneen läpi kuormalla (merivaihteen jäähdyttimelle ja EC100:lle tulevan veden lämpötila)
- [x] Veden reitti: suodatin → polttoaineenjäähdytin → pumppu → päähaara (lämmönvaihdin → merivaihteen jäähdytin) ja 1":n haara (pakosarja) → paluulinja [omistaja 2026-12-08]
- [x] Ulostulon korkeus vesilinjasta: arviolta noin 40 cm [omistaja 2026-12-08]; sulkuventtiili ei ole välttämätön [arvio]
- [ ] Veden reitti koneessa: kulkeeko vesi jälkijäähdyttimen (ahtimen puoli) kautta pakosarjalle
- [x] ~~Letkutyyppi: märkäpakoletku~~: märkäpakoa ei ole, vesi menee laidan läpi; liitoksissa lyhyet merivesi- tai silikoniletkut [omistaja 2026-12-08]
- [ ] Talvisäilytys: päätä glykolitäyttö vai kuivaksi laskeminen (suositus glykoli, ks. [Talvisäilytys](#talvisäilytys-glykolitäyttö-vai-kuivaksi-laskeminen)); merivesikierron tilavuus
- [x] Talvityhjennyksen kohta: T-haara merivaihteen jäähdyttimen jälkeiseen nousevaan mutkaan, pohjaan kierresovite [omistaja 2026-12-09]
- [x] Silikoninen 90° supistuskäyrä tulee merivaihteen jäähdyttimen tulopuolelle, ei tyhjennys-T:n kohtaan [omistaja 2026-12-09]
- [ ] Tyhjennys-T:n toteutus: 54 mm:n kupari-T korvaa nousevan mutkan nykyisessä putkistossa; tyhjennyksen koko (vähintään 3/4"), sovite, palloventtiili ja tulppa; mahtuuko astia alle
- [x] Talvehtiiko Vega vedessä vai nostettuna: vedessä [omistaja 2026-12-09]
- [ ] Pohjaventtiilin (Groco IBV-2000) pallon ontelon jäätymissuoja talvella: tyhjennystulppa, eristys vai konehuoneen lämmitys
- [x] Läpiviennin kierrekoko: 2" NPT [omistaja 2026-12-07]
- [x] Läpiviennin kierteen tiivistys: pellava ja putkikitti, omasta takaa [omistaja 2026-12-08]
- [ ] Hanki letkuyhde merivesiläpivientiin: **Groco PTH-2000** sopii läpivientiin [omistaja 2026-12-07]. Tuotteen tietoja (materiaali, kierre, letkukoko) ei tarkistettu valmistajan sivulta, koska sivu ei auennut istunnossa; varmista ennen tilausta, että se on 2" NPT × 2":n letku
- [ ] Huoltosyötön T-haara: tarkista omien osien kierteet (NPT vai BSP) ja materiaali; valitse haaran koko, sulkuventtiili ja tulppa; letkukara tulee T:n läpimenoon venttiilin sijaan [omistaja 2026-12-08]
- [ ] Hanki **2 kpl** 90° kupariputken käyriä 54 mm:n kupariputkelle (juotettava, ei puristusliittimiä [omistaja 2026-12-25]; ei 2":n eli 50,8 mm:n käyriä [arvio], **⚠ tarkista** putken ulkohalkaisija) **moottorilta tulevan putken ja merivaihteen jäähdyttimen väliseen osuuteen** [omistaja 2026-12-09]. Historia: alun perin 4 kpl [omistaja 2026-12-07], yksi korvattu silikonisella 90° supistuskäyrällä jäähdyttimen tulopuolella [omistaja 2026-12-08], nyt 2 kpl "näillä näkymin" [omistaja 2026-12-09]
- [ ] Hanki tyhjennys-T (ellei löydy omasta takaa **⚠ tarkista**): 54 mm:n juotettava kupari-T (haara alas), haaraan juotettava kierresovite (vähintään 3/4"), pronssinen tai DZR-palloventtiili ja tulppa
- [ ] Hanki 45/54-supistusletkut: 2 kpl suoria ja 1 kpl 90° käyrä (silikoni, merivaihteen öljynjäähdyttimen tulopuolelle) ja niihin kiristimet (2 kpl kumpaankin päähän, A4)
- [x] Kupariputken (54 mm) hankinta: putkea on omasta takaa [omistaja 2026-12-08]
- [x] Joustoletku läpiviennistä raakavesisuodattimelle: on omasta takaa [omistaja 2026-12-08]
- [ ] Raakavesisuodattimen malli ja liitäntäkoot
- [ ] Tarkista, tukeeko HALMET DS18B20-antureita (1-Wire)
- [ ] **Veneellä:** kuvaa merivesipumppu, haaroituskappale ja lämmönvaihtimen päädyt; onko niissä tulpattuja reikiä paineanturille, ja mikä on kierre
- [ ] Mittaa suodattimen jälkeisen letkun sisähalkaisija (oletus 54 mm [omistaja 2026-12-25]). Jos myös läpiviennin joustoletku on 54 mm, 2":n (50,8 mm) letkulle tehty Groco PTH-2000 voi olla sille väljä: vertaa karan ulkohalkaisijaan ennen tilausta
- [ ] Päätä merivesilinjan valvonta: paineanturi päähaaran alkuun, alipaineanturi imupuolelle ja kaksi pinta-lämpötila-anturia (paluulinja ja imupuoli), ks. [Valvonta](#valvonta-ehdotus-2026-12-08-ei-päätetty)
- [x] Kupariputken käyttökohde: merivesilinjan loppupää, joka johtaa laidan läpi ulos; pakosarjan lähtö liitetään siihen [omistaja 2026-12-08]
- [x] Pakosarjan lähdön liitos kupariputkeen: T-haara [omistaja 2026-12-08]
- [x] T-haaran toteutus: **valmis supistava T** juotetaan 54 mm:n kupariputkeen [omistaja 2026-12-08]
- [ ] Supistavan T:n haaran koko: kupariosat ovat metrisiä (esim. 54 × 28 mm), eikä 1" (25,4 mm) ole vakiokoko. Haaran tai siihen juotettavan putkenpätkän pitää sopia pakosarjalta tulevan 1":n letkun sisähalkaisijaan [arvio]; letkun koko **⚠ tarkista** ennen tilausta
- [ ] Hanki pakosarjan lähdön ja T-haaran väliin [omistaja 2026-12-08]:
  - noin 1 m **1":n kupariputkea**
  - 1 kpl **45° käyrä** 1":n kupariputkelle
  - 1 kpl **liitin (muhvi)** 1":n putkesta supistavan T:n haaraan
  Kupariputket ovat Euroopassa metrisiä: 1":tä lähin koko on 28 mm (amerikkalainen 1" nimelliskoko on ulkohalkaisijaltaan 28,6 mm). Putken, käyrän, liittimen ja T:n haaran pitää olla samaa kokoa, **⚠ tarkista** ennen tilausta [arvio]
- [x] Liitos pakosarjan 1":n lähdöstä kupariputkeen: **lyhyt letkunpätkä** [omistaja 2026-12-08]
- [ ] Hanki letkunpätkä ja 2 kpl A4-kiristimiä pakosarjan lähdön ja 28 mm:n kupariputken väliin. Lähtö on 1" (25,4 mm) ja kupariputki 28 mm, joten letku on 25 mm:n silikoniletku, joka venyy 28 mm:n putkelle, tai supistusletku 25/28 [arvio]. Letkun pitää kestää pakosarjalta tulevan veden lämpö (silikoni tai lämmönkestävä jäähdytysvesiletku) [arvio]; onko letkua omasta takaa, **⚠ ei tiedossa**
- [ ] Meriveden tulolinjan 2": ulko- vai sisähalkaisija
- [ ] Merivaihteen jäähdyttimen materiaalit (valurautaiset kannet syöpyvät merivedessä kuten EC100:n) ja kunto: avataan ja tarkistetaan
- [ ] Merivaihteen jäähdyttimen varaosa: mittaa rungon pituus ja halkaisija, päätyjen vesiyhteet (44 mm), öljyliitäntöjen kierre ja keskiöväli sekä kiinnitys; pyydä myyjältä samat mitat ja kuva ennen tilausta, koska numerolla Q08-02-00A myydään eri pituisia jäähdyttimiä [hakutulos 2026-12-17]
- [x] Hydrauliöljyn jäähdyttimen (EC100) paikka sarjassa: linjan loppupää ennen laidan ulostuloa [omistaja 2026-12-08]
- [ ] EC100:n liitokset 54 mm:n kupariputkeen: uudessa EC100-890-2:ssa on yhteet 45 mm:n letkulle [hakutulos, **⚠ tarkista**], joten liitokseen sopivat samat 45/54-supistusletkut kuin merivaihteen jäähdyttimellä (2 kpl lisää) [arvio]; (linjan loppupää on 54 mm:n kuparia [omistaja 2026-12-08]) ja uusien kansien vesiyhteen koko
- [x] Laidan ulostulo: suora 54 mm:n putki, ei sulku- eikä takaiskuventtiiliä [omistaja 2026-12-08]
- [x] Merivesipumpun putken 44,5 mm on ulkohalkaisija [omistaja 2026-12-07]
