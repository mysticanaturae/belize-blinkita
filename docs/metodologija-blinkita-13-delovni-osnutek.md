# Metodologija Blinkita 13 — delovni osnutek

**Status:** delovni osnutek za pregled, 6. december 2026  
**Namen:** raziskovalne ugotovitve postopoma prenesti v aplikacijo, pri tem pa ločiti astronomski izračun, zgodovinske primerjave in nova interpretativna pravila Blinkita.

Ta dokument ne spreminja obstoječega kalkulatorja. Vsako novo pravilo mora biti označeno kot zgodovinsko, astronomsko-operativno ali novo pravilo Blinkita, preden se vključi v uporabniški prikaz.

## 1. Trije ločeni sloji

### A. Astronomski položaj

- Rojstni krajevni čas se pretvori v UT s časovnim pasom, veljavnim za kraj in datum rojstva.
- Koordinate opazovalnega kraja so vhod za ascendent in morebitne topocentrične položaje.
- IAU ozvezdja so določena z uradnimi mejami na nebesni krogli; njihove koordinate izvirajo iz okvira B1875. Položaj in meje je treba pretvoriti v medsebojno skladen koordinatni okvir.
- Če aplikacija prikazuje ekliptični sektor in uradno ozvezdje, shrani obe oznaki. Zaradi ekliptične širine se oznaki lahko razlikujeta.
- Izračun mora zabeležiti epoho, koordinatni okvir, geocentrični ali topocentrični izvor ter uporabljeni vir efemerid.

### B. Trinajst ekliptičnih sektorjev Blinkita

Sektorji sledijo neenakomerno razporejenim presečiščem ekliptike z mejami 13 ozvezdij. Stalni izvorni vrstni red je:

**Strelec → Kozorog → Vodnar → Ribi → Oven → Bik → Dvojčka → Rak → Lev → Devica → Tehtnica → Škorpijon → Ophiuchus → Strelec**

V trenutni aplikacijski kodi so meje izražene kot J2000 vrednosti, razširjene čez 360° za lažje indeksiranje:

| Sektor | Začetna dolžina v tabeli kode |
|---|---:|
| Strelec | 266.238° |
| Kozorog | 299.656° |
| Vodnar | 327.488° |
| Ribi | 351.650° |
| Oven | 388.687° |
| Bik | 413.417° |
| Dvojčka | 450.140° |
| Rak | 477.988° |
| Lev | 498.038° |
| Devica | 533.851° |
| Tehtnica | 577.810° |
| Škorpijon | 601.047° |
| Ophiuchus | 607.638° |
| naslednji Strelec | 626.238° |

To so izhodiščne meje trenutnega modela. Pri spremembi koordinatnega okvira se morajo položaji in meje pretvoriti skupaj; oznak iz različnih epoh se ne sme neposredno primerjati.

### C. Trinajst natalnih hiš

- Hišna področja so ločena od pomenov znamenj.
- V obstoječem modelu je hiša vezana na neenako širino svojega ozvezdja.
- Ascendentno ozvezdje začne osebno zaporedje 13 natalnih hiš; stalno izvorno zaporedje od Strelca ostane prikazano kot druga plast.
- Hiše torej niso 13 enakih kotnih izsekov po 360°/13.
- Pomeni posameznih področij se vodijo v ločeni tabeli; znamenje hiše doda svoj opisni sloj.

Predlog, da bi 13. življenjsko področje opisovalo obnovo in vključevanje izkušnje po prelomnici, ostaja **nov predlog Blinkita**. Pred implementacijo ga je treba primerjati z že obstoječimi pomeni 6., 8. in 12. hiše ter potrditi v glavnem katalogu življenjskih področij.

## 2. Zgodovinski primerjalni profili

### Lillyjeva zgodnja moderna angleška astrologija

Za izrecno Lillyjevo primerjavo uporabljamo:

- 12 tropskih znamenj;
- hišne vrhove po Regiomontanovem postopku, kot ga Lilly uporablja v *Christian Astrology*;
- Lillyjeve dostojanstvene tabele in pravila sekte v ločeni primerjalni plasti.

Lillyjev profil ni sinonim za vso tradicionalno astrologijo.

### Helenistična astrologija

Hiše po celih znamenjih hranimo kot ločen zgodovinski profil. Ne zlivamo jih z Lillyjevim Regiomontanovim načinom.

## 3. Sekta in trojnosti

- Dnevna/nočna sekta je zgodovinska razvrstitev glede na položaj Sonca nad ali pod obzorjem.
- Po Ptolemajevi razlagi je Merkur dnevni, ko je jutranja zvezda, in nočni, ko je večerna zvezda.
- V Lillyjevi nočni tabeli so delovni vladarji trojnosti: ogenj Jupiter, zemlja Luna, zrak Merkur, voda Mars. Lilly pripisuje Marsu vodno trojnost podnevi in ponoči.
- Tradicionalno tabelo ohranimo za primerjavo 12 znamenj; njene vladarske dignitete se ne pripišejo samodejno Ophiuchusu.

## 4. Ophiuchus: nova plast Blinkita

- Kiron je dogovorjeni **simbolni vladar Ophiuchusa v Blinkita**, ne zgodovinski tradicionalni vladar.
- Delovni elementarni podpis je **voda → ogenj → eter**, kot zaporedje zaznave, preobrazbe in integracije.
- Kandidat za računski prikaz je enakovredna normalizacija 1/3 + 1/3 + 1/3, vendar je to treba označiti kot novo pravilo Blinkita in preveriti, preden postane končna specifikacija.
- Nočna vladarska trojica, ki je bila predlagana za Ophiuchus: Mars (voda), Jupiter (ogenj), Kiron (eter). Dnevna različica zamenja Jupitra s Soncem. To je hibridni novodobni model, ne Lillyjeva tabela za 13. znamenje.

## 5. Druga tradicionalna orodja

Aspekte, aplikativno/separativno gibanje, sprejem, dispozitorje, antiscia, vzporednice deklinacije in arabske točke hranimo kot ločene zgodovinske module. Vsak modul mora navesti uporabljeno avtoriteto, orb oziroma pravilo, koordinatni sistem in morebitno prilagoditev Blinkita.

Ne prenašamo samodejno tradicionalnih dostojanstev iz tropskega znamenja v astronomski sektor Blinkita. Vsaka taka preslikava potrebuje lastno izrecno pravilo.

## 6. Vrstni red postopne vključitve

1. Zabeležiti koordinatni okvir in epoho ob vsaki izračunani dolžini ter mejah.
2. Ohraniti tri ločene rezultate: 12-tropsko primerjavo, sektor Blinkita 13 in hišo Blinkita 13.
3. V primerjalnem izračunu preveriti uporabljeno efemerido in pretvorbo koordinat, preden spreminjamo obstoječe prikaze.
4. V uporabniško izkušnjo vključevati potrjene vsebine po modulih: hišna področja, zgodovinske metode in nova pravila za Ophiuchus.
5. Osebnih rojstnih podatkov ne vključevati v javno kodo, dokumentacijo ali testne primere.

## 7. Viri za enciklopedijo

- IAU, uradne meje ozvezdij: https://iauarchive.eso.org/public/themes/constellations/
- JPL Horizons, sistem in izhodne količine: https://ssd.jpl.nasa.gov/horizons/manual.html
- Astropy, določanje IAU ozvezdja s pretvorbo v B1875: https://docs.astropy.org/en/latest/api/astropy.coordinates.get_constellation.html
- Ptolemy, *Tetrabiblos* I.7, sekta in Merkur: https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/1B%2A.html
- William Lilly, *Christian Astrology*, trojnosti in dostojanstva: https://www.fortunetelling.link/Astrology/Christian_Astrology_1-2.pdf#page=66
- William Lilly, hišna področja: https://www.skyscript.co.uk/lilly_houses.html

