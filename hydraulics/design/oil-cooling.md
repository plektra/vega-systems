# Hydrauliöljyn lämpökuorma ja jäähdytys

> **Tila:** Selvitys, päivitetty 2026-10-23, 2026-10-26 (paluulinjan letkukoko ja paluiden
> yhdistäminen), 2026-10-27 (jäähdyttimen asento, U11:n vuotolinja, malli EC100 tunnistettu) ja
> **2026-11-03 (lämpökuormat päivitetty PVH57:lle ja PVG 32:lle; F1-61:n lämpölaskelmat siirretty
> arkistoon [archive/oil-cooling-f1-61](archive/oil-cooling-f1-61.md))** ja **2026-12-07 (jäähdytin
> avattu: päätykannet valurautaa ja syöpyneet, 1-vetoinen, osa putkista lähes tukossa, ks.
> [Kunto](#kunto-avattuna-2026-12-07)) ja **sarjakytkentä merivesipäälinjaan päätetty
> (2026-12-07)**, ks. [Merivesi](#merivesi), ja **2026-12-08 (paikka merivesilinjan loppupäässä
> ennen laidan ulostuloa; hätäohituksen mitoitus; termostaattisen ohitusventtiilin haku; käsiohitus päätetty)** ja **2026-12-17 (ohitusventtiilin laippa ja
> kiinteistöautomaation moottori selvitetty)**. Muuten ei vielä päätöstä.
> Laskelmat ovat arvioita [laskelma]; oletukset on kerrottu kunkin taulukon yhteydessä. Tausta:
> [current-system.md](../current-system.md), [p2-variable-pump](p2-variable-pump.md).

## Yhteenveto

- **PVH57 poistaa suurimman lämmönlähteen:** se tuottaa vain sen virtauksen, jonka kuormat
  ottavat, joten ylimäärää ei kuristeta lämmöksi koneen kierroksista riippumatta (F1-61:llä
  1800 rpm:llä noin 38 kW, ks. [arkisto](archive/oil-cooling-f1-61.md)). Keulapotkurin käytössä
  lämpöä syntyy arviolta **noin 3–6 kW** (häviöt pumpussa, PVG 32:ssa, letkuissa ja moottorissa).
- **Säiliö ja letkut luovuttavat itsestään vain noin 0,5 kW**, joten pienetkin jatkuvat kuormat
  nostavat öljyn pitkällä matkalla korkealle.
- **Varalla oleva Bowman EC100** kestää 92 l/min ja jäähdyttää merivedellä noin 7–9 kW. Se
  riittää kaikkiin jatkuviin kuormiin ja keulapotkurin käyttöön tyhjäkäynnillä. Tyyppikilven ja
  rungon pituuden perusteella kyseessä on **EC100 eikä EC80** (2026-10-27), ks.
  [Malli](#malli-ec100-vai-ec80).
- **Avattuna 2026-12-07:** päätykannet ovat **valurautaa** (makean veden versio), ei pronssia, ja
  ne ovat syöpyneet. Kansissa ei ole väliseiniä, joten jäähdytin on **1-vetoinen**. Osa putkista on
  lähes tukossa. Merivesikäyttöön tarvitaan uudet pronssiset päätykannet tai muu ratkaisu, ks.
  [Kunto](#kunto-avattuna-2026-12-07).
- **Suositus:** EC100 kaikkien piirien yhteiseen paluulinjaan ohitusventtiilin kanssa ja öljyn
  lämpötila-anturi. **Merivesipuoli kytketään sarjaan koneen merivesipäälinjaan (päätös
  2026-12-07)**; rinnakkaishaaraa ei tehdä, ks. [Merivesi](#merivesi). Lämmön takia kierroslukitusta ei PVH57:llä
  tarvita.

## Mistä lämpö tulee

Kaikki teho, jota toimilaitteet eivät muuta työksi, päätyy öljyyn:
**lämpö (kW) = virtaus (l/min) × painehäviö (bar) / 600**.

1. **Kuristus korkeassa paineessa:** PVH57:llä vain PVG 32:n kompensaattorin ja karan yli jäävä
   paine-ero (noin 20 bar) kerrottuna kuorman virtauksella, esim. 33 l/min × 20 bar ≈ 1,1 kW.
   Kiinteällä pumpulla (vanha järjestelmä, F1-61) koko ylimäärä kuristui lähes kuormapaineessa.
2. **Komponenttien häviöt:** pumppu, venttiilit, letkut ja keulapotkurin moottori, yhteensä
   muutamia kilowatteja keulapotkurin käydessä.
3. **Ohjauspiiri:** orbitrolin läpivirtaus ja RPF3:n ylimäärä, jatkuvasti noin 0,2–0,7 kW.

## Lämpökuormat ja lämpeneminen

> Päivitetty 2026-11-03 PVH57:lle ja PVG 32:lle [laskelma, arvio]. F1-61:n alkuperäiset taulukot:
> [arkisto](archive/oil-cooling-f1-61.md).

**Keulapotkuri käytössä** (noin 33 l/min, pumppu noin 250 bar). Oletukset [arvio]: pumpun
kokonaishyötysuhde noin 85–90 % (noin 1,4–2 kW), PVG 32:n kompensaattori ja kara noin 20–25 bar
(noin 1,1–1,4 kW), letkut ja paluulinja noin 10 bar (noin 0,5 kW) sekä moottorin U11 sisäiset
häviöt noin 10–15 % sen tehosta (noin 1–2 kW, osa lämmöstä siirtyy keulan vaihteiston kautta veteen).
Yhteensä **noin 3–6 kW, kierroksista lähes riippumatta**. Lämpökapasiteetti on sama kuin aiemmissa
laskelmissa (80 l öljyä, säiliön ja letkujen teräs, noin 130 kJ/°C), ei jäähdytintä:

| Lämpö | 40 → 60 °C | 40 → 75 °C (Sleipnerin suositus enintään 75 °C) |
|---|---|---|
| ~3 kW | ~15 min | ~25 min |
| ~6 kW | ~7 min | ~13 min |

Tavallinen 1–2 minuutin manööveri nostaa öljyä noin 1–5 °C.

**Jatkuvat kuormat.** Säiliö ja letkut luovuttavat konehuoneeseen arviolta noin 20–25 W/°C
(säiliön pinta noin 1,7 m², letkut noin 0,5 m², luonnollinen konvektio). Tasapainolämpötilat 35 °C:n
konehuoneessa:

| Jatkuva kuorma | Öljyn tasapainolämpötila |
|---|---|
| Ohjauspumppu matka-ajossa (~0,5 kW) | noin 55–60 °C (40–45 °C:n konehuoneessa 65–70 °C) |
| PVH57 valmiustilassa ajossa (noin 20 bar, lähes nollatuotto) | **⚠ ei tiedossa** (kysy Danfossilta); mitataan ensimmäisellä kaudella |
| Ankkurivinssi tai painepesuri pitkään | riippuu kuormasta, ks. [loads.yaml](../loads.yaml); lasketaan, kun moottorien tiedot tiedetään |

## Bowman EC100 -jäähdytin (omistajilla varalla)

Omistajien tiedot [omistaja 2026-10-22]: Bowman EC100 -sarjan öljynjäähdytin, ollut aiemmin
käytössä **Masson-vaihteiston öljynjäähdyttimenä**. Sinkkianodi voidaan vaihtaa tarvittaessa.
~~Pronssiset päätykannet (marine-versio); putket kunnossa ja puhtaat.~~ **Korjattu 2026-12-07:**
avattuna päätykannet osoittautuivat valuraudaksi ja osa putkista lähes tukkeutuneiksi, ks.
[Kunto avattuna](#kunto-avattuna-2026-12-07).

Valmistajan tiedot ([Bowman EC Series Product Profile](https://ej-bowman.com/wp-content/uploads/2023/05/EC-Series-Product-Profile.pdf),
s. 1–2, luettu kuvana ja tekstinä):

| Kohde | EC100 |
|---|---|
| Suurin öljyvirtaus (vaippapuoli) | **92 l/min** |
| Painehäviö öljypuolella (ISO 46) | 0,09 bar / 25 l/min · 0,17 bar / 35 l/min · 0,26 bar / 45 l/min · 0,44 bar / 60 l/min |
| Jäähdytysteho, öljy 60 °C sisään, vesi 30 °C 40 l/min | 4,1 kW / 20 · 5,0 kW / 30 · 5,8 kW / 40 · 6,5 kW / 50 l/min öljyä |
| Jäähdytysteho, öljy 70 °C sisään, vesi 25 °C 50 l/min | 6,5 kW / 20 · 8,1 kW / 30 · 9,4 kW / 40 · 10,5 kW / 50 l/min öljyä |
| Merivesivirtaus, 3-vetoinen | vähintään 25 l/min, enintään 50 l/min (1-vetoinen 85–170, 2-vetoinen 40–80) |
| Vesipuolen painehäviö | 0,05 bar / 25 l/min · 0,19 bar / 50 l/min |
| Liitännät | öljy 3/4" BSP, vesi 3/4" BSP |
| Materiaalit | putket 90/10-kupronikkeli, vaippa alumiini, marine-päätykannet pronssi |
| Mitat ja paino | runko Ø84 mm, pituus noin 260 mm, 3,2 kg |
| Öljypuolen paineluokka | **⚠ ei ilmoitettu esitteessä**; asennetaan vain matalapaineiselle paluupuolelle |

**Teho Vegalla** [laskelma]: esitteen arvot on mitattu 25–30 °C:n vedellä. Kun säiliön öljy on
50–60 °C ja merivesi noin 15 °C, teho on suunnilleen lämpötilaeron suhteessa suurempi: **noin
7–9 kW 40 l/min:n öljyvirtauksella**. Se riittää:

- ✅ kaikkiin jatkuviin kuormiin (ohjaus, kytkin päällä tyhjäkäynnillä, ankkurivinssi);
- ✅ käytännössä jatkuvaan keulapotkurin käyttöön tyhjäkäynnillä (~8 kW);
- ❌ ei keulapotkurin käyttöön 1000–1800 rpm:llä (16–38 kW), joten kierroslukitus tarvitaan silti.

### Malli: EC100 vai EC80?

**Ratkaistu 2026-10-27: EC100.** Tyyppikilvessä lukee omistajan mukaan *EC10, 3249-2*, ja valmistus
on 07/88. Jäähdytinrungon pituus ilman päätylaippoja on **185 mm** [omistaja 2026-10-27]. Päättely [arvio]:

- EC80:n kokonaispituus päätykansineen on vain 174 mm, joten 185 mm:n runko ei voi olla EC80.
  EC100:n kokonaispituus on 260 mm, josta päätykansiin jää noin 2 × 37 mm, mikä on uskottavaa.
- Koodin loppuosa **-2** vastaa luettelon EC100-koodeja (EC100-xxxx-**2**; EC80:llä -1).
- Merkintä **EC10** on valettu vaipan kylkeen (kuva alla), joten se ei ole kulunut kilpi.
  Todennäköisesti se on vaippavalun kokotunnus, joka vastaa EC100-kokoa [arvio]. Tätä ei löytynyt
  luettelosta, mutta pituus ja koodin -2 osoittavat samaan suuntaan.

  ![Vaipan valumerkintä EC10](../img/oil-cooler-ec10-casting.jpg)
  *Vaipan valumerkintä "EC10" [omistaja 2026-10-27].*
- Tyyppikilvessä on vain koodi **3249-2** ja päiväys **7/88** (E. J. Bowman (B'ham) Ltd); mallin
  nimeä kilvessä ei ole.

  ![Bowmanin tyyppikilpi 3249-2, 7/88](../img/oil-cooler-plate.jpg)
  *Tyyppikilpi [omistaja 2026-10-27].*
- Välikoodi **3249** on vanha (1988) versiokoodi, jota ei löytynyt nykyisistä luetteloista.
  Jäähdytin on avattuna todettu **1-vetoiseksi** [omistaja 2026-12-07], ks.
  [Kunto avattuna](#kunto-avattuna-2026-12-07). Bowman tai Lancing Marine voi kertoa koodin
  merkityksen.

Alla on alkuperäinen vertailu. Omistajat eivät olleet varmoja, onko jäähdytin EC100 vai pienempi
EC80 [omistaja 2026-10-23]. Bowmanin luettelo samoilla ehdoilla (ISO VG 37 -öljy, öljy ulos 50 °C,
öljyn painehäviö 1 bar, vesi sisään 25 °C, veden painehäviö 0,5 bar)
([EC Series Product Profile](https://ej-bowman.com/wp-content/uploads/2023/05/EC-Series-Product-Profile.pdf), luettu tekstinä):

| | EC80 | EC100 |
|---|---|---|
| Jäähdytysteho, merivesiversio (-3875-) | **4 kW** | **8 kW** |
| Jäähdytysteho, makean veden versio (-1425-) | 4 kW | 9 kW |
| Suurin öljyvirtaus | 80 l/min | 92 l/min |
| Suurin merivesivirtaus | 50 l/min | 50 l/min |
| Öljytilavuus | 0,26 l | 0,49 l |
| **Pituus (A)** | **174 mm** | **260 mm** |
| **Öljyliitäntä** | **1/2" BSP** | **3/4" BSP** |
| Paino | 2,4 kg | 3,2 kg |
| Tyyppikilven koodi | EC 80-xxxx-**1** | EC100-xxxx-**2** |

**Tunnistus:** mitta päästä päähän (noin 17 vai 26 cm) ja öljyliitäntöjen koko riittävät.
Tyyppikilven koodin numero kertoo samalla vesiversion (esim. 3875 = merivesi).

**Jos se on EC80** [laskelma, arvio]: teho Vegalla noin puolet EC100:sta eli **noin 3,5–4,5 kW**.
Se riittää:

- ✅ jatkuviin kuormiin (ohjaus matka-ajossa noin 0,5 kW, PVH57:n valmiustila);
- ✅ keulapotkurin käyttöön (noin 3–6 kW PVH57:llä, päivitetty 2026-11-03): pienellä kuormalla
  lämpö poistuu kokonaan, suurella öljy lämpenee hitaasti;
- ❓ pitkä vinssaus tai painepesuri: riippuu kuormasta.

Vegan käytössä (satamamanööverit lyhyitä, matka-ajossa P2 valmiustilassa) EC80 todennäköisesti
riittäisi, mutta EC100 antaa marginaalia. Uusi merivesi-EC100 maksaa noin **⚠ ei tiedossa**.

### Kunto avattuna (2026-12-07)

Jäähdytin avattiin ja putkipaketti vedettiin ulos vaipasta [omistaja 2026-12-07]:

![EC100:n putkipaketti vaipasta irrotettuna](../img/oil-cooler-tube-stack.jpg)
*Putkipaketti: putkilevyt päissä, välissä tukilevyt. Muutama putki on ruskea [omistaja 2026-12-07].*

![Syöpynyt valurautainen päätykansi](../img/oil-cooler-end-cover-corrosion.jpg)
*Päätykansi sisältä: punaiseksi maalattu valurauta, sisäpinta ruosteessa, yksi keskiaukko eikä
väliseinää [omistaja 2026-12-07].*

| Havainto | Tieto | Lähde |
|---|---|---|
| Päätykansien materiaali | **valurauta** (magneetti tarttuu, ruostuu); ei pronssia | [omistaja 2026-12-07] |
| Päätykansien kunto | sisäpinnat ruosteessa ja syöpyneet; jäljellä oleva seinämänvahvuus **⚠ ei tiedossa** (mitataan, kun ruoste on poistettu) | [omistaja 2026-12-07], kuva |
| Vetojen määrä | **1-vetoinen:** kummassakaan kannessa ei ole väliseinää | [omistaja 2026-12-07] |
| Putket | suurin osa puhtaita; **ruskeat putket lähes tukossa**, määrä **⚠ ei tiedossa** (kuvassa näkyy ainakin yksi) | [omistaja 2026-12-07] |
| Putkilevyt | messinki- tai pronssivärisiä, ei näkyvää syöpymistä [arvio kuvasta] | kuva |

**Mitä tämä tarkoittaa** [arvio]:

1. **Valurautakannet ovat makean veden versio.** Masson-vaihteiston jäähdyttimenä se on
   todennäköisesti ollut makean veden tai suljetun piirin käytössä. Merivedessä valurauta syöpyy
   nopeasti, joten nykyisiä kansia ei kannata käyttää merivesipiirissä pitkään.
2. **1-vetoinen jäähdytin tarvitsee paljon vettä.** Bowmanin luettelon mukaan 1-vetoisen
   merivesivirtaus on 85–170 l/min (3-vetoisen 25–50 l/min). Siksi jäähdytin kytketään **sarjaan
   merivesipäälinjaan** (päätös 2026-12-07), jolloin se saa koko pumpun tuoton (arvio noin
   75–190 l/min) ja veden nopeus putkissa on samaa luokkaa kuin 3-vetoisella sen omalla
   virtauksella. Tehoarviot (7–9 kW) on laskettu 3-vetoisen luettelotiedoista; 1-vetoisen
   valmistajan tehoarvoa hydrauliöljylle ei ole löytynyt (**⚠ ei tiedossa**).

   **Riittääkö 1-vetoinen? (arvio 2026-12-08)** [laskelma, arvio]:
   - *Veden nopeus putkissa:* 3-vetoisessa vesi kulkee kerrallaan kolmasosan putkista läpi, joten
     40 l/min vastaa nopeudeltaan 1-vetoisen 120 l/min:ää. Sarjakytkennässä 1-vetoinen saa noin
     75 l/min tyhjäkäynnillä (noin 0,6-kertainen nopeus), 110 l/min 1000 rpm:llä (noin 0,9) ja
     190 l/min 1800 rpm:llä (noin 1,6).
   - *Öljypuoli ratkaisee:* vaippa ja öljyn kulku ovat samat kuin luettelon EC100:ssa, ja
     öljypuolen lämmönsiirto on tällaisessa jäähdyttimessä yleensä heikompi kuin vesipuolen.
     Vesipuolen hitaampi virtaus tyhjäkäynnillä pudottaa kokonaistehoa siksi vain vähän,
     arviolta noin 10–20 %. Runsas vesivirta pitää myös veden lämpenemisen pienenä (8 kW
     75 l/min:llä noin 1,5 °C), mikä parantaa tehoa.
   - *Tulos:* noin **6–9 kW**, kun öljy on 50–60 °C ja merivesi 15 °C; pienin tyhjäkäynnillä.
     Keulapotkurin käytössä lämpöä syntyy noin **3–6 kW** ja matka-ajossa alle 1 kW, joten teho
     **riittää marginaalilla** myös satamamanöövereissä tyhjäkäynnillä. 20–22 °C:n kesävedellä teho
     pienenee noin 15–20 %, ja sekin riittää.
   - *Varmistus:* öljyn lämpötila-anturi (päätetty 2026-10-23) näyttää ensimmäisellä kaudella,
     pysyykö öljy alle 60 °C:n.
3. **Tukkeutuneet putket** avataan ja puhdistetaan (esim. muovinen tai messinkinen puhdistustanko
   ja harja, ei teräsporaa, joka vahingoittaa kupronikkeliputken seinämää). Jos putki ei aukea tai
   vuotaa, sen voi tulpata; muutaman putken tulppaus pienentää tehoa vain vähän.

**Vaihtoehdot** [arvio; omistajat päättävät]:

Vaihtoehto C (sarjakytkentä) on päätetty 2026-12-07. Kansien materiaali on silti valittava A:n ja
B:n välillä. Jäähdytin pysyy 1-vetoisena [omistaja 2026-12-07].

| | A: uudet pronssiset 1-vetoiset merivesikannet | B: nykyiset kannet kunnostettuina ❌ hylätty 2026-12-07 (kannet romutetaan) | C: 1-vetoinen sarjaan päämerivesilinjaan ✅ päätetty 2026-12-07 |
|---|---|---|---|
| Mitä tehdään | tilataan Bowmanin pronssiset merivesikannet | ruoste pois, seinämä tarkistetaan, sisäpinta epoksoidaan | koko merivesi jäähdyttimen läpi (ei rinnakkaishaaraa) |
| Hinta | noin 157–212 £ / kansi (hakutuloksen tiivistelmä, **⚠ tarkista**; tarvitaan 2) | maali ja tarvikkeet | ei kansikustannusta, mutta korroosio-ongelma jää |
| Hyöty | korroosio ratkeaa | halvin | 1-vetoinen toimii oikealla virtauksella; ei virtauksenrajoitinta |
| Haitta | kallein; sopivuus vanhaan (1988) runkoon **⚠ tarkista** | väliaikainen; valurauta syöpyy edelleen | 1800 rpm:llä virtaus noin 190 l/min > 170 l/min (eroosio); painehäviö päälinjassa **⚠ ei tiedossa**; valurauta merivedessä |

**Suositus [arvio]:** C:n kanssa A, jos Bowman tai jälleenmyyjä vahvistaa, että pronssiset
1-vetoiset merivesikannet sopivat tähän runkoon. Sarjakytkennässä kansien kunto on entistä
tärkeämpi, koska vuotava tai tukkeutuva jäähdytin vaikuttaa koneen jäähdytykseen.
**Päätetty 2026-12-07: nykyiset valurautakannet romutetaan** (B hylätty), joten tarvitaan uudet
pronssiset 1-vetoiset kannet tai kokonaan uusi 1-vetoinen pronssikantinen jäähdytin.

**Uudet päätykannet, hakutulokset 2026-12-07** (sivuja ei saatu auki; tiedot hakukoneen
tiivistelmästä, **⚠ tarkista** ennen tilausta):

| Osa | Osanumero | Hinta | Lähde |
|---|---|---|---|
| EC-sarjan merivesipäätykansi (pronssi) | EC003-1040NB | noin 157–212 £ | [Flowtech](https://punchout.flowtech.co.uk/category/section-1-hydraulics/bowman-hydraulic-oil-coolers/water-coolers-bowman/replacement-parts-ec-series), [hoses.co.uk](https://hoses.co.uk/product/hydraulics/accessories-miscellaneous/hydraulic-oil-coolers/ec-series-spares-replacement-parts-hydraulic-oil-coolers/) |
| EC-sarjan makean veden päätykansi (valurauta) | EC003-1040CI | noin 54–64 £ | samat |
| Päätykansi EC80/EC100/EC120 (moottori- ja vaihteistojäähdyttimet) | EC2-786AL | **⚠ ei tiedossa** | [Bowman, Engine & Transmission Oil Coolers](https://ej-bowman.com/wp-content/uploads/2025/01/Engine-Transmission-Oil-Coolers-English-6.pdf) |

**Kokonaan uusi 1-vetoinen EC100, hakutulokset 2026-12-07** (myyjien sivuja ei saatu auki;
tiedot hakukoneen tiivistelmistä, **⚠ tarkista** ennen tilausta):

| Malli | Tiedot | Hinta | Lähde |
|---|---|---|---|
| **Bowman EC100-890-2** (moottori- ja vaihteistojäähdytin) | **1-vetoinen**; öljy 3/4" BSP; vesi suorat laivamessinkiset päätykannet **45 mm:n (sisähalk.) letkulle**; kupronikkeliputket; runko 184 mm | **226 £** (Lancing Marine, ALV **⚠ tarkista**); 345,76 £ sis. ALV (Chas Newens); 472,63 € sis. ALV (forboat.eu); 390,19 € tarjous (ricambimotorimarini) | [Lancing Marine price book s. 28](https://www.lancingmarine.com/price-book/page-28), [Chas Newens](https://shop.chastheboat.co.uk/products/bowman-ec100-hydraulic-oil-cooler-3-4-bsp-oil-3-4-bsp-water-as203310), [forboat.eu](https://forboat.eu/bowman-ec100-oil-cooler-120hp-3-4-bsp-oil-45mm-id-water-for-boat), [ricambimotorimarini](https://www.ricambimotorimarini.com/en/oil-cooler-ec100-890-2.html) |
| Bowman EC100-1069-2 | sama, mutta öljy 1/2" BSP; 45 mm:n letku | 226 £ (Lancing Marine) | [Lancing Marine price book s. 28](https://www.lancingmarine.com/price-book/page-28) |
| Bowman EC100-3249-2 (**sama koodi kuin Vegan jäähdyttimessä**) | pronssiset vesikannet; öljy enintään 20 bar, vesi 16 bar; vetojen määrä **⚠ ei tiedossa** | 685,71 € sis. ALV (forboat.eu) | [forboat.eu](https://forboat.eu/bowman-ec100-3249-2-for-boat) |

**Suositus [arvio]: EC100-890-2.** Se on 1-vetoinen, öljyliitännät ovat samat 3/4" BSP kuin
nykyisessä, ja **vesiyhde sopii suoraan päälinjan 45 mm:n letkuun** (merivaihteen jäähdyttimen
yhteet 44 mm), joten jäähdytin ei kuristaa koneen jäähdytysvirtausta. Runko (184 mm) on samaa
kokoa kuin nykyinen (185 mm). Uusi jäähdytin maksaa Lancing Marinella vähemmän kuin kaksi uutta
kantta (noin 315–425 £), ja tukkoiset putket jäävät pois. Ennen tilausta varmistetaan: 1-vetoisuus,
ALV ja rahti, sekä se, että öljypuolen paineluokka riittää paluulinjaan (ohitus 3–4 bar).
Nykyinen putkipaketti ja runko jäävät varaosiksi.

**Halvat kiinalaiset putkilämmönvaihtimet** [arvio]: putket ovat yleensä kuparia tai messinkiä
(ei 90/10-kupronikkelia), kannet alumiinia tai valurautaa, eikä merivesikestävyydestä tai
paineluokasta ole luotettavaa tietoa. Koska koneen jäähdytysvesi kulkee sarjakytkennässä
jäähdyttimen läpi, vuoto tai tukkeutuminen vaikuttaa koneeseen. Siksi niitä ei suositella tähän.

Kysyttäessä kerrotaan tyyppikilven koodi **3249-2 (7/88)**, runko EC100 ja että tarvitaan
1-vetoiset merivesikannet (pronssi), joiden vesiliitäntä on mahdollisimman suuri. Tori.fi:ssä ei 2026-12-07 ollut EC100:aan sopivia
kansia.

**Käytetty ehdokas, Tori.fi 2026-12-19:** [ilmoitus 22100582](https://www.tori.fi/22100582)
(useita jäähdyttimiä, hinnat alkaen 70 €; kuva 6). Yksi on Bowman EC-sarjaa: vaipassa valumerkintä
**EC1** (Vegan jäähdyttimessä EC10), **pronssiset päätykannet suorilla letkuyhteillä** ilman
näkyviä väliseiniä (todennäköisesti 1-vetoinen merivesiversio) ja oikean puoleisessa kannessa
tulppa [kuva, arvio]. Kuvan mittasuhteista rungon pituus on noin 2 × halkaisija, eli Ø84 mm:llä
noin 170 mm, mikä viittaa EC100-kokoon eikä EC80:een [arvio kuvasta, perspektiivi vääristää].
Jos koko täsmää, kannet tai koko jäähdytin sopisivat Vegalle. Kysyttävä myyjältä: kilven koodi,
rungon pituus ilman kansia (Vegan 185 mm), vaipan halkaisija, öljyliitäntöjen kierre (Vegan
3/4" BSP), vesiyhteiden ulkohalkaisija, putkien kunto ja hinta.

## Asennustapa: paluulinja vai erillinen piiri

| | Paluulinjaan (suositus) | Erillinen sivuvirtapiiri sähköpumpulla |
|---|---|---|
| Lisäosat | ohitusventtiili jäähdyttimen rinnalle | sähköpumppu ja moottori, linjat, sulake, ohjaus |
| Virtaus jäähdyttimen läpi | vaihtelee kuorman mukaan, noin 15–60 l/min | tasainen, esim. 20–30 l/min |
| Sähkönkulutus | ei mitään | noin 0,2–0,4 kW, 24 V:lla noin 10–15 A |
| Kylmä käynnistys | ohitusventtiili suojaa jäähdytintä | pumpun voi pitää pois päältä kunnes öljy lämpenee |
| Lisähyöty | — | samaan piiriin voi lisätä hienosuodattimen |
| Haitat | jäähdytin on mukana jokaisessa paluuvirrassa | lisää osia ja vikaantumiskohtia; tarvitsee silti meriveden |

Koska EC100 kestää 92 l/min ja painehäviö on alle 0,5 bar, **paluulinja on yksinkertaisempi ja
riittää**. Erillinen piiri kannattaa vain, jos halutaan samalla sivuvirtasuodatus tai jäähdytys myös
koneen ollessa sammutettuna (vaatisi oman merivesipumpun).

## Paluulinja-asennus

1. **Kaikki paluut yhteen linjaan:** PVG 32:n T-portti, RPF3:n ylimäärä ja orbitrolin T → EC100 →
   paluusuodatin → säiliö. U11:n vuotolinja on nyt kytketty paluulinjaan [omistaja 2026-10-23],
   mutta se **tehdään uusiksi suoraan säiliöön** [omistaja 2026-10-27], joten kotelo ei saa
   paluulinjan vastapainetta. Virtaus on noin 15–75 l/min (P1:n paluu kierrosten mukaan ja
   apupiirin paluu kuorman mukaan); suuremmat piikit kulkevat ohitusventtiilin kautta.
   **2026-11-13:** uusi P1 (20 cm³) palauttaa suurilla kierroksilla noin 55 l/min (vanha noin
   45 l/min) [laskelma]; jäähdyttimen ja suodattimen vastapaine pitää tarkistaa tällä virralla
   (orbitrolin T-linjan raja 25 bar, **⚠ tarkista**).
2. **Ohitusventtiili** (takaiskuventtiili) jäähdyttimen rinnalle, avautuu noin 3–4 barissa. Suojaa
   jäähdytintä kylmältä, paksulta öljyltä ja virtapiikeiltä.
3. **Merivesi** koneen merivesipiiristä **rinnakkaishaarana, jonka virtaus on rajoitettu**, ks.
   [Merivesi](#merivesi). **Päätetty 2026-12-07: sarjaan merivesipäälinjaan**, koska kannet
   ovat 1-vetoiset (85–170 l/min).
4. **Liian kylmä öljy** (päivitetty 2026-12-08 sarjakytkennän mukaan) [laskelma, arvio]:
   - Sarjakytkennässä jäähdytin saa aina koko merivesivirran, eikä vesipuolta voi kuristaa
     (koneen jäähdytys). Matka-ajossa lämpöä syntyy alle 1 kW, ja jäähdytin siirtää noin
     0,15–0,2 kW jokaista öljyn ja meriveden lämpötilaeron astetta kohden (7–9 kW / 40 °C).
     **Öljy jää siksi vain noin 5–10 °C merivettä lämpimämmäksi:** keväällä noin 10–15 °C,
     kesällä noin 20–30 °C. Konehuoneen lämpö nostaa sitä hieman.
   - **Komponenteille tämä ei ole vaarallista:** HVLP 32 valittiin juuri siksi, että se pysyy
     kaikkien komponenttien rajoissa 0 °C:sta noin 72 °C:seen (5 °C:ssa noin 170 cSt; PVG 32 sallii
     460, orbitroli noin 300, P1:n imu riittää), ks. [hydraulic-oil](hydraulic-oil.md). Kylmänä
     paksu öljy myös avaa jäähdyttimen ohitusventtiilin (3–4 bar), jolloin osa öljystä ohittaa
     jäähdyttimen.
   - **Haitat:** (1) **kosteus:** säiliöön tiivistyvä vesi ei haihdu, jos öljy ei koskaan lämpene
     (yleisohje noin 40–50 °C ajoittain [yleistieto, ⚠ tarkista]); vesi vanhentaa öljyä ja
     syövyttää; (2) paksu öljy lisää paluupainetta ja häviöitä ja hidastaa hieman venttiilien ja
     keulapotkurin vastetta; (3) jäähdytin tekee turhaa työtä juuri silloin, kun lämpöä ei tarvitse
     poistaa.
   - **Ratkaisu, joka ei koske merivesipuolta:** suunniteltu ohitusventtiili 3V1 vaihdetaan
     **termostaattiseen ohitusventtiiliin**, jossa on myös paineohitus. Se ohjaa öljyn jäähdyttimen
     ohi, kunnes öljy on noin 40–45 °C, ja jäähdyttimen kautta sen jälkeen. Merivesivirta pysyy
     ennallaan, joten sarjakytkentäpäätös ei muutu. Malli ja hinta: ks.
     [Termostaattinen ohitusventtiili](#termostaattinen-ohitusventtiili-haku-2026-12-08).
   - **Halpa lisäsuoja kosteutta vastaan:** säiliön huohottimeksi kuivainhuohotin
     (silikageeli). Hinta **⚠ ei tiedossa**.
   - **Päätetty 2026-12-08: alkuun käsiohitus** (1":n palloventtiili 3V2 jäähdyttimen
     rinnalle), ks. [Termostaattinen ohitusventtiili](#termostaattinen-ohitusventtiili-haku-2026-12-08).
     Öljyn lämpötila-anturi (päätetty 2026-10-23) näyttää ensimmäisellä kaudella, kuinka kylmänä
     öljy pysyy, ja öljystä otetaan kauden lopussa vesinäyte.
5. **Sinkkianodi** tarkistetaan ja vaihdetaan tarvittaessa ennen käyttöönottoa.
6. **Paluulinja 1":n letkusta,** koska jäähdytin tulee 2–3 metrin päähän säiliöstä
   [omistaja 2026-10-26] (ks. [Paluulinjan letkukoko](#paluulinjan-letkukoko)).
7. **Paluut yhdistetään yhdeksi 1":n linjaksi PVG 32:n lähellä** (ks.
   [Paluiden yhdistäminen](#paluiden-yhdistäminen)).
8. **Asento ja seisova merivesi** [arvio; Bowmanin asennusohjetta ei saatu luettua]:
   - Asento ei ole kriittinen, kunhan **putkisto pysyy täynnä vettä** eikä vesipuolelle jää
     ilmataskua. Bowmanin luettelon mukaan jäähdytin asennetaan niin, että se on täynnä vettä, ja
     **merivesi kytketään vastavirtaan** öljyyn nähden. Merivesi poistuu ylemmästä liitännästä, ja
     poistoon pitää olla vapaa virtaus [datalehti Bowman, hakutuloksen tiivistelmä ⚠ tarkista].
   - **Pystyjuoksu, johon merivesi jää seisomaan, on tavallinen tilanne:** koneen oma jäähdytin ja
     merivaihteen jäähdytin ovat sammutettuna samoin täynnä merivettä. 90/10-kupronikkeliputket
     ja sinkkianodi on tehty tähän. Pystyasennossa vesi tulee alhaalta ja lähtee ylhäältä, jolloin
     ilma poistuu itsestään.
   - **Vältä kohtaa, jossa vesi pääsee osin valumaan pois** ja putkisto jää puoliksi kuivaksi. Raja
     on syöpymisherkin, ja ilmatasku heikentää jäähdytystä seuraavassa käynnistyksessä.
   - **Talveksi** jäähdyttimen merivesipuoli tyhjennetään ja huuhdellaan makealla vedellä
     (jäätyminen; pitkään seisova merivesi syövyttää kupronikkelia). Siksi alapäähän tai
     alimpaan kohtaan kannattaa jättää tyhjennysmahdollisuus.
   - Älä käytä ruostumattomia teräsputkia tai -liittimiä merivesipuolella jäähdyttimen kanssa
     (galvaaninen pari; Bowmanin luettelon suositus [⚠ tarkista]). Öljypuolen paine pidetään
     merivesipuolta suurempana, jolloin vuoto ei päästä vettä öljyyn.

### Paluulinjan letkukoko

Jäähdytin tulee 2–3 metrin päähän säiliöstä [omistaja 2026-10-26], joten paluulinjaan tulee noin
5 m letkua (venttiileiltä jäähdyttimelle ja jäähdyttimeltä säiliöön). Painehäviö suorassa
letkussa [laskelma: Darcy–Weisbach, HVLP 32:n viskositeetit [hydraulic-oil](hydraulic-oil.md),
tiheys 870 kg/m³; liittimet, mutkat ja supistukset lisäävät hieman]:

| Öljy | Virtaus | 3/4" (sisähalk. noin 19 mm) | 1" (noin 25 mm) |
|---|---|---|---|
| 5 °C (noin 170 cSt) | 50 l/min | noin 2,0 bar | noin 0,6 bar |
| 5 °C | 75 l/min | noin 2,9 bar | noin 0,9 bar |
| 20 °C (noin 76 cSt) | 75 l/min | noin 1,3 bar | noin 0,4 bar |
| 40–60 °C | 75 l/min | noin 0,8–1,0 bar | noin 0,2 bar |

50 l/min on tyhjäkäynnin yhteinen paluuvirta (apupiiri ja P1); 75 l/min on PVH57-reitin suurin
yhteinen virta 1800 rpm:llä ([p2-variable-pump](p2-variable-pump.md#paluusuodattimen-vaihto-omtf171f10na1)).
Virtausnopeus 75 l/min:llä on 1":ssa noin 2,5 m/s (paluulinjan tavallinen suositus noin 2–3 m/s
[yleistieto]) ja 3/4":ssa noin 4,4 m/s [laskelma].

**Suositus [arvio]:** 1":n letku koko paluulinjaan. Hyöty on pieni lämpimällä öljyllä (alle 1 bar),
mutta kylmällä öljyllä se pudottaa paluupainetta noin 2 bar. Paluupaineet kertyvät päällekkäin:
letkut, jäähdyttimen ohitusventtiili (3–4 bar) ja yksi tai kaksi suodatinta
([linjasuodatin](p2-variable-pump.md#vaihtoehto-linjasuodatin-paluulinjaan-nykyinen-suodatin-jää))
voivat kylmänä nostaa paluupaineen 3/4":n letkulla 6–9 bariin. Keulapotkurin työntövoimaan ero ei
juuri vaikuta. EC100:n öljyliitännät ovat 3/4" BSP, joten letku supistetaan jäähdyttimen päissä;
lyhyt supistus ei haittaa. Kannen suodattimeen OMTF171 (1 1/4") 1":n letku sopii paremmin kuin
3/4".

### Termostaattinen ohitusventtiili: haku 2026-12-08

Vaatimukset [laskelma, arvio]: koko paluuvirta noin 15–75 l/min, 1":n linja (G1 tai
3/4"–1" BSP), venttiili alkaa ohjata öljyä jäähdyttimelle noin 40–45 °C:ssa ja siinä on
paineohitus (noin 3–4 bar) kylmää öljyä ja virtapiikkejä varten. Myyjien sivuja ei saatu auki,
joten tiedot ovat hakutulosten tiivistelmistä (**⚠ tarkista** ennen tilausta).

| Vaihtoehto | Tiedot | Hinta | Arvio |
|---|---|---|---|
| **Emmegi OK92030150BV** (By-pass 2030, erillinen termostaattinen ohitusventtiili) | G1"-liitännät, 150 l/min, avautumislämpötila **30 °C**; muita lämpötilaversioita **⚠ ei tiedossa**; paineohitus **⚠ ei tiedossa** | **942,53 € alv 0** (partao.com) | Ainoa löydetty erillinen hydrauliikkaventtiili, jossa on suoraan 1":n BSP. Kallis: yli kaksi kertaa uuden EC100-890-2:n hinta. 30 °C on alempi kuin tavoite, mutta pitäisi silti öljyn selvästi merivettä lämpimämpänä |
| **Thermal Transfer Products (TTP) thermal bypass valve** | Kytkeytyy 43 °C:ssa (myös 38, 49, 60 ja 71 °C), sisäänrakennettu paineohitus 60 psi (noin 4,1 bar), noin 227 l/min; liitännät todennäköisesti SAE/NPT, ei BSP **⚠ tarkista** | **⚠ ei tiedossa** (pyydettävä tarjous) | Teknisesti lähimpänä tavoitetta (43 °C + noin 4 bar). Yhdysvaltalainen; tarvitsee sovitteet BSP:hen |
| Hydac, AKG/CMA, OMT, Flowfit | Termostaatti (esim. Hydac/AKG koodi 45 = 45 °C, paineohitus 3 bar; OMT 40–55 °C) on **ilmajäähdyttimen sisäänrakennettu lisävaruste**, ei erillinen venttiili | – | Ei sovi EC100:n kanssa |
| Mocal, Setrab (auton öljytermostaatit) | Noin 82 °C (180 °F), -8AN- tai M22-liitännät | noin 150–190 $ | Liian kuuma ja liian pieni 55–75 l/min:n paluuvirralle [arvio] |
| **Halpa vaihtoehto: käsiohitus** | 1":n palloventtiili jäähdyttimen rinnalle tavallisen 3–4 barin takaiskuventtiilin (3V1) lisäksi; auki kylmällä kelillä, kiinni kesällä | noin **⚠ ei tiedossa** (tavallinen 1":n hydrauliikkapalloventtiili) | Ei automaattinen. Jos venttiili unohtuu auki, öljy lämpenee kuin ilman jäähdytintä; öljyn lämpötilahälytys (70 °C) varoittaa |
| **Sähköohjattu ohitus** (ehdotus 2026-12-08) | 24 V:n moottoroitu 1":n täysaukkoinen 2-tiepalloventtiili jäähdyttimen rinnalle (ei 3-tieventtiiliä), ohjaus lämpötila-anturilla ja termostaattireleellä tai anturinodella. Ks. alla | noin **90–125 €** (ks. haku alla) | Halvin automaattinen vaihtoehto. Vaatii öljynkestävät tiivisteet (FKM tai NBR, ei EPDM) |

**Suositus [arvio]:** ensimmäiselle kaudelle tavallinen takaiskuventtiili (3V1), öljyn
lämpötila-anturi ja kuivainhuohotin, mutta ei termostaattista ohitusventtiiliä. Jos mittaukset
osoittavat, että öljy jää jatkuvasti alle noin 30 °C:n, pyydetään tarjous TTP:n 43 °C:n
venttiilistä ja verrataan sitä Emmegiin. Käsiohitus on halvin tapa korjata asia, ja sähköohjattu ohitus
on halvin automaattinen ratkaisu.

**Päätetty 2026-12-08: alkuun käsiohitus.** Jäähdyttimen rinnalle 1":n palloventtiili (3V2),
todennäköisesti omasta takaa [omistaja 2026-12-08]. Tavallinen 3–4 barin ohitusventtiili (3V1)
säilyy sen rinnalla. Käyttö [arvio]: venttiili auki, kun öljy on kylmää (kevät, syksy), ja kiinni,
kun öljy lämpenee yli noin 45 °C:n tai kesällä aina. Ohjeeksi riittää kilpi venttiilin viereen.
Jos venttiili unohtuu auki, öljy lämpenee kuin ilman jäähdytintä, ja 70 °C:n hälytys varoittaa.
Venttiiliä ei voi asentaa niin, että se sulkisi paluulinjan, koska jäähdyttimen linja on aina
auki. Venttiilin tiivisteiden on kestettävä öljyä (ei EPDM-tiivisteistä vesijohtoventtiiliä)
[arvio]. Sähköohjattu ohitus (alla) voidaan lisätä myöhemmin samaan kohtaan.

**Sähköohjattu ohitus [arvio, ehdotus 2026-12-08]:**

- **2-tieventtiili rinnakkain, ei 3-tieventtiiliä.** Jäähdyttimen linja pysyy aina auki, ja
  venttiili avaa sen rinnalle ohituksen. 3-tieventtiili voi kääntyessään tai jumiutuessaan
  välitilaan sulkea koko paluulinjan. Silloin paluupaine nousee, ja orbitrolin ja PVG 32:n
  T-linjojen raja on 25 bar. **Ohjaus on turvallisuuskriittinen, joten paluulinjaa ei saa voida
  sulkea millään venttiilin asennolla.**
- **Täysaukkoinen palloventtiili, ei magneettiventtiiliä.** Ohitus toimii vain, jos sen
  painehäviö on pienempi kuin jäähdyttimen (noin 0,44 bar / 60 l/min lämpimällä öljyllä).
  Tavallisen hydrauliikan magneettiventtiilin painehäviö tällä virralla on todennäköisesti
  useita bareja, jolloin öljy kulkisi silti jäähdyttimen kautta.
- **Vikatilanne:** jousipalautteinen venttiili sulkeutuu sähkökatkossa, jolloin kaikki öljy kulkee
  jäähdyttimen kautta (öljy jää kylmäksi, mutta mikään ei vaurioidu). Ilman jousipalautetta
  venttiili jää viimeiseen asentoonsa. Jos se jää auki, öljyä ei jäähdytetä, ja 70 °C:n
  lämpötilahälytys varoittaa.
- **Ohjaus:** auki alle noin 38 °C, kiinni yli noin 45 °C (hystereesi estää jatkuvan
  edestakaisen ajon). Voidaan tehdä yksinkertaisella 24 V:n termostaattireleellä tai
  suunnitellulla anturinodella (öljyn lämpötila-anturi päätetty 2026-10-23). Lisäksi
  käsikytkin "aina jäähdytys".
- **Tavallinen takaiskuventtiili 3V1 säilyy** jäähdyttimen rinnalla kylmäkäynnistyksen ja
  virtapiikkien suojana, vaikka ohjaus tai venttiili pettäisi.
- Pätevän henkilön pitää tarkistaa kytkentä ennen rakentamista, koska paluulinja on yhteinen
  ohjauksen (orbitroli) kanssa.

**Moottoroidut venttiilit, haku 2026-12-08** (myyjien sivuja ei saatu auki; hakutulosten
tiivistelmät, **⚠ tarkista** ennen tilausta):

| Venttiili | Tiedot | Hinta | Arvio |
|---|---|---|---|
| **Connexion ABVM08SV** (1″ Motorised Ball Valve Mini, Iso-Britannia) | 2/2-tie, täysaukkoinen 25 mm, 304 RST, 1" BSP, istukat PTFE ja tiivisteet **FKM**; 0–10 bar, −15…+100 °C; 9–24 V AC/DC; avautuu ja sulkeutuu 4–6 s; asennonosoitin; saatavana **failsafe-versio (kondensaattori ajaa venttiilin kiinni sähkökatkossa)** tai avaa/sulje-versio. Yksi jälleenmyyjäsivu ilmoittaa PVC-rungon ja EPDM-tiivisteet, joten tiedot ovat ristiriitaiset | **86,47 £ alv 0 / 103,76 £ sis. ALV** (noin 100–120 €, **⚠ tarkista** kurssi, rahti ja tulli) | **Paras löydetty.** Tilataan failsafe-kiinni-versio, ja tiivisteet varmistetaan myyjältä |
| U.S. Solid 1" RST, 9–24 V AC/DC, 2-wire auto return, NC (Yhdysvallat) | Täysaukkoinen, 304 RST, istukka PTFE; O-renkaiden materiaali **⚠ ei tiedossa**; kierre NPT/G; auto return (kondensaattori, latautuu noin 1 min); käsikäyttö | noin 64–73 $ | Halvin, mutta öljynkestävyys varmistamatta |
| Bevo/Bosta 0412493, 1" messinki, 24 V, 40 bar | PTFE-tiiviste, 15 W; failsafe **⚠ ei tiedossa** | noin 576–1 113 € | Liian kallis tähän |

Venttiilit on tehty vedelle, mutta käyttöpaine ja -lämpötila riittävät: paluulinjan paine on alle
noin 5–6 bar ja öljy alle 75 °C [arvio]. PTFE-istukat ja FKM-tiivisteet kestävät mineraalipohjaista
hydrauliöljyä. Failsafe toimii kondensaattorilla eikä jousella, joten se tarvitsee latautuakseen
noin 30 s virtaa käynnistyksen jälkeen. Termostaattirele ja anturi ovat lisäksi, hinta
**⚠ ei tiedossa**.

Lähteet: [partao.com, Emmegi OK92030150BV](https://partao.com/emmegi-ok92030150bv-emmegi-radiator-by-pass-2030-ok92030150bv.html),
[Emmegi Thermostatic By-pass Valve (PDF)](https://emmegiinc.com/wp-content/uploads/2014/07/Thermostatic-Bypass-Valves-R1.pdf),
[TTP Thermal Bypass Valve](https://www.thermaltransfer.com/product/thermal-bypass-valve/),
[TTP Thermal Bypass](https://www.thermaltransfer.com/product/thermal-bypass/),
[Hydac Cooling Systems (PDF)](https://airlinemedia.airlinehyd.com/Literature/Manufacturer_Catalogs/Hydac/coolingsystems.pdf),
[OMT heat exchangers](https://www.omtgroup.it/en/heat-exchangers/).

#### Kiinteistöautomaation moottori ja laipallinen käsiventtiili (2026-12-17)

> Selvitys, ei päätös. Käsiohitus (päätös 2026-12-08) on voimassa. Lähteet: hakutulosten
> tiivistelmät, paitsi Hydacin luettelo ja datalehti sekä Tamesonin tuotesivu, jotka luettiin tekstinä.

**Talotekniikan 24 V:n palloventtiilimoottori sopii tähän, mutta talotekniikan vesiventtiili yleensä
ei** [arvio]. Hidas ajo (tyypillisesti 90 s) ei haittaa, koska öljyn lämpötila muuttuu hitaasti.

| Asia | Vaatimus |
|---|---|
| Tiivisteet | FKM, NBR tai PTFE, ei EPDM. Esim. Belimo R2025:n karatiiviste on EPDM [[esite R2025](https://www.controlstraders.com/assets/brochures/BEL-VAL-R2025-S2.pdf)], eikä se kestä mineraaliöljyä |
| Vääntö | Eräs 1":n palloventtiili vaatii noin 10 Nm [[Flowtech TS10155](https://punchout.flowtech.co.uk/storage/app/media/TECHSHEETS/TS10155.pdf), **⚠ tarkista**]. Moottoriin vähintään 1,5-kertainen vara: 5 Nm:n LR24A ja 4 Nm:n jousipalautteinen LRF24 eivät riitä, 20 Nm:n luokka (esim. Belimo SR24A) todennäköisesti riittää [arvio] |
| Kiinnitys | ISO 5211 -laippa venttiilissä (1":ssa yleensä F03/F04 tai F04/F05) ja moottoriin sopiva sovite; myös karan neliön koko tarkistetaan |
| Aukko | Täysaukkoinen. Säätöventtiili, jonka Kvs on 6,3, veisi noin 0,3 bar 60 l/min:llä, eli lähes saman kuin jäähdytin (0,44 bar) [laskelma, veden arvoilla] |
| Ympäristö | Esim. LR24A: −30…+50 °C, IP54. Tärinänkesto **⚠ ei tiedossa**. Paikka kauas pakoputkesta ja roiskeista |
| Jännite | LR24A: 19,2–28,8 V, 1,5 W [[datalehti LR24A](https://www.belimo.com/mam/general-documents/datasheets/zh-cn/belimo_LR24A_datasheet_zh-cn.pdf)]. 8S LiFePO4 -akuston latausjännite voi ylittää 28,8 V (**⚠ tarkista**) |

Vikatilanne on sama kuin yllä: ilman jousipalautusta moottori jää sähkökatkossa asentoonsa, ja jos
ohitus jää auki, 70 °C:n hälytys varoittaa. Venttiili asennetaan vain jäähdyttimen rinnalle.

**Käsiventtiilit, joihin moottorin voi lisätä:**

| | Hydac KHB-25 (1") | TamesonPRO 1121-100 (1") |
|---|---|---|
| Tyyppi | korkeapainehydrauliikka | yleinen teollisuusventtiili, haponkestävä, 3-osainen |
| Moottorin kiinnitys | ei laippaa venttiilissä; asennussarja 2061511 Hydacin paineilmatoimilaitteelle, jonka pohjassa on ISO 5211 -laippa | **ISO 5211 F04/F05 suoraan venttiilissä** |
| Paine | noin 315–420 bar mallin mukaan | 69 bar (20 °C) |
| Öljynkesto | mineraaliöljy DIN 51524; NBR tai FKM | valmistajan mukaan sopii öljylle; istukat RTFE, karan tiiviste **⚠ ei tiedossa** |
| Aukko | täysaukkoinen | täysaukkoinen 25 mm, Kv 84 (noin 0,002 bar / 60 l/min [laskelma, veden arvoilla]) |
| Hinta | **⚠ ei tiedossa** | 94,36 $ (USA:n hinta; euroina **⚠ tarkista**); myydään vain rekisteröidyille yrityksille |
| Lähde | [luettelo s. A1-2, A1-20–21](https://files.valinonline.com/userfiles/documents/hydac-high-pressure-ball-valves-catalog.pdf), [datalehti KHB/KHM](http://www.elektrindo-jaya.com/hydac/KHB-KHM.pdf) | [Tameson](https://tameson.com/products/rp-1-3-piece-2-way-stainless-steel-ball-valve-69-bar-ptfe-iso-top-f04-f05-tamesonpro-1121-100) |

**Suositus [arvio]:** ensimmäinen kausi omalla öljynkestävällä käsiventtiilillä, jos sellainen löytyy.
Jos venttiili ostetaan, valitaan täysaukkoinen 1":n palloventtiili, jossa on ISO 5211 -laippa ja
öljynkestävät tiivisteet (esim. Tameson 1121-100). Moottorin voi silloin lisätä myöhemmin ilman
putkitöitä. Hydac on paluulinjaan (alle noin 5–6 bar) ylimitoitettu. Ennen tilausta varmistetaan
karan tiiviste, vääntömomentti, karan neliö ja kierteen tiivistystapa.

### Paluiden yhdistäminen

Yhdistettävät paluut [suunnitelma, ks. [schematic](../schematic.md)]:

| Paluu | Paluulinjaan |
|---|---|
| PVG 32:n T-portti (keulapotkuri, vinssi, pesuri) | kyllä |
| P1: RPF3:n ylimäärä ja orbitrolin T | kyllä |
| **Ei paluulinjaan:** U11:n vuotolinja ja PVH57:n kotelovuoto | suoraan säiliöön öljypinnan alle |

(F1-61-reitin paluut, kuten VPR3:n ylimäärä ja OD15, ovat [arkistossa](archive/oil-cooling-f1-61.md).)

Paluita on siis kaksi tai kolme, ja tavalliset T-liittimet riittävät [arvio]:

- **Kokoa paluut yhteen PVG 32:n lähellä,** jolloin jäähdyttimelle ja säiliöön kulkee vain
  yksi 1":n letku.
- **1":n läpivirtaus suoraan T:n läpi,** pienemmät paluut (3/4" tai 1/2") T:n haaraan
  supistusnipalla. Suurin virta (apupiirin paluu) kulkee suoraan. Nopeudet ovat pieniä, joten
  T-liittimen häviö on alle 0,05 bar [laskelma: 2,5 m/s, kerroin noin 1,5].
- **Hydrauliikkaliittimet, ei vesijohto-osia:** BSPP-kierre ja tiivistealuslevy (esim. Dowty) tai
  24°-leikkausrengasliittimet. Kartiokierteiset vesijohto-T:t ja teippitiivistys vuotavat
  helposti ja voivat irrottaa roskia järjestelmään [yleistieto].
- **Painemittari tai anturi keräimeen** (esim. T:n jatkeeksi mittausliitin): näyttää paluupaineen
  kylmäkäynnistyksessä ja kertoo, jos jäähdytin tai suodatin tukkeutuu (ks.
  [pressure-monitoring](pressure-monitoring.md)).
- **Siistimpi vaihtoehto:** valmis paluukeräinlohko (alumiini- tai teräslohko, 1":n pääkanava ja
  useita sivuportteja), joka kiinnitetään laipioon. Vähemmän liitoksia ja vuotokohtia, mutta
  kalliimpi; hinta **⚠ ei tiedossa**. Kahdella tai kolmella paluulla T-liittimet riittävät.

## Merivesi

Koneen merivesipumppu on koneen etupään omassa voimanulosotossa kiinteällä välityksellä. Sen tuotto
on verkkohaun mukaan noin **70 l/min koneen 650 rpm:llä** [omistaja 2026-10-22, verkkohaun perusteella;
**⚠ vahvistamatta**]. Kiinteällä välityksellä tuotto kasvaa suunnilleen koneen kierrosten
suhteessa: noin 75 l/min tyhjäkäynnillä (700 rpm), noin 110 l/min 1000 rpm:llä ja noin 190 l/min
1800 rpm:llä [laskelma].

Samassa merivesipiirissä ovat jo **pääkoneen lämmönvaihdin ja merivaihteen (Advance 300) oma
öljynjäähdytin** [omistaja 2026-10-22].

### Päätös: sarjaan merivesipäälinjaan (2026-12-07)

**Jäähdytin kytketään sarjaan koneen merivesipäälinjaan, eikä rinnakkaishaaraa tehdä**
[omistaja 2026-12-07], ks. [decisions.md](../../decisions.md). Peruste: jäähdytin on 1-vetoinen
(ks. [Kunto avattuna](#kunto-avattuna-2026-12-07)), ja 1-vetoisen merivesivirtaus on Bowmanin
luettelon mukaan 85–170 l/min, eli suunnilleen koko pumpun tuotto.

| Kierrokset | Pumpun tuotto [laskelma, **⚠ vahvistamatta**] | 1-vetoisen alue 85–170 l/min |
|---|---|---|
| 700 rpm (tyhjäkäynti) | noin 75 l/min | hieman alle minimin: teho hieman pienempi, ei vaaraa [arvio] |
| 1000 rpm | noin 110 l/min | alueella |
| 1800 rpm (matka) | noin 190 l/min | **noin 10 % yli maksimin**: putkien eroosio pitkällä aikavälillä [arvio]; hyväksytty [omistaja 2026-12-07] |

Seuraukset ja tarkistettavat asiat [arvio]:

- **Koneen jäähdytys kulkee nyt jäähdyttimen kautta.** Jos jäähdyttimen putket tukkeutuvat (osa
  on jo nyt lähes tukossa) tai vesipuolen liitäntä on ahdas, koko koneen merivesivirtaus pienenee.
  Siksi putket puhdistetaan ennen asennusta ja jäähdytin tarkistetaan kausittain. **Koneen
  jäähdytys on turvallisuuskriittinen**: pätevän henkilön kannattaa tarkistaa kytkentä.
- **Vesipuolen liitäntäkoko:** luettelon 3/4" BSP koskee 3-vetoista versiota. Nykyiset kannet
  romutetaan (päätös 2026-12-07), joten ratkaiseva on **uusien 1-vetoisten kansien** vesiyhteen
  koko, **⚠ ei tiedossa**; se kysytään ennen tilausta. Jos yhde on selvästi pienempi kuin päälinjan
  letku (45 mm; merivaihteen jäähdyttimen yhteet ovat 44 mm), virtaus kuristuu ja painehäviö kasvaa.
- **Painehäviö** 1-vetoisessa täydellä virtauksella on **⚠ ei tiedossa** (luettelossa vain
  3-vetoisen arvot 0,05–0,19 bar). Se lisää merivesipumpun vastapainetta.
- **Paikka sarjassa: merivesilinjan loppupää, juuri ennen laidan ulostuloa** [omistaja 2026-12-08].
  Vesi poistuu laidan läpiviennistä arviolta noin 40 cm vesilinjan yläpuolelta [omistaja 2026-12-08]. Seuraukset [arvio]:
  - Jäähdytin on koneen lämmönvaihtimen ja merivaihteen jäähdyttimen jälkeen, joten hydrauliikan
    lämpö ei päädy niiden jäähdytysveteen.
  - Linjan lopussa vesipuolen paine on pienin (lähellä ilmanpainetta). Öljypuolen paine on
    varmasti vesipuolta suurempi, ja kansien tiivisteiden rasitus on pieni.
  - **Vesi on jäähdyttimelle tullessaan koneen lämmittämää.** Lämpenemä koneen läpi on
    **⚠ ei tiedossa** (riippuu kuormasta; tyhjäkäynnillä pieni). Jäähdytysteho pienenee öljyn ja
    veden lämpötilaeron suhteessa, mutta keulapotkuria käytetään tyhjäkäynnillä, jolloin vesi on
    lähes meriveden lämpöistä. Matka-ajossa lämmin vesi on pikemmin hyödyksi, koska öljy ei jäähdy
    niin kylmäksi (ks. [Paluulinja-asennus](#paluulinja-asennus), kohta 4).
  - **Jäähdytin saa olla sammutettuna joko kokonaan täynnä tai kokonaan tyhjä, ei puoliksi
    tyhjä** (täsmennetty 2026-12-08) [yleistieto, arvio; **⚠ tarkista** Bowmanin asennusohjeesta]:
    - *Kokonaan kuivaksi tyhjenevä* ei ole ongelma. Kuiva kupronikkeli ei syövy, seisova merivesi
      ja kerrostumat jäävät pois, eikä jäähdytin voi jäätyä, joten talvityhjennystä ei tarvita.
      Kuivuessa jäävä ohut suolakerros liukenee seuraavalla käynnistyksellä. Sinkkianodi suojaa
      vain veden alla, mutta kuivana suojaa ei tarvita. Toteutus: jäähdytin ulostuloa ylemmäs ja
      putkeen **jatkuva lasku ulostulolle ilman notkoja**, joihin vesi jäisi.
    - *Aina täynnä pysyvä* käy myös (kuten koneen ja merivaihteen jäähdyttimet): jäähdytin
      ulostuloa alemmas ja putki nousee sen jälkeen ulostulolle. Vaatii tyhjennyksen talveksi.
    - *Puoliksi tyhjenevä* on huonoin: vesiraja putkistossa on syöpymisherkin kohta, ja sama
      vesitilkka seisoo ja väkevöityy.
    - **Vegalla jäähdytin pysyy täynnä** (2026-12-08): moottorin lämmönvaihdin ja pakosarja ovat
      vesilinjan yläpuolella, mutta muu putkisto pitkälti sen alapuolella [omistaja 2026-12-08].
      Paluulinjassa ennen ulostuloa oleva jäähdytin on siis ulostuloa (noin 40 cm vesilinjan
      yläpuolella) alempana, eikä itsestään tyhjenevä asennus tule kyseeseen (jäähdyttimen tarkka
      korkeus **⚠ tarkista**). Jäähdyttimen alimpaan kohtaan tarvitaan tyhjennys, ja merivesipuoli
      tyhjennetään ja huuhdellaan makealla vedellä talveksi.
  - **Ulostulo on suora 54 mm:n putki ilman sulku- tai takaiskuventtiiliä** [omistaja 2026-12-08].
    Ulostulo on noin 40 cm vesilinjan yläpuolella, joten se jää veden alle vain kovassa
    aallokossa tai suuressa kallistumassa; sulkuventtiili ei ole välttämätön [arvio].
    Liitosletkuihin kaksi kiristintä. Noin 40 cm:n nostokorkeus lisää merivesipumpun vastapainetta
    vain noin 0,04 bar [laskelma].
  - **Pakosarjan 1":n vesi yhtyy samaan 54 mm:n putkeen** [omistaja 2026-12-08], helpoimmin heti
    merivaihteen jäähdyttimen jälkeen eli ennen EC100:aa. EC100 saa silloin mukana pakosarjan
    lämpimän veden (määrä **⚠ ei tiedossa**); haitta on pieni [arvio], ks.
    [seawater](../../seawater/current-system.md#linjan-kulku-karkea-suunnitelma-2026-12-08).
- **Hätäohitus: ei tehdä (päätös 2026-12-17).** Alla mitoitus siltä varalta, että se lisätään myöhemmin (2026-12-08) [laskelma, arvio]: käsiventtiilillä suljettava
  ohitus jäähdyttimen ympäri antaa mahdollisuuden ohittaa tukkeutunut jäähdytin ajossa. Kyse ei ole
  rinnakkaishaarasta (venttiili on normaalisti kiinni).
  - **Uuden jäähdyttimen kanssa ohitus ei ole tarpeen** [arvio 2026-12-08]: omistajat hankkivat
    luultavasti kokonaan uuden jäähdyttimen vanhan tilalle [omistaja 2026-12-08]. Ohituksen
    pääperuste oli vanhan jäähdyttimen kunto (1988, osa putkista lähes tukossa). Uudessa
    1-vetoisessa jäähdyttimessä on puhtaat putket ja 45 mm:n vesiyhteet, ja raakavesisuodatin on
    sen edellä, joten tukkeutumisriski on pieni. Ohituksen voi jättää pois (säästyy kaksi T:tä,
    venttiili ja putki) ja lisätä myöhemmin, jos tarvetta ilmenee. Jäljelle jäävä hyöty olisi
    vain 1800 rpm:n virtauksen rajoittaminen alle 170 l/min, ja ylitys on jo hyväksytty.
  - **Toteutus:** kaksi T-haaraa päälinjaan jäähdyttimen molemmin puolin, niiden väliin
    ohitusputki ja **yksi pronssinen täysaukkoinen palloventtiili**. Jäähdyttimen linjaan **ei
    sulkuventtiilejä**: silloin mikään venttiilin asento ei voi katkaista koneen jäähdytysvettä.
    Päälinja on tässä kohdassa **54 mm:n kupariputkea** [omistaja 2026-12-08], joten sopivat osat
    ovat supistavat T:t 54 × 42 × 54 mm, 42 mm:n kupariputki ja 1 1/2":n venttiili juotettavilla
    kierreyhteillä. Kupariputkea ja supistavia T:itä käytetään linjassa muutenkin
    ([seawater](../../seawater/current-system.md)).
  - **Koko:** ohituksen pitää viedä koko pumpun tuotto, kun jäähdytin on tukossa. Oletukset:
    190 l/min (1800 rpm, **⚠ vahvistamatta**), T-haarat, venttiili ja mutkat yhteensä
    kertavastuskerroin noin 4, päälinjan sisähalkaisija noin 45 mm (2,0 m/s).

    | Ohituksen koko | Nopeus 190 l/min | Lisävastus 190 l/min | Arvio |
    |---|---|---|---|
    | 1 1/2" (DN40, aukko noin 38 mm; kupari 42 mm) | noin 2,8 m/s | noin 0,15 bar | **suositus**: voi ajaa täysillä kierroksilla |
    | 1 1/4" (DN32, aukko noin 32 mm; kupari 35 mm) | noin 3,9 m/s | noin 0,3 bar | riittää hätäkäyttöön; halvempi |
    | 1" (DN25) | noin 6,5 m/s | noin 0,8 bar | liian ahdas; vain alennetuilla kierroksilla (1000 rpm: noin 0,3 bar) |

  - **Vuotava jäähdytin:** vesipuolen ohitus ei auta, jos putki vuotaa, koska öljy on
    korkeammassa paineessa ja vuotaa veteen ja sen mukana mereen. Silloin jäähdytin pitää ohittaa
    öljypuolelta (paluuletku suoraan suodattimelle).
  - **Osittainen ohitus matka-ajossa (mahdollisuus):** venttiili auki vesi jakautuu jäähdyttimen
    ja ohituksen kesken. Jako riippuu jäähdyttimen painehäviöstä, joka on **⚠ ei tiedossa**, joten
    se selviää vasta kokeilemalla. Ohitus pienentäisi jäähdyttimen virtausta 1800 rpm:llä (raja
    170 l/min) ja merivesipumpun vastapainetta. Tyhjäkäynnillä ja keulapotkuria käytettäessä
    venttiili pidetään kiinni.
- **Merivaihteen jäähdytin saa vain päähaaran virran, EC100 koko pumpun tuoton** (päivitetty
  2026-12-08): pumpulta lähtee erillinen 1":n haara pakosarjalle, ja helpointa on tuoda sen
  T-haara paluulinjaan heti merivaihteen jäähdyttimen jälkeen, ennen EC100:aa
  [omistaja 2026-12-08]. EC100:n virtaukset ovat siis yllä olevan taulukon mukaiset (noin
  75–190 l/min), ja 1800 rpm:n noin 10 %:n ylitys on jo hyväksytty. Koko linjan kulku ja
  järjestyksen arvio:
  [seawater](../../seawater/current-system.md#linjan-kulku-karkea-suunnitelma-2026-12-08).

<details>
<summary>Hylätty vaihtoehto: rinnakkaishaara virtauksenrajoittimella (vanha suunnitelma, joka oletti luettelon 3-vetoisen version)</summary>

**Koko merivesivirtaus ei voi kulkea EC100:n läpi**, jos se on 3-vetoinen: suurin sallittu
merivesivirtaus on silloin 50 l/min (2 m/s; ylitys kuluttaa putkia eroosiolla). 2-vetoisella raja on
80 l/min ja 1-vetoisella 170 l/min, joten sarjakytkentä ei riitä millään versiolla 1800 rpm:llä.
**Nykyiset kannet ovat 1-vetoiset** [omistaja 2026-12-07]; alla oleva rinnakkaishaaran mitoitus
olettaa 3-vetoiset kannet, ks. [Kunto avattuna](#kunto-avattuna-2026-12-07).

**Ratkaisu: EC100 rinnakkaishaaraan, jonka virtaus rajoitetaan.**

- Haara otetaan merivesilinjasta ja palautetaan siihen **ennen koneen lämmönvaihdinta**. Koko
  merivesi kulkee silti koneen jäähdytyksen kautta, joten koneen jäähdytys ei heikkene. Hydrauliikan
  lämpö nostaa meriveden lämpötilaa vain noin 1–2 °C (8 kW, 70 l/min).
- Haaran virtaus rajoitetaan joko
  - **vakiovirtausventtiilillä** (merivettä kestävä pronssinen virtauksenrajoitin, esim. noin
    30–40 l/min): virtaus pysyy sopivana kaikilla kierroksilla; tai
  - **käsiventtiilillä tai kuristuslaipalla**, joka säädetään niin, että virtaus on suurimmilla
    käyttökierroksilla enintään noin 50 l/min. Tyhjäkäynnillä virtaus jää silloin noin 20 l/min:iin,
    mikä on alle 3-vetoisen suositellun minimin (25 l/min) ja heikentää tehoa jonkin verran. Kylmällä
    merivedellä teho riittää silti tavallisiin kuormiin.
- Haaran rinnalle päälinjaan tarvitaan pieni painehäviö (esim. venttiili tai kuristus), jotta osa
  virtauksesta ohjautuu haaraan. EC100:n painehäviö on noin 0,05 bar 25 l/min:llä ja noin 0,19 bar
  50 l/min:llä.
- **Merivaihteen jäähdytin saa edelleen koko virtauksen:** EC100-haara sijoitetaan päälinjaan
  niin, että sekä merivaihteen jäähdytin että koneen lämmönvaihdin ovat haaran ulkopuolella. Haara
  voi olla ennen tai jälkeen merivaihteen jäähdyttimen; EC100:n lämpö (enintään noin 8 kW) nostaa
  meriveden lämpötilaa vain noin 1–2 °C, mikä ei haittaa kumpaakaan.
- **Haaraa ei kytketä merivaihteen jäähdyttimen rinnalle**, vaikka sen painehäviö ajaisi virtausta
  haaraan ilman erillistä kuristusta: se veisi vettä merivaihteen jäähdytykseltä.
- Merivaihteen jäähdytin tarvitsee vähintään **3 t/h eli noin 50 l/min** merivettä [manuaali Advance 300, s. 36].
  Merivesipumpun tuotoksi on arvioitu noin 70 l/min koneen 650 rpm:llä (**⚠ vahvistamatta**, ks.
  [vessel](../../vessel/README.md)), joten virtaus riittää jo tyhjäkäynnillä, jos arvio pitää. EC100-haara
  ei saa pudottaa merivaihteen virtausta tämän alle [laskelma].
  **⚠ Tarkista.**

</details>

**Merivesivirtauksen varmistaminen:** Caterpillar-huolto tai varaosakirja (merivesipumpun malli ja
välitys), tai mittaus esim. läpivirtausmittarilla. Letkun irrottamista ja ämpärimittausta käyvällä
koneella ei suositella, koska kone jää silloin ilman jäähdytystä.

## Valvonta

- **Öljyn lämpötila-anturi** (päätetty 2026-10-23) säiliöön tai paluulinjaan Signal K:hon: varoitus noin 65 °C, hälytys
  noin 70 °C. Raja tulee ohjauspumpusta: Salamin 2PE vaatii vähintään 12 cSt, ja HV 32 ohenee
  sen alle noin 70 °C:n yläpuolella (Sleipner suosittelee keulapotkurille enintään 75 °C). Ensimmäisen kauden mittaukset
  näyttävät todelliset lämpötilat.
- **Paluulinjan vastapaine** (jäähdytin, ohitusventtiili, suodatin) pitää pysyä alle 25 barin, joka
  on orbitrolin (HKUS 160/4) T-linjan suurin jatkuva paine. 3–4 barin ohitusventtiilillä tämä täyttyy
  reilusti.
- **Kierroslukitusta ei tarvita lämmön takia** (PVH57, päivitetty 2026-11-03). Pumpun imupaine
  rajoittaa kierroksia vain yli 2400 rpm:n, ks. [p2-variable-pump](p2-variable-pump.md#sopivuus-vegaan-laskelma).

## Avoimet kysymykset

- [ ] Löytyykö omasta takaa 1":n palloventtiili ohitukseksi (3V2), ja kestävätkö sen tiivisteet öljyä (ei EPDM)
- [ ] Kuinka kylmänä öljy pysyy ensimmäisellä kaudella käsiohituksella; tarvitaanko sähköohjattu ohitus
- [ ] PVH57:n valmiustilan häviöteho (Danfoss tai mittaus ensimmäisellä kaudella)
- [ ] Jäähdyttimen tarkka paikka ja paluulinjan letkupituus (arvio 2–3 m säiliöstä [omistaja 2026-10-26]); paluiden yhdistämiskohta
- [x] Onko varalla oleva jäähdytin EC100 vai EC80: **EC100** (valumerkintä EC10, koodi 3249-2, 07/88, runko 185 mm) [omistaja 2026-10-27]
- [ ] Koodin 3249 merkitys (Bowman / Lancing Marine)
- [x] Vetojen määrä: **1-vetoinen**, kansissa ei väliseiniä [omistaja 2026-12-07]
- [x] Päätykansien materiaali: **valurauta**, syöpyneet [omistaja 2026-12-07]
- [x] Uuden 1-vetoisen EC100:n hinta: EC100-890-2 noin 226 £ (Lancing Marine) – 473 € [hakutulos 2026-12-07, **⚠ tarkista**]
- [ ] EC100-890-2:n tilaus (omistajat hankkivat luultavasti kokonaan uuden jäähdyttimen [omistaja 2026-12-08]; ei vielä päätös): vahvista 1-vetoisuus, ALV, rahti ja öljypuolen paineluokka
- [ ] Uudet päätykannet: sopiiko EC003-1040NB (tai muu pronssinen 1-vetoinen merivesikansi) koodin 3249-2 runkoon, vesiyhteen koko ja hinta (nykyiset romutetaan, päätös 2026-12-07)
- [x] ~~Nykyisten kansien seinämänvahvuus~~: kannet romutetaan (päätös 2026-12-07)
- [ ] Tukkeutuneiden putkien määrä ja aukeavatko ne puhdistamalla (muuten tulppaus)
- [x] Koneen merivesipumpun tuotto: noin 70 l/min 650 rpm:llä [omistaja 2026-10-22]
- [x] 650 rpm on koneen kierrosluku; pumppu on koneen etupään voimanulosotossa kiinteällä välityksellä
- [ ] Vahvista merivesipumpun tuotto (verkkohaun arvo ~70 l/min 650 rpm) ja välityssuhde
- [x] Merivaihteen (Advance 300) jäähdyttimen vaatima merivesivirtaus: vähintään 3 t/h (50 l/min) [manuaali Advance 300, s. 36]
- [x] ~~Rinnakkaishaaran virtauksenrajoitus~~: rinnakkaishaaraa ei tehdä, jäähdytin sarjaan päälinjaan (päätös 2026-12-07)
- [ ] Uusien päätykansien vesiyhteen koko ja mihin letkukokoon se sopii päälinjan 44–54 mm:n putkistossa (nykyiset romutetaan)
- [ ] Jäähdyttimen vesipuolen painehäviö koko pumpun virralla (75–190 l/min); ettei koneen jäähdytys heikkene
- [x] Jäähdyttimen paikka sarjassa: merivesilinjan loppupää, juuri ennen laidan ulostuloa [omistaja 2026-12-08]
- [ ] Meriveden lämpenemä koneen läpi (jäähdyttimelle tulevan veden lämpötila kuormalla)
- [x] Jäähdyttimen korkeus laidan ulostuloon nähden: putkisto on pitkälti vesilinjan alapuolella, joten jäähdytin pysyy täynnä ja tyhjennetään talveksi [omistaja 2026-12-08]; tarkka korkeus **⚠ tarkista**
- [ ] Merivesipumpun todellinen tuotto 1800 rpm:llä (ylittääkö 1-vetoisen rajan 170 l/min)
- [x] Vesipuolen hätäohitus jäähdyttimen ympäri: ei tehdä (päätös 2026-12-17); mitoitus 1 1/2" talteen, jos lisätään myöhemmin
- [x] Merivaihde jäähdytetään samasta merivesipiiristä omalla lämmönvaihtimellaan
- [ ] Paluulinjojen yhdistäminen ja ohitusventtiilin valinta
- [x] Ylijäähtymisen esto öljypuolella: alkuun käsiohitus 1":n palloventtiilillä (3V2) 3V1:n rinnalle (päätös 2026-12-08); termostaattinen tai sähköohjattu ohitus myöhemmin tarvittaessa, ks. [Termostaattinen ohitusventtiili](#termostaattinen-ohitusventtiili-haku-2026-12-08)
- [ ] Onko omasta takaa öljynkestävä täysaukkoinen 1":n palloventtiili 3V2:ksi; jos ei, ostetaanko ISO 5211 -laipallinen, ks. [laipallinen käsiventtiili](#kiinteistöautomaation-moottori-ja-laipallinen-käsiventtiili-2026-12-17)
- [ ] Kuivainhuohotin säiliöön (kosteus)
- [ ] Bowmanin asennusohje (HOC IOMG): asennusasento, tyhjennystulpat ja talvisäilytys; kohta 8 perustuu hakutulosten tiivistelmään
