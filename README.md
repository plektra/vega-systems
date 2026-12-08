# Vegan järjestelmät

**Vegan** järjestelmien suunnittelu ja dokumentaatio. Vega on vuonna 1912 rakennettu teräshinaaja,
jota kunnostetaan vapaa-ajan käyttöön. Kaikki järjestelmät ovat samassa repossa, jotta ne voivat
viitata toisiinsa.

| Kansio | Sisältö |
|---|---|
| [vessel/](vessel/) | Yhteiset tiedot: alus, kone, vaihteisto, sähköjärjestelmän perustiedot |
| [hydraulics/](hydraulics/) | Ohjaus, keulapotkuri, ankkurivinssi: nykytila, vaatimukset, selvitykset |
| [electrics/](electrics/) | Akut, lataus, tehonjako, linkit valvonta- ja ohjauselektroniikkaan |
| [heating/](heating/) | Tilojen lämmitys, huurunpoisto ja kiertovesilämmitys |
| [seawater/](seawater/) | Koneen merivesilinjat: pumppu, jäähdyttimet, vedenpoisto |
| [maintenance/](maintenance/) | Kulutus- ja vaihto-osat kaikista järjestelmistä: mallit, määrät, edelliset ja seuraavat vaihdot |
| [datasheets/](datasheets/) | Hakemisto komponenttien datalehdistä: linkit ja tärkeimmät arvot |
| [decisions.md](decisions.md) | Voimassa olevat päätökset perusteluineen; korvatut: [decisions-archive.md](decisions-archive.md) |
| [messages.md](messages.md) | Omistajien viestit toisilleen; Claude näyttää ne istunnon alussa |
| [CLAUDE.md](CLAUDE.md) | Clauden työskentelyohjeet (myös ihmisten luettavissa) |

## Näin osallistut ilman git-osaamista

Et tarvitse gitiä, komentoriviä etkä muitakaan kehitystyökaluja. Kaikki onnistuu keskustelemalla
Clauden kanssa selaimessa tai puhelimessa.

### Kerran tehtävät

1. Luo ilmainen tunnus osoitteessa [github.com](https://github.com) ja pyydä Laria kutsumaan sinut
   tähän repoon.
2. Avaa [claude.ai/code](https://claude.ai/code) tai Claude-mobiilisovelluksessa **Code**, ja yhdistä
   GitHub-tunnuksesi pyydettäessä.
3. Valitse tämä repo.

### Joka kerta

1. **Aloita uusi istunto** jokaiselle aiheelle, esim. "ohjaussylinterin mitat" tai "akusto".
2. **Kirjoita normaalisti**, suomeksi tai englanniksi. Esimerkiksi:
   - *"Mittasin ohjaussylinterin: männän halkaisija 63 mm, varsi 32 mm, isku 250 mm."*
   - *"Mitä hydrauliikassa on vielä auki?"* (tai `/open-questions`)
   - *"Päätettiin ostaa Borellin 30502-kytkin."* (tai `/log-decision`)
   - *"Vertaa näitä kahta pumppua: <linkki>"*
3. **Kun olet valmis, sano "tallenna"** (tai `/save`). Claude tallentaa omistajien (Lari ja
   Ville) muutokset suoraan päädokumentteihin.
4. **Jos saat linkin muutosehdotukseen** (*pull request*), Claude ei pystynyt tallentamaan suoraan:
   avaa linkki ja paina **Merge pull request**. Ennen sitä muutos ei ole osa päädokumentteja.

### Vinkkejä

- **Yksi aihe per istunto** pitää muutokset pieninä, eikä kahden ihmisen yhtäaikainen työ mene
  ristiin.
- **Claude kirjaa jokaisen luvun lähteen.** Kerro, mittasitko itse, luitko datalehdestä vai
  arvaatko.
- **Kuvat ja PDF:t:** avaa GitHubin verkkosivulla järjestelmän kansio, valitse
  **Add file → Upload files** ja lataa tiedostot sen `img/`-kansioon. Kerro sitten Claudelle.
- **Mitään ei katoa.** Jokainen muutos jää historiaan ja on peruttavissa. Pyydä vain Claudea.

## Vastuuvapaus

Tämä aineisto on omistajien omia työmuistiinpanoja ja laskelmia, ei sertifioitua
insinöörisuunnittelua. Luvut voivat olla virheellisiä tai vanhentuneita. Turvallisuuskriittiset
järjestelmät (ohjaus, ankkurointi, kuormien pito) pitää tarkastuttaa pätevällä henkilöllä ennen
rakentamista. Aineistoa käytetään omalla vastuulla.

## Lisenssi

- **Dokumentit, kuvat ja data:** [Creative Commons Nimeä 4.0 (CC BY 4.0)](LICENSE.md). Saat käyttää,
  jakaa ja muokata, kunhan mainitset lähteen: *"Vegan omistajat, github.com/plektra"*.
- **Ohjelmakoodi** (esim. tulevat laskentaskriptit): [MIT](LICENSES/MIT.txt).
- **Valmistajien datalehdet ja tuotetiedot** ovat valmistajien omaisuutta. Niihin vain linkitetään,
  eivätkä ne kuulu yllä oleviin lisensseihin.

## Liittyvät repot

- **`plektra/vega-library`** (yksityinen): valmistajien manuaalit, datalehdet ja skannatut ohjeet
  kokonaisuudessaan. Omistajat voivat lisätä sen samaan Claude Code -istuntoon tämän repon kanssa.

Veneen elektroniikka (Signal K, NMEA 2000 -nodet, ESP32-tehonjakokortit) on erillisissä repoissa
osoitteessa [github.com/plektra](https://github.com/plektra). Ks.
[electrics/current-system.md](electrics/current-system.md).
