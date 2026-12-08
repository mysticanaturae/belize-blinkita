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


## 8. Doslej pregledani tradicionalni moduli

### 8.1 Sekta, dostojanstva in trojnosti

**Zgodovinsko:** sekta je dnevna ali nočna razvrstitev karte glede na Sonce nad oziroma pod obzorjem. Merkur je spremenljiv: Ptolemaj ga uvršča v dnevno sekto kot jutranjo zvezdo in v nočno kot večerno.

Lillyjeva trojnostna tabela za dostojanstva:

| Element | Dnevni vladar | Nočni vladar |
|---|---|---|
| Ogenj | Sonce | Jupiter |
| Zemlja | Venera | Luna |
| Zrak | Saturn | Merkur |
| Voda | Mars | Mars |

Dorotejeva trojnostna shema uporablja dnevnega, nočnega in sodelujočega vladarja. Njena delovna tabela je:

| Element | Dan | Noč | Sodelujoči |
|---|---|---|---|
| Ogenj | Sonce | Jupiter | Saturn |
| Zemlja | Venera | Luna | Mars |
| Zrak | Saturn | Merkur | Jupiter |
| Voda | Venera | Mars | Luna |

Lillyjeva/Ptolemajeva tabela se pri vodi razlikuje: Mars vlada vodi tako podnevi kot ponoči; sodelujočega vladarja ta tabela ne vključuje. Tabeli hranimo ločeno in vedno zapišemo, katero uporabimo.

**Pravilo razlage:** bistvena dostojanstva se beležijo ločeno (domicil, eksaltacija, trojnost, termin, dekan). Sprejem oziroma medsebojna recepcija se ne razume kot samodejno izničenje izgona, padca ali drugih šibkosti.

### 8.2 Aspekti, orbisi in gibanje

- Shranimo natančno kotno razdaljo med telesoma in tradicionalno razmerje znamenj kot ločena podatka.
- Lilly imenuje pet najmočnejših aspektov sekstil (60°), kvadrat (90°), trigon (120°), opozicija (180°) in konjunkcija (0°, ki jo označi kot aspekt v širšem, nekoliko nepravilnem pomenu). Manjše aspekte omenja ločeno; deklinacijske vzporednice so drug izračun.
- Lillyjeva razprava na str. 107 navaja tabelo orbov po dveh avtoritetah, zato je ne smemo skrajšati na eno univerzalno številčno tabelo. Njegovi primeri v istem poglavju uporabljajo npr. polovico Saturnovega orba 5° in Venere 4°; drugje polovico Jupitrovega 4°30′ ter Sončevo 7°30′ in Lunino 6°. Izbrano kolono/izdajo je treba dokumentirati.
- Pri platickem aspektu se odstopanje od natančnega kota presoja z vsoto polovic orbov obeh planetov. Prag para je zato odvisen od izbranih planetarnih orbov, ne en sam stalni orbis za vse aspekte.
- Aplikacija pomeni, da se planeti po dejanskem smernem gibanju približujejo natančnemu aspektu; separacija se začne po njegovi perfekciji in se nadaljuje, dokler telesi nista izven območja skupnega orba. Lilly opisuje tudi izjeme pri retrogradnosti in razlikuje vrste aplikacije, zato samo trenutna kotna razdalja ne zadošča. Izračun zahteva položaj in hitrost obeh teles skozi čas.
- Aspekti se v primerjalnem delu najprej računajo v jasno izbranem 12-tropskem okviru. Pravilo za aspekte v Blinkita 13 ostaja odprto; geometrija, znamenjska konfiguracija in interpretacija se hranijo ločeno.

### 8.3 Antiscije, protiantiscije in vzporednice deklinacije

**Lilly — zgodovinski primerjalni model:** antiscialna znamenja so po Lillyju enako oddaljena od začetnih točk tropskih Rakа in Kozoroga, vezanih na solsticijsko os. Njegov primer: 10° Bika se zrcali v 20° Leva. Natančno stopinjo izračuna z odštevanjem položaja znotraj znamenja od 30°.

**Računska oblika za tropsko ekliptično dolžino λ:**

- antiscija: (180° − λ) mod 360°;
- protiantiscija: antiscialna točka + 180° (mod 360°), enakovredno (360° − λ) mod 360°.

Antiscijo hranimo kot ločeno točko, ne kot fizični položaj telesa. Lilly obravnava stik z antiscialno točko kot pričevanje oziroma aspektualno povezavo; pri numeričnem izračunu aplikacija mora zabeležiti, ali uporablja samo natančno stopinjo ali tudi izbran orbis. Ne predpostavimo univerzalnega orbisa brez vira.

Ker sta osi definicije sezonski in pripadata tropskemu zodiaku, teh formul ne preslikamo samodejno na neenake ozvezdne sektorje Blinkita 13. Za Blinkita bi morali najprej izrecno določiti novo referenčno os in dokazati, kaj naj bi pomenila; do takrat antiscije ostanejo v zgodovinskem primerjalnem sloju.

**Deklinacijske vzporednice — ločen zgodovinski in računski modul:** Lillyjev *Christian Astrology* (1647) opisuje tudi »mundane parallel«, ki je enaka razdalja od meridiana in ni isto kot deklinacijska vzporednica. Poznejša, Zadkielova revidirana izdaja *An Introduction to Astrology* (1852), ki ni neposreden prepis nespremenjenega Lillyjevega izvirnika, opredeli »zodiacal parallel« kot enako deklinacijo glede na nebesni ekvator. Zato v enciklopediji natančno navedemo izdajo in ne združujemo obeh pomenov.

Računsko lahko kot ločeno geometrijo prikažemo:
- vzporednico: deklinaciji sta enaki po predznaku in blizu po velikosti;
- protuvzporednico: deklinaciji sta nasprotnega predznaka in blizu po absolutni velikosti.

To lahko izrazimo z razliko |δ₁−δ₂| za vzporednico ter |δ₁+δ₂| za protuvzporednico. δ mora biti iz istega datuma/koordinatnega standarda za oba telesa. Orb ostane izrecna nastavitev, saj ga tukaj ne razglašamo za Lillyjevo pravilo ali univerzalni standard.

### 8.4 Recepcija, dispozitorji in vladarji

**Lilly — zgodovinski primerjalni model:** v *Christian Astrology* I.19 opredeli recepcijo kot odnos, v katerem sta planeta v dostojanstvih drug drugega. Navaja domicilno recepcijo kot najmočnejšo, sprejem pa je mogoč tudi po trojnosti, terminu ali obrazu. V praksi je zato treba zapisati, po kateri dostojanstveni plasti je sprejem nastal; »recepcija« sama po sebi ne pomeni vedno enake moči. Lilly poudari, da lahko vzajemna recepcija pomaga pri presoji tudi ob težavnem ali manjkajočem aspektu, vendar to ni avtomatično zagotovilo izida.

**Dispozitor — računsko razmerje:** za vsak planet zabeležimo vladarja znamenja, v katerem je planet postavljen. To je enosmerna povezava od postavljenega planeta do vladarja njegovega znamenja. Dispozitor sam po sebi ni recepcija: za recepcijo preverimo, ali obstaja tudi povratna povezava po dostojanstvu. Pri širšem izračunu lahko posebej prikažemo verige in zanke, vendar jih ne združimo z recepcijo, aspektom ali dostojanstveno oceno.

V zgodovinskem profilu uporabimo vladarje iz izbrane 12-znamenjske tabele. Za Blinkita 13 je treba posebej določiti, kako se vrednoti planet v neenakem ozvezdnem sektorju, kako se obravnava Kiron kot simbolni vladar Ophiuchusa in ali se uvedejo povratne recepcije. Dokler teh pravil ne potrdimo, so dispozitorski izračuni za Ophiuchus **odprti**; ne pripisujemo mu tradicionalnih dignitet.

### 8.5 Loti: Sreča in Duh

Izraz **lot** (pozneje pogosto »arabska točka«) označuje izračunano ekliptično točko, ne fizičnega nebesnega telesa. Zabeležimo uporabljeno tradicijo in formulo.

Najpogostejši helenistični profil, izpričan pri Valensu in Pavlu, uporablja dnevno/nočno obratno smer. Pri ekliptičnih dolžinah v istem koordinatnem okviru, z A = Ascendent, S = Sonce in M = Luna:

| Lot | Dnevna karta | Nočna karta |
|---|---|---|
| Sreča | (A + M − S) mod 360° | (A + S − M) mod 360° |
| Duh/Daimon | (A + S − M) mod 360° | (A + M − S) mod 360° |

To je algebraična oblika usmerjenega loka, projiciranega od Ascendenta. O dnevni/nočni karti odloča položaj Sonca glede na obzorje, ne ura na uri.

**Zgodovinska primerjava:** Lillyjev *Christian Astrology* II.23 sledi Ptolemaju in uporablja formulo Ascendent + Luna − Sonce tako podnevi kot ponoči. Lilly omeni tudi obrnjeno nočno različico, vendar jo pripiše drugim in jo zavrne za svojo metodo. Zato kalkulator ne sme združiti Lillyjeve in helenistične različice v eno privzeto formulo.

Valens povezuje Lot Sreče predvsem s telesom, življenjskimi okoliščinami in dejavnostmi rok, Lot Duha/Daimona pa z dušo, umom in dejanji, povezanimi z namero ter izmenjavo. To so zgodovinski simbolni pomeni, ne empirične obljube.

Za Blinkita 13 lahko točki astronomsko-operativno izračunamo iz enotnih ekliptičnih dolžin, nato pa njuno oznako sektorja določimo z obstoječimi mejami Blinkita. To še ne pomeni, da so potrjene interpretacije lotov v 13 sektorjih ali da se loti preselijo v sistem 13 hiš; ta preslikava in hišna metoda ostajata odprti.
### 8.6 Loti Erosa in Nujnosti: dve zgodovinski družini formul

Isto ime lota lahko skriva različne formule. Zato vir, planetarne točke, smer loka in dnevno/nočno pravilo postanejo obvezni metapodatki.

Pri Valensovi zgodnejši družini (v strokovni literaturi pogosto označeni kot egipčanska) naj bo F = Lot sreče, D = Lot duha/Daimon, A = Ascendent:

| Lot | Dnevna karta | Nočna karta |
|---|---|---|
| Eros pri Valensu | (A + D − F) mod 360° | (A + F − D) mod 360° |
| Nujnost pri Valensu | (A + F − D) mod 360° | (A + D − F) mod 360° |

Pavel Aleksandrijski v poznejšem hermetičnem sklopu poveže Eros z Venero, Nujnost pa z Merkurjem. Z V = Venera, Me = Merkur:

| Lot | Dnevna karta | Nočna karta |
|---|---|---|
| Eros pri Pavlu | (A + V − D) mod 360° | (A + D − V) mod 360° |
| Nujnost pri Pavlu | (A + F − Me) mod 360° | (A + Me − F) mod 360° |

Različici ohranimo vzporedno, ne povprečimo in ne izbiramo ene kot »prave« brez namena. Valensov Eros je povezan z željo in obliko hrepenenja; pri Pavlu vključuje želje po izbiri, prijateljstvo in naklonjenost. Nujnost je v virih povezana z omejitvami, sovražnostjo oziroma zahtevnimi okoliščinami; natančen poudarek je odvisen od vira in konfiguracije karte.

Za Blinkita 13 gre za izračunljive točke iz izbrane ekliptične dolžine in že določenega Ascendenta. Interpretacija znotraj 13 ozvezdnih sektorjev in odločitev, ali bomo uporabili Valensov, Pavlov ali oba profila, ostajata odprti.
### 8.7 Pogum, Zmaga in Nemeza v Pavlovem hermetičnem sklopu

Ti trije loti so povezani s planeti Mars, Jupiter in Saturn. V viru in opisu vedno označimo, da gre za Pavlov hermetični sedmerni sklop; raziskovalni pregled navaja, da jih v ohranjenih virih pred Pavlom ne srečamo kot del tega sklopa. A = Ascendent, F = Lot sreče, D = Lot duha/Daimon:

| Lot po Pavlu | Dnevna karta | Nočna karta |
|---|---|---|
| Pogum (Mars) | (A + F − Mars) mod 360° | (A + Mars − F) mod 360° |
| Zmaga (Jupiter) | (A + Jupiter − D) mod 360° | (A + D − Jupiter) mod 360° |
| Nemeza (Saturn) | (A + F − Saturn) mod 360° | (A + Saturn − F) mod 360° |

Pavel povezuje Pogum z drznostjo, močjo in tudi škodljivimi dejanji; Zmago z vero/upom, tekmovanjem, povezovanjem in uspehom; Nemezo s skritim, razkritjem, izgnanstvom, izgubo, žalovanjem in kakovostjo smrti. To so zgodovinski pomeni, ki se presojajo skupaj z vladarjem in stanjem lota, ne kot samostojne napovedi.

Pri programu morata biti formula in izvor izpisana ob vsakem lotu. Teh treh formul ne pripisujemo Valensu; njihov prenos v Blinkita 13 in interpretacija po 13 sektorjih ostajata ločena odprta odločitev.
### 8.8 Družinski loti: starši, sorojenci in otroci

Naj bo A = Ascendent, Su = Sonce, Lu = Luna, Ma = Mars, Me = Merkur, Ve = Venera, Ju = Jupiter, Sa = Saturn. Formula A + cilj − izhodišče se računa modulo 360° iz usklajenih ekliptičnih dolžin.

| Lot in vir | Dnevna karta | Nočna karta |
|---|---|---|
| Oče — Dorotej/Pavel | od Sonca do Saturna: A + Sa − Su | od Saturna do Sonca: A + Su − Sa |
| Mati — Dorotej/Pavel/Firmik | od Venere do Lune: A + Lu − Ve | od Lune do Venere: A + Ve − Lu |
| Sorojenci — Valens/Firmik | od Saturna do Jupitra: A + Ju − Sa | od Jupitra do Saturna: A + Sa − Ju |
| Sorojenci — Dorotej/Pavel | od Saturna do Jupitra: A + Ju − Sa | ista smer, brez nočnega obrata |
| Otroci — Dorotej/Pavel | od Jupitra do Saturna: A + Sa − Ju | ista smer, brez nočnega obrata |
| Sinovi — Valens | od Jupitra do Merkurja: A + Me − Ju | ista smer, brez nočnega obrata |
| Hčere — Valens | od Jupitra do Venere: A + Ve − Ju | ista smer, brez nočnega obrata |

**Posebna različica za očeta:** Dorotej/Pavel svetujeta, da se ob Saturnu pod Sončevimi žarki namesto običajnega intervala vzame razdalja od Marsa do Jupitra, projicirana od Ascendenta; po povzetku vira ta zamenjava ne obrne smeri ponoči. To pravilo shranimo kot pogojno vejo, ne kot privzeto formulo.

Zgodovinski prepisi in prevodi niso vedno enotni glede nočnih obratov; pregled virov izrecno označi več mest, kjer angleški prevod Doroteja očitno napačno nakazuje obrat. Pred implementacijo je zato treba navesti izdajo/prevod. Valensove ločene oznake za »sinove« in »hčere« ostanejo zgodovinski zapis, ne pravilo Blinkita za določanje spola, števila ali izida nosečnosti. Noben lot se ne razlaga samostojno ali kot gotova napoved.

Te formule trenutno ostajajo 12-znamenjske zgodovinske metode. V Blinkita 13 lahko izračunamo točke iz usklajenih astronomskih dolžin in Ascendenta, vendar interpretacija po 13 sektorjih ter dodatna pravila za Ophiuchus ostajajo odprta.
### 8.9 Loti partnerstva in zakona: formule po viru

Viri ne podajajo enega univerzalnega »Lota zakona«. Včasih govorijo o lotu zakona, drugič o lotu poroke ali o več alternativnih poročnih lotih. Naj bo A = Ascendent, Sa = Saturn, Ve = Venera, Ju = Jupiter, Su = Sonce, Lu = Luna, Ma = Mars.

| Vir in različica | Dnevna karta | Nočna karta |
|---|---|---|
| Dorotej/Pavel, zgodovinska formula za moško rojstvo | Saturn → Venera: A + Ve − Sa | ista smer |
| Dorotej/Pavel, zgodovinska formula za žensko rojstvo | Venera → Saturn: A + Sa − Ve | ista smer |
| Valens II.37, splošni lot zakona | Jupiter → Venera: A + Ve − Ju | Venera → Jupiter: A + Ju − Ve |
| Valens II.38, alternativni spolno razdeljeni lot za moško rojstvo | Sonce → Venera: A + Ve − Su | ista smer |
| Valens II.38, alternativni spolno razdeljeni lot za žensko rojstvo | Luna → Mars: A + Ma − Lu | ista smer |

To so zgodovinske spolno razdeljene klasifikacije avtorjev, ne Blinkitino pravilo za sodobne spolne identitete, usmerjenost ali obliko partnerstva. Pri prikazu je treba ohraniti izvirno oznako vira in omogočiti uporabniku, da izbere primerjalni profil; ne smemo samodejno določiti formule po današnjem spolu ali partnerski vlogi.

**Negotovost in dodatne variante:** Firmik ima nočni obrat v svoji različici, za ženske pa ločeno obravnavo moža z Marsom in Venero; natančen nočni obrat je v sodobnih povzetkih označen kot negotov. Dorotej II.5–6 ohranja še lote poroke/užitka z drugimi izhodišči. Te formule ne združujemo z zgornjimi brez natančne izdaje in prevoda.

Izračun lota ne potrjuje, da se bo nekdo poročil, ločil ali našel partnerja. Zgodovinska interpretacija je odvisna tudi od vladarja, njegovega stanja in drugih pričevanj karte. Za Blinkita 13 ostajata preslikava in interpretacija odprti; formule se lahko v primerjalnem sloju izračunajo kot ekliptične točke.
### 8.10 Valensova Lota povzdignjenja in osnove

Valens II.19 opisuje Lot povzdignjenja kot razdaljo od Sonca do Ovna v dnevni karti in od Lune do Bika v nočni karti, ki se nato prenese od Ascendenta. Razlaga ga skupaj z znamenjem in vladarjem lota pri presoji ugleda, položaja in uspeha na izbranem področju.

**Odprta natančnost formule:** uredniške tabele pogosto zapišejo točne tradicionalne stopinje eksaltacije: A + 19° Ovna − Sonce podnevi in A + 3° Bika − Luna ponoči. Valensovo besedilo pa govori o Ovnu oziroma Biku, njegovi primeri pa ponekod kažejo računanje po znamenju, ne nujno po točni stopinji. Kalkulator mora zato označiti, ali uporablja znamenjski začetek ali točno stopinjo eksaltacije; tega ne združimo v neopredeljeno privzeto vrednost.

Lot osnove (Basis) je v Valensu II.23 vezan na najkrajšo razdaljo med Lotom sreče (F) in Lotom duha/Daimon (D): podnevi F→D, ponoči D→F, nato enaka razdalja od Ascendenta (A). Valens navaja, da lok ne presega sedmih znamenj in da je treba vzeti bližjo razdaljo med lotoma. Sodobni prevod in opomba razlagata, da s tem dobimo najkrajši lok in mesto pod obzorjem. Ker sama usmeritev prenosa na zodiakalnem krogu ni povsem samoumevna, to hranimo kot **delovni algoritem**, ki ga moramo preveriti na Valensovih primerih, preden ga kodiramo.

Valens povezuje Basis z življenjsko osnovo, telesnostjo in ugledom; razlaga ga skupaj z Lotoma sreče in duha ter njihovimi vladarji. To je poseben Valensov modul, ne univerzalni lot vseh tradicij. Njegov prenos v 13 sektorjev Blinkita in interpretacija ostajata odprta.
## 9. Ophiuchus — stanje pravil

**Dogovorjena simbolna plast Blinkita:** Kiron je simbolni vladar Ophiuchusa. To ni trditev o Lillyjevi ali antični tradicionalni vladavini.

**Delovni podpis:** voda → ogenj → eter, opisan kot zaznava → preobrazba → integracija. Enakomerne uteži 1/3 so le računski predlog; še niso potrjene kot končna formula.

**Delovna nočna trojica:** Mars (voda), Jupiter (ogenj), Kiron (eter). Dnevna različica je odvisna od izbrane analogije: v Lillyjevi/Ptolemajevi tabeli ostane vodni vladar Mars, ognjeni pa postane Sonce; v Dorotejevi tabeli je dnevni vodni vladar Venera, Mars drugi in Luna sodelujoča. Izbira med tema hibridnima Blinkita različicama ni zaključena. Nobena ni zgodovinsko pravilo za Ophiuchusa.

## 10. Astronomska primerjava in kakovost podatkov

- IAU-ozvezdje in ekliptični sektor sta sorodna, vendar ne istovetna podatka. Uradna IAU-ozvezdna pripadnost se določi na nebesni krogli; ekliptični sektor je položaj vzdolž ekliptike.
- JPL Horizons je bil uporabljen kot neodvisna primerjava položajev za rojstni trenutek. Primerjava je pokazala, da je treba pred spremembo kalkulatorja izrecno uskladiti epoho, precesijo, geocentrični/topocentrični položaj in vrsto ekliptične longitude.
- Trenutne meje v aplikaciji so zapisane v fiksni tabeli J2000. Pred nadgradnjo se dokumentira, kako se izračunani položaji pretvarjajo v ta okvir ali kako se meje pretvorijo v okvir datuma.
- Kadar je planet blizu meje, se shrani kotna razdalja do meje in oznaka negotovosti; sektorja ne razglasimo za natančnejšega, kot dopušča izbrani vir.
- Rezultati osebne rojstne karte in uporabničina rojstna ura ne sodijo v javno metodološko stran brez izrecnega dovoljenja.

## 11. Statusni register in odprte odločitve

Vsak kos v enciklopediji in aplikaciji dobi eno oznako:

- **ASTRONOMSKA OSNOVA** — izračunljiv položaj, koordinatni okvir ali uradna meja.
- **ZGODOVINSKI VIR** — pravilo določene tradicije in vira.
- **PRAVILO BLINKITA** — izrecna oblikovalska odločitev novega sistema.
- **DELOVNI PREDLOG** — še ni potrjen ali dokončno utežen.
- **ODPRTO** — zahteva primerjavo, vir ali uporabničino končno odločitev.

Odprte odločitve, ki jih ne smemo predstaviti kot zaključene:

1. Enoten efemeridni standard in pravilo geocentrično/topocentrično za posamezne prikaze.
2. Ali in kako se Lillyjevi aspekti, dostojanstva, recepcije ter antiscia prilagodijo 13 sektorjem.
3. Končna imena in meje vseh 13 življenjskih področij, zlasti razločitev 13. hiše od 6., 8. in 12.
4. Uteži elementarnega podpisa Ophiuchusa in status trojice Mars/Jupiter/Sonce/Kiron.
5. Končni izvorni opis vsake tehnike in izbrane izdaje tabel.
6. Zasebna kartna analiza za uporabničin primer, ločena od javnih pravil in strani.

## 12. Razširjeni viri za enciklopedijo

- Ptolemy, Tetrabiblos I.7, sekta in Merkur: https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/1B%2A.html
- Lilly, sprejem in izrazi tradicionalne astrologije: https://zodiac.stream/library/lilly/21-of-severall-termes-aspects-words-of-art-accidents-and-other-materiall/
- Lilly, *Christian Astrology*, Book I, Chapter XIX, str. 105–110: glavni aspekti, tabela orbov, aplikacija in separacija: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-19/
- Vettius Valens, *Anthology*, Book IV, chapter 25, Lots of Eros and Necessity: https://zodiac.stream/library/valens/107-25-apportionments-of-the-four-lots/
- Dorian Gieseler Greenbaum, *The Daimon in Hellenistic Astrology*, Appendices 8.D and 10.B, comparison of Valens and Paulus formulas: https://www.tarothermeneutics.com/tarotliterature/articles/daimon.pdf#page=481
- Chris Brennan, *Hellenistic Astrology*, chapter 16, Paulus’ seven Hermetic Lot formulas and descriptions: https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Chris%20Brennan%20-%20Hellenistic%20Astrology_%20The%20Study%20of%20Fate%20and%20Fortune.pdf#page=554
- Chris Brennan, *Hellenistic Astrology*, chapter 16, family Lots and source variants in Dorotheus, Valens, Paulus and Firmicus: https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Chris%20Brennan%20-%20Hellenistic%20Astrology_%20The%20Study%20of%20Fate%20and%20Fortune.pdf#page=554
- Dorotheus, *Carmen Astrologicum*, Book II.2–3, Lot of Wedding/Marriage: https://zodiac.stream/library/carmen/32-2-knowledge-of-the-lot-of-the-wedding/
- Vettius Valens, *Anthology*, Book II.37–38, Marriage Lots: https://zodiac.stream/library/valens/62-37-on-marriage-and-union-and-enjoyment-all-kinds-of-theories-and-all/
- Vettius Valens, *Anthology* II.18, Lot of Exaltation: https://zodiac.stream/library/valens/43-18-on-the-exaltation-of-the-sun-and-the-moon-toward-happiness/
- Vettius Valens, *Anthology* II.23, Lot of Basis: https://www.skyscript.co.uk/pdf/pubs/texts/valens/griscti/docs/Valens-Anthologies.pdf#page=173
- Dorian Gieseler Greenbaum, *The Daimon in Hellenistic Astrology*, Valens lot formula table and editorial notes: https://www.tarothermeneutics.com/tarotliterature/articles/daimon.pdf#page=472
- Vettius Valens, *Anthologies*, Book II, chapter 3, Lot of Fortune: https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=119
- William Lilly, *Christian Astrology*, Book II, Chapter XXIII, Part of Fortune: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-23/
- Chris Brennan, *Hellenistic Astrology*, chapter on Lots, source comparison and Fortune/Spirit formulas: https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Chris%20Brennan%20-%20Hellenistic%20Astrology_%20The%20Study%20of%20Fate%20and%20Fortune.pdf#page=554
- Lilly, *Christian Astrology*, Book I, Chapter XVI, str. 90–92, antiscije in protiantiscije: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-16/
- Lilly/Zadkiel, *An Introduction to Astrology*, revidirana izdaja 1852, definicija »zodiacal parallel« in uredniška opomba: https://tianmu.org/good-work-library/aquarian/occult-revival-and-neo-hermeticism/an-introduction-to-astrology-william-lilly
- Skyscript, zgodovinske različice trojnosti: https://www.skyscript.co.uk/triplicities.html
- Lilly, narava in pomeni hiš: https://www.skyscript.co.uk/lilly_houses.html


## 8.11 Preživetje, pridobivanje in potovanja: loti ter mesta

Ta sklop loči izračunane lote od hišnih mest, ki jih avtor razlaga glede na Lot Fortune. Zgodovinski viri ne dajejo ene same univerzalne formule za »bogastvo« ali »potovanja«.

- **Lot premoženja (Assets):** v ohranjenem Dorotejevem odlomku (I.29.17–28) se od vladarja drugega mesta šteje do drugega mesta, nato se lok projicira od Ascendenta. Hephaistio ohranja sorodno navodilo; po razlagi Roberta Schmidta je cilj začetek drugega whole-sign mesta. Ker gre za lok od planeta do mesta, ga ne obračamo samodejno glede na sektno pripadnost. Ime ni stabilno: Rhetorius in rokopisna tradicija ga ponekod imenujeta Lot preživetja oziroma načina življenja.
- **Ločeni Lot preživetja/življenja:** Dorotejev I.29.29 omenja, da je treba pogledati še ta lot, vendar formula v ohranjenem odlomku manjka. Benjamin Dykes v uredniški opombi meni, da gre verjetno za formulo, ohranjeno pri Sahlu: Jupiter do Saturna podnevi, obratno ponoči, nato projekcija od Ascendenta. Dykes hkrati opozori na drugo formulo pri Olimpijodorju (Venera–Saturn, ponoči obrnjeno). Zato je Jupiter–Saturn uporabna rekonstrukcija, ne neposredno potrjena formula iz ohranjenega Dorotejevega besedila.
- **Mesto pridobivanja pri Valensu:** 11. mesto, šteto od Lota Fortune, je »pridobivalno« in povezano s premoženjem. To je izpeljano mesto glede na Fortune, ne dodatna izračunana točka z lastnim lokom.
- **Lot tujih dežel pri Valensu:** razdalja od Saturna do Marsa se projicira od Ascendenta; isti odlomek obravnava tudi konfiguracije in časovno sprožanje potovanj. Ta točka je v prevodu označena kot Lot tujih dežel/potovanja; ne enačimo je brez pojasnila z vsakim poznejšim »Lotom potovanja«.
- **Poznejša tradicija:** Abū Maʿshar in al-Qabīsī prenašata drugačen Lot tujega potovanja: razdalja od vladarja devetega znamenja do stopinje devetega mesta, projicirana od Ascendenta, podnevi in ponoči enako. V isti zbirki je Lot navigacije z drugo, sektorsko obrnjeno formulo. To je ločena zgodovinska veja.

**Odprto za Blinkita 13:** lotov še ne razglašamo za astronomske koordinate niti jih ne preslikujemo v 13 neenakih sektorjev. Najprej moramo določiti, ali zodiakalni lok merimo po tropski dolžini ali po dejanskem ekliptičnem loku sektorjev; preveriti projekcijo in meje z neodvisnimi primeri; ter ločeno določiti, kako se 13 hiš uporablja pri štetju iz Fortune. Do takrat so to primerjalni tradicionalni izračuni, ne potrjena pravila Blinkita 13.

Viri:
- Vettius Valens, *Anthology* II.20, 11. mesto od Fortune: https://zodiac.stream/library/valens/45-20-on-the-11th-place-of-fortune-toward-happiness/
- Vettius Valens, *Anthology* II.29, potovanja in Lot tujih dežel: https://zodiac.stream/library/valens/54-29-on-travel-abroad/
- Dorotej, *Carmen Astrologicum* I.29.17–29, Dykesova izdaja in uredniške opombe (Lot premoženja ter manjkajoča formula Lota preživetja): https://fr.scribd.com/document/778341034/Dorotheus-Carmen-Astrologicum-Dykes
- Chris Brennan, *Hellenistic Astrology*, razlaga Lota, izpeljanega iz drugega mesta: https://libraryofagartha.com/Occultism/%27Aryan%27%20Occultism/Astrology/astrology%20books/Chris%20Brennan%20-%20Hellenistic%20Astrology_%20The%20Study%20of%20Fate%20and%20Fortune.pdf#page=559
- Abū Maʿshar in al-Qabīsī, *Introductions to Astrology*, VI.2.31–32: https://agriculturaceleste.com/wp-content/uploads/2025/06/Introductions-to-Traditional-Astrology-Abu-Ma-Shar-Al-Qabisi-B-Dykes-Ed.pdf#page=164


## 8.12 Valensov Lot dolga

V *Anthology* II.23 Valens izračuna Lot dolga tako, da vzame lok od Merkurja do Saturna in ga projicira od Ascendenta. V odlomku ne navede obrata formule za nočno karto; zato zapisujemo smer Merkur → Saturn in ne dodajamo sektnega obrata brez dodatnega vira. Besedilo nato razlago poveže s stanjem Lota, njegovim vladarjem in aspekti malefikov ter s povezavami do Fortune, Daimona, Accomplishment/Delovanja in drugih lotov. Lot je zato ozek kazalnik v širšem presojanju materialnih okoliščin, ne samostojna sodba o celotnem finančnem stanju.

Za zgodovinsko zvest prikaz ohranimo Valensovo terminologijo in pri izrazih »prevara« ali »tatvina« povemo, da gre za starodavno moralizirano kategorijo avtorja. Ne preslikujemo je neposredno v sodobne trditve o značaju ali vedenju osebe.

**Odprto za Blinkita 13:** aritmetična formula z ekliptično dolžino je jasna kot tradicionalni izračun, vendar še ne določa, ali naj bo novi sistemski Lot dolga projiciran po tropskem loku, po ekliptični stopinjski meri, ali kako naj se nato razvrsti glede na 13 hiš. Te odločitve ostajajo ločene od izvornega Valensovega pravila.

Vir: Vettius Valens, *Anthology* II.23: https://zodiac.stream/library/valens/48-23-on-the-lot-of-debt/ (primarna prevoda Riley in Zodiac Stream).


## 8.13 Valensova Lota tatvine in prevare

Valens *Anthology* II.24–25 navaja še dva lota, ki ju II.23 omenja v povezavi z dolgom, pridobivanjem, Fortuno, Daimonom in Lotom Delovanja (*Accomplishment*):

- **Lot tatvine (II.24):** podnevi lok Merkur → Mars, projiciran od Saturna; ponoči Mars → Merkur, prav tako projiciran od Saturna.
- **Lot prevare (II.25):** podnevi lok Sonce → Mars, projiciran od Ascendenta; ponoči obratni lok Mars → Sonce, projiciran od Ascendenta.

Pri obeh je obrat glede na dnevno/nočno karto izrecno naveden, za razliko od Lota dolga v II.23. Valens razlago povezuje s tem, ali so vladarji in loti Fortune, Daimona in Delovanja konfigurirani z omenjenimi točkami; ugodne konfiguracije z benefiki lahko spremenijo presojo. Zgodovinski izraz »tatvina« ali »prevara« zato ni sodobna psihološka oznaka, diagnoza ali dokaz dejanskega vedenja. Gre za del avtorjevega starodavnega moralnega in materialnega besednjaka.

**Odprto za Blinkita 13:** ohranimo formule kot zgodovinsko primerjalno plast. Pred kakršnokoli lastno uporabo je treba posebej določiti preslikavo planetarnih lokov na ekliptično dolžino, projekcijsko izhodišče in odnos do 13 hiš; interpretativnih etiket ne prenašamo v uporabniški profil brez jasnega soglasja in nove utemeljitve.

Viri:
- Vettius Valens, *Anthology* II.24, Lot tatvine: https://zodiac.stream/library/valens/49-24-lot-of-theft/
- Vettius Valens, *Anthology* II.25, Lot prevare: https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=177
- Vettius Valens, *Anthology* II.23, Lot dolga in kontekst drugih lotov: https://zodiac.stream/library/valens/48-23-on-the-lot-of-debt/


## 8.14 Valensov Lot Daimona in mesto Delovanja/Pridobivanja

V Valensovem besedilu je treba ločiti tri pojme, ki jih lahko prevodi ali sekundarni viri zlivajo:

- **Lot Daimona (Spirit):** izračunana točka. Valens ga izračuna po dnevni/nočni formuli, obrnjeni glede na Lot Fortune, nato presoja točko, njenega vladarja in položaj. Povezuje ga z namero, dejavnostjo, ugledom ter časovnimi obdobji delovanja.
- **Mesto Delovanja/Pridobivanja:** ni dodatna izračunana točka. Valens pove, da je 11. mesto, šteto od Lota Fortune, mesto pridobivanja oziroma dajanja dobrin; v nekaterih prevodih in razlagah se uporablja tudi izraz »Place of Accomplishment«. Oznako je treba povezati z mestom v izpeljanem krogu od Fortune, ne z novim lokom med planeti.
- **Deseto mesto od Fortune:** Valens ga primerja z MC oziroma mestom ugleda/ranga v Fortune-krogu. Lot Daimona in njegovo mesto sta pomembna pri presoji delovanja, vendar to ne pomeni, da je Daimon isto kot 10. ali 11. mesto.

Valensov II.20 poudarja 11. mesto od Fortune pri pridobivanju in dobrinah; II.19 in IV.4 povežeta Daimon z delovanjem, zaposlitvijo in ugledom ter uporabljata mesta, izpeljana od Fortune/Daimona. To so ločeni, vendar povezani sloji, ne en sam »Lot uspeha«.

**Odprto za Blinkita 13:** zgodovinsko primerjalni prikaz ohrani Valensovo dvanajstmestno štetje v zodiakalnih znamenjih. Lastna možnost Blinkita 13 bi bila izpeljati 13-mestni krog od Fortune po trinajstih hišah, vendar to spremeni tradicionalno tehniko in potrebuje ločeno ime, formulo ter preizkus. Dokler tega ne utemeljimo, 11. mesto od Fortune ni avtomatično enako 11. hiši natalne karte Blinkita.

Viri:
- Valens, *Anthology* II.20, 11. mesto od Fortune kot pridobivalno: https://zodiac.stream/library/valens/45-20-on-the-11th-place-of-fortune-toward-happiness/
- Valens, *Anthology* II.19, Fortune/Daimon in izpeljana mesta: https://zodiac.stream/library/valens/44-19-on-the-lot-of-fortune-and-of-the-daimon-toward-happiness-and-the/
- Valens, *Anthology* IV.4, Daimon in časovna obdobja za delo/rang: https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=328


## 8.15 Delo, poklic, sredstva in ugled: Valens in Lilly

Zgodovinska primerjava loči vprašanja »kaj človek počne«, »kako si služi«, »kakšen položaj dosega« in »kakšna sredstva ima«:

- **Valens:** Lot Daimona in njegov vladar sta pomembna za dejavno življenje. V IV.4 Valens pravi, da se dejavnosti presojajo posebej iz Daimona in njegovega vladarja, pri časovnem določanju pa z razdelitvami in konfiguracijami. Z Lotom Fortune primerja telesno/materialno stanje; mesta, izpeljana od Fortune, dodajo rank in pridobivanje. Gre za večplastno presojanje, ne en poklicni lot.
- **Lilly, natalna metoda:** *Christian Astrology* III.148 najprej išče significatorje poklicne veščine med Marsom, Venero in Merkurjem, z upoštevanjem njihovih položajev v 10., 1. ali 7. hiši, dostojanstev in povezav z Luno. Nato upošteva znamenje in hišo vladarja MC ter planetarne povezave. III.149 uporablja narave planetov, znamenj in njihove kombinacije za opis vrste dejavnosti ter presojo moči significatorja za ugled/uspeh. Te sezname je treba brati v kontekstu družbe 17. stoletja, ne kot današnji katalog poklicev.
- **Lilly, horarna metoda:** *Christian Astrology* II.84 odgovarja na vprašanje o primernem poklicu iz karte časa vprašanja. To je druga naloga in druga karta kot natalna presoja v III.148–149. Ne združujemo ju v eno formulo.
- **Ločena finančna plast:** Lilly drugo hišo povezuje z denarjem, imetjem, dobičkom in izgubo; deseto s poklicem/trgovino, funkcijo in ugledom. Šesta hiša v njegovem seznamu zajema zlasti bolezen, služabnike in malo živino, zato je ne obravnavamo kot univerzalni samostojni kazalnik sodobne zaposlitve.

**Odprto za Blinkita 13:** delovni model lahko pokaže štiri ločena izhodišča (dejavnost, javni položaj, materialni viri, vsakodnevna služba), vendar še ne prenašamo Lillyjevih tropskih dostojanstev ali Valensovega 12-mestnega kroga na 13 sektorjev. Najprej bomo določili, kateri položaji so astronomsko izračunani in kateri so interpretativne zgodovinske plasti.

Viri:
- Valens, *Anthology* IV.4, Daimon in dejavno življenje: https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=328
- Lilly, *Christian Astrology* III.148, rojstni poklic: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-148/
- Lilly, *Christian Astrology* III.149, poklicne aforizme: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-149/
- Lilly, *Christian Astrology* II.84, horarno vprašanje o primernem poklicu: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-84/
- Lilly, *Christian Astrology* I.7, hišne signifikacije 2. in 10. hiše: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/


## 8.16 Poti, tujina in selitve: Valens in Lilly

- **Valens:** *Anthology* II.29 navaja Lot tujih dežel kot lok Saturn → Mars, projiciran od Ascendenta; besedilo ne poda sektnega obrata za ta izračun. II.28–29 obenem poudarita, da posamezna točka sama ni dovolj: konfiguracije z Marsom, Fortuno, Daimonom, vladarji ter časovnim sproženjem ločijo pogosta potovanja od redkih, kratkih ali odloženih. Valens omenja tudi 9. mesto in Lot tujih dežel, vendar komentatorske opombe opozarjajo, da nista nujno povsem enaka pojma.
- **Lilly:** v natalnem poglavju *Christian Astrology* III.183 razlikuje bližnja potovanja (3. hiša) od daljših/tujih (9. hiša) ter preučuje Luno in Merkur, njihove povezave, znamenja in hiše; nadalje razpravlja o vzroku, uspehu in kontekstu poti. To je rojstna presoja nagnjenosti in okoliščin potovanja, ne horarna karta za vprašanje, ali bo konkretno potovanje uspelo.
- **Primerjalna ugotovitev:** oba avtorja združujeta več pričevanj in časovno presojo; nobenega posameznega »potovalnega« kazalnika ne obravnavamo kot zagotovilo za selitev, emigracijo ali prihodnji dogodek.

**Odprto za Blinkita 13:** treba bo ločeno določiti (1) natalno nagnjenost k poti, (2) posamezno vprašanje o poti, (3) potovalni čas in (4) dolgotrajno bivanje v tujini. Valensovo točko primerjamo z 12-mestnim zgodovinskim krogom; morebitna uporaba v 13-hišnem krogu je nova hipoteza, ne neposreden prenos stare formule.

Viri:
- Valens, *Anthology* II.28, potovanja po Hermippu: https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=186
- Valens, *Anthology* II.29, potovanja v tujino: https://zodiac.stream/library/valens/54-29-on-travel-abroad/
- Lilly, *Christian Astrology* III.183, natalna presoja potovanj: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-183/


## 8.17 Učenje, znanje in raziskovanje

Zgodovinski viri ločijo **kognitivne sposobnosti**, **predmet znanja**, **formalno ali versko izobraževanje** in **korist od uporabe znanja**:

- **Valens:** 9. mesto povezuje z božanskim, tujino, astronomijo, oraklji, vedeževanjem ter skritimi/mističnimi dejavnostmi. To je široka zgodovinska kategorija, ne samo sodobno višje šolstvo. Valens presoja stanje mesta, planete, vladarje in časovne konfiguracije; 9. mesto samo ne določa stopnje izobrazbe ali gotovega poklica.
- **Lilly, natalna presoja razuma:** *Christian Astrology* III.109 pri wit/understanding posebej obravnava Merkur in njegovo konfiguracijo z Luno ter njuno stanje. V tem poglavju ne enači intelektualne sposobnosti preprosto z 9. hišo.
- **Lilly, horarno vprašanje o znanju:** Book II pri vprašanju, ali bo nekdo pridobil določeno znanje oziroma ali je njegovo znanje dobro, dodeli 9. hišo predmetu/znanosti in primerja njenega vladarja z Ascendentom, Luno, dostojanstvi ter aspekti. To je presoja konkretnega vprašanja iz karte trenutka, ne natalna meritev inteligence.
- **Lilly, verska presoja:** natalno poglavje III.142 obravnava religijo posebej prek osi 3./9. hiše, planetov in Jupitra. Zgodovinske verske kategorije moramo ohraniti kot kulturno pogojeno terminologijo.

**Odprto za Blinkita 13:** področje 9. hiše naj ostane ločeno od sposobnosti učenja. Primerjalni profil lahko ločeno pokaže učenje/razumevanje, višji študij in znanstveno zanimanje, religioznost/duhovno prakso ter koristi od znanja. To so področja za razmislek, ne diagnoze ali merila inteligence; njihova preslikava v 13 hiš zahteva ločeno odločitev.

Viri:
- Valens, *Anthology* IV.12, imena 12 mest: https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/
- Lilly, *Christian Astrology* III.109, Wit or Understanding: https://krasiancientastrology.com/wp-content/uploads/2016/11/CA-III.pdf#page=57
- Lilly, *Christian Astrology* II, horarno vprašanje o znanju: https://zodiac.stream/library/lilly/77-if-one-shall-profit-by-his-knowledge-be-it-in-what-kind-it-will/
- Lilly, *Christian Astrology* III.142, religija v natalni presoji: https://zodiac.stream/library/lilly/146-of-the-religion-of-the-native/


## 8.18 Starši, odnos do staršev in dom

Starodavni viri ločujejo **stanje staršev**, **odnos otroka do staršev**, **medsebojni odnos staršev**, **dediščino** in **dom/bivališče**. Teh tem ne zlivamo v en sam pokazatelj družinskega življenja.

- **Valens:** v *Anthology* II.31 pri presoji očeta in matere uporablja več planetarnih kazalnikov in njihove vladarje, pri čemer se nabor deloma spreminja glede na dnevno/nočno karto; v istem poglavju navede lota staršev. II.33 obravnava konfiguracije, ki jih imenuje ločitev staršev. To je zgodovinski sklop pravil, ne zanesljiv dokaz, da sta se starša osebe dejansko ločila.
- **Lilly:** v *Christian Astrology* III.122–126 obravnava mater, očeta, očetovo premoženje, medsebojni odnos staršev in naklonjenost staršev do otroka. V III.126 za vprašanje odnosa z otrokom uporablja dnevno karto: Sonce za očeta, Luna za mater; ponoči Saturn za očeta in Luna za mater. To je specifična metoda tega poglavja, ne enotna simbolna tabela za vse avtorje in vprašanja. Lillyjev seznam 4. hišo povezuje z očetom/koreni in domom, vendar se specifični označevalci razlikujejo po vprašanju.
- **Dorotej:** starše obravnava z več tehnikami, vključno z ločenima lotoma očeta in matere ter stanjem Sonca/Lune, njihovih vladarjev in aspektov; njegove različice so že evidentirane v prejšnjem sklopu o družinskih lotih.

**Metodološka omejitev:** starodavni avtorji so pogosto podajali deterministične napovedi o ločitvi, smrti, statusu ali »legitimnosti« staršev. V enciklopediji jih lahko navedemo kot zgodovinsko pričevanje z jasnim virom, vendar jih ne pretvorimo v sodobno trditev, diagnozo ali avtomatsko osebno napoved. Za Blinkita 13 ostaja treba ločeno določiti dom/korene, odnos do vsakega starša, partnerski odnos staršev in družinsko premoženje; njihove stare sektorske signifikatorje še ne preslikujemo v 13 hiš.

Viri:
- Valens, *Anthology* II.31, starši in loti: https://zodiac.stream/library/valens/56-31-otherwise-on-parents-from-timaeus/
- Valens, *Anthology* II.33, zgodovinsko poglavje o ločitvi staršev: https://zodiac.stream/library/valens/58-33-on-separation-of-parents/
- Lilly, *Christian Astrology* III.126, odnos staršev do otroka: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-126/
- Dorotej, *Carmen Astrologicum* I.13–15, starševski loti: https://krasiancientastrology.com/wp-content/uploads/2016/11/dorotheus1.pdf#page=8


### 8.19 Sorojenci: število, stanje in odnos

**Dorotej in Valens — lot kot dodatni kazalnik:** oba izročila poznata Lot sorojencev, ki se računa iz loka Saturn–Jupiter, projiciranega od Ascendenta. Dorotejeva različica ohranja isto smer podnevi in ponoči; Valensova jo ponoči obrne. Lot ni samostojen števec: presoja zahteva tudi znamenje, njegovega vladarja in druge povezave. Dorotej posebej obravnava naklonjenost oziroma skladnost med sorojenci prek vladarja lota.

**Lilly, *Christian Astrology* III.118–121:** kot glavne označevalce uporablja 3. hišo, njenega vladarja in planete v njej; Mars je splošni označevalec bratov, Luna sester. III.118 presoja možno številčnost po plodnosti planetov in znamenj. III.119 ločeno obravnava stanje sorojencev, III.120 odnos med njimi in domačinom, III.121 pa število. Lilly poda tudi izjemo, kadar spraševalec želi vedeti o prihodnjih sorojencih iste matere. V dodatnem natalnem primeru III.178 sam prizna, da je število težko oceniti iz karte starejšega sorojenca.

**Omejitev za primerjavo:** horarno poglavje II.29 o tem, ali se spraševalec in sorojenec razumeta, je karta vprašanja, ne natalna metoda; ne združujemo ga z III.118–121. Prav tako starodavnih napovedi o smrti, spolu ali številu sorojencev ne prikazujemo kot gotovih dejstev.

**Blinkita 13 — odprta pravila:** življenjsko področje sorojencev ostane ločeno od znamenj. Predlagano je, da razlikujemo (1) število oziroma širšo sestavo družine, (2) kakovost odnosov, (3) podporo ali napetosti ter (4) vlogo širšega sorodstva; to je oblikovna odločitev Blinkite, ne sklep iz zgodovinskega vira. Še nismo določili, kateri kazalniki veljajo v 13 hišah, ali lot sorojencev ohrani klasično formulo in kako se izognemo dobesednim napovedim.

Viri: Valens, *Anthology* II.40, https://zodiac.stream/library/valens/65-40-on-brothers/ ; Dorotej, *Carmen Astrologicum* I, Lot sorojencev in poglavje o naklonjenosti, https://krasiancientastrology.com/wp-content/uploads/2016/11/dorotheus1.pdf#page=11 in https://zodiac.stream/library/carmen/21-20-knowing-the-love-of-the-brothers/ ; Lilly, *Christian Astrology* III.118–121, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-118/ , https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-119/ , https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-120/ , https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-121/ ; Lilly III.178, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-178/ .

### 8.20 Prijatelji, podporniki in upi

**Valens — več kot eno mesto:** *Anthology* IV.12 navaja prijatelje in upanja med temami 11. mesta (Good Daimon), skupaj z darovi. Valensov II.6 obravnava dobrodejnost planetov v Good Daimon; ta simbolika ne pomeni, da je vsak prijatelj vedno koristen. Valens drugod povezuje prijateljske vezi tudi z drugimi mesti, zato 11. mesto ni edina mogoča oznaka za vse družbene odnose.

**Dorotej — družbena naklonjenost prek več pokazateljev:** v *Carmen Astrologicum* I opisuje, da močna in dobro postavljena dobrotnika Jupiter in Venera lahko prineseta ugled, prijatelje in poznanstva, zlasti v ugodnem odnosu do svetil. To je širša presoja družbene podpore, ne enakovredna Lillyjevemu specializiranemu poglavju o prijateljih.

**Lilly — natalna in horarna raven:** v *Christian Astrology* I.7 navede 11. hišo kot hišo prijateljstva, upanja, zaupanja ter zvestobe oziroma neresnicoljubnosti prijateljev. Natalno III.150 presoja kakovost in stanovitnost prijateljev prek planetov v 1. ali 11. hiši ter njunih vladarjev. III.151 primerja dve rojstni karti za skladnost med osebama. Horarno II.87–88 odgovarja na konkretno vprašanje o upanju oziroma strinjanju s prijateljem; tega ne zamenjamo z natalno presojo.

**Blinkita 13 — odprta pravila:** prijateljstvo, širša skupnost, pokroviteljstvo/podpora in osebni upi so sorodni, vendar ločljivi pojmi. Predlagana razčlenitev je nova uredniška odločitev Blinkite, ne starodavno pravilo. Za zdaj ne določamo, da jim avtomatično pripada ena od 13 hiš; treba je najprej dokončati katalog življenjskih področij in nato primerjati funkcijo z obstoječimi področji. Zgodovinske oznake »dober/slab prijatelj« ne bomo prikazovali kot preverjeno dejstvo o konkretni osebi.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Dorotej, *Carmen Astrologicum* I, https://krasiancientastrology.com/wp-content/uploads/2016/11/dorotheus1.pdf#page=21 ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; III.150, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-150/ ; III.151, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-151/ ; horary II.87–88, https://www.astrologiahumana.com/WilliamLilly-ChristianAstrology-BookII.pdf#page=333 .

### 8.21 Nasprotniki, spori in zaščita meja

**Valens — sovraštvo ni omejeno na eno mesto:** v *Anthology* IV.12 povezuje sovraštvo tako s 12. mestom kot s 6. mestom; 12. vključuje še tujino, nevarnosti, sodišča in trpljenje, 6. pa poškodbo in bolezen. V II.15 pri opisu mest ponovno poudari, da se pomen presoja skupaj z vladarji, planeti in konfiguracijami. To je širša tradicionalna shema tem, ne dokaz, da ima oseba prikritega nasprotnika.

**Lilly — natalna presoja proti horarnemu vprašanju:** *Christian Astrology* III.153 obravnava kakovost sovražnikov, III.154 pa tradicionalno presojo, ali domačin premaga nasprotnike. To sta poglavji zgodovinske natalne astrologije, z izrazito determinističnimi in danes neustreznimi napovedmi o smrti, zaporu ali nasilju; v enciklopediji jih lahko dokumentiramo kot zgodovino, ne pa prenesemo kot osebne napovedi. Horarni II.58 rešuje vprašanje o konkretnih odprtih nasprotnikih; Lilly v II.59 ločeno obravnava neimenovane oziroma skrivne sovražnike. Horarna vprašanja niso natalna diagnoza odnosov.

**Razlikovanje področij:** 7. hiša v horarnem vprašanju lahko označuje imenovano drugo osebo oziroma odprto nasprotno stran; 12. hiša je v Lillyjevem horarnem postopku namenjena neimenovanim nasprotnikom. Te oznake se ne smejo spremeniti v trditev o namenu ali značaju resnične osebe. Valensova vključitev 6. mesta dodatno pokaže, da avtorji niso uporabljali ene nespremenljive sheme.

**Blinkita 13 — odprta pravila:** področje je bolje zasnovati okoli konfliktov, tekmovanja, ovir, mej, reševanja sporov in občutka varnosti, ne okoli potrjevanja »skritih sovražnikov«. To je nova uredniška smer Blinkite. Njena preslikava v 13 hiš, ločitev med notranjim doživljanjem in zunanjim dogodkom ter povezava s konkretnim horarnim orodjem ostajajo odprte. Nobena astrološka oznaka ne potrjuje zlorabe ali nevarnosti; pri dejanskem tveganju štejejo konkretni dogodki in ustrezna pomoč.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.15, https://zodiac.stream/library/valens/151-2-on-the-twelve-turning-for-the-topic-of-action-and-inaction/ ; Lilly, *Christian Astrology* III.153, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-153/ ; III.154, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-154/ ; horarni II.58, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-58/ ; II.59, https://zodiac.stream/library/lilly/92-of-secret-enemies-not-named/ .

### 8.22 Telesna konstitucija, vitalnost in bolezen v zgodovinskih virih

**Ptolemaj, *Tetrabiblos* III.11–12:** opisuje presojo telesnih poškodb in bolezni iz kombinacij okoli Ascendenta, svetil in planetov, ki jih aspektirajo; nato poda telesne dele, tradicionalno pripisane planetom. Njegov model zato ni zgolj »6. hiša = zdravje«. Gre za predmoderno korespondenco, ki vsebuje tudi konkretne patološke napovedi, danes brez veljavne diagnostične osnove.

**Lilly, *Christian Astrology* III.106:** obravnava telesni temperament prek ascendenta in njegovega vladarja, planetov v/na aspektu z Ascendentom, Lune in njenega obdajanja, Sončevega letnega obdobja ter vladarja geniture. Kakovosti vroče/hladno in suho/vlažno združi v takratno humoralno shemo. To je zgodovina naravoslovnih predstav 17. stoletja, ne sodobna fiziologija. Lillyjevi kasnejši direkcijski opisi zdravja pripadajo časovnim tehnikam in jih prav tako ne smemo brati kot zdravstveno prognozo.

**Razlika v pristopu:** Ptolemaj poda podrobnejšo konfiguracijsko razpravo o poškodbah in boleznih; Lillyjev III.106 je predvsem razvrščanje temperamenta/kompleksije. Oboje je treba ločiti od sodobne medicine in tudi medsebojno, ne združiti v eno lestvico »zdravja«.

**Blinkita 13 — meja in odprta odločitev:** če aplikacija ohrani zgodovinski arhiv, naj te vsebine označi kot zgodovinske teorije, brez napovedovanja bolezni, plodnosti, invalidnosti, življenjske dobe ali smrti. Trenutno ni potrjeno novo 13-hišno področje za zdravje in ni določena nobena interpretativna preslikava v neenake sektorje Blinkite. Astronomsko natančen položaj ne spremeni statusa astrološke metode v medicinsko dokazano orodje. Zdravstvene težave sodijo k usposobljenemu zdravstvenemu strokovnjaku.

Viri: Ptolemaj, *Tetrabiblos* III.11–12, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3C%2A.html ; III.1–3, splošni vrstni red in metoda natalne presoje, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3a%2A.html ; Lilly, *Christian Astrology* III.106, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-106/ .

### 8.23 Religija, duhovna praksa in vedeževanje

**Valens — 9. mesto ima več plasti:** *Anthology* IV.12 ga povezuje z Bogom, astrologijo, oraklji, božanskimi prikazovanji, vedeževanjem in mističnimi/skritimi zadevami. V II.15 opisuje rituale, molitve in oraklje v povezavi z 9. ali 3. mestom; presojo spreminjajo drugi kazalniki. Zato »duhovnost« ni edina ali enotna oznaka 9. mesta.

**Lilly — religija v krščanskem okviru:** *Christian Astrology* III.142 presoja religioznost prek 3. in 9. hiše, planetov v njih ter Jupitra. Lilly izrecno zapiše, da zvezde po njegovem ne vsilijo posameznikove vere, temveč le kažejo naravno nagnjenost. Njegov opis je zgodovinski krščanski pogled, ne nevtralna medverska lestvica. V istem poglavju omenja prerokovanje in vedeževanje, ki ju beležimo ločeno.

**Ptolemaj — širša kozmološka kategorija:** 9. hišo označi kot mesto »Boga«; to ni enako Lillyjevi krščanski natalni sodbi o pravovernosti. Religiozna praksa, filozofsko/mistično zanimanje in vedeževanje niso ista tema.

**Blinkita 13 — predlagana razčlenitev:** (1) osebna vera ali verska pripadnost, (2) duhovna ali kontemplativna praksa, (3) filozofsko/skrivnostno raziskovanje in (4) vedeževanje kot veščina oziroma kulturna praksa naj bodo ločene teme. To je uredniški predlog Blinkite, ne starodavna taksonomija. Ne določamo »pravilne« vere, duhovnega statusa ali paranormalne sposobnosti iz rojstne karte. Preslikava v 13 hiš ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.15, https://zodiac.stream/library/valens/97-15-on-the-third-and-ninth-place-from-the-ascendant/ ; Lilly, *Christian Astrology* III.142, https://zodiac.stream/library/lilly/146-of-the-religion-of-the-native/ ; Ptolemaj, *Tetrabiblos*, 9. hiša, https://www.rybn.org/ANTI/ADMXI/documentation/ADMXI/IV.ALGORITHMS/HADES/ASTROLOGY/TETRABIBLOS/1822_Ptolemy_-_Tetrabiblos.pdf#page=167 .

### 8.24 Partnerstvo in zakon v natalnih tradicijah

**Ptolemaj, *Tetrabiblos* IV.5:** poglavje govori o zakonski zvezi oziroma pravno priznani skupnosti. Ptolemaj uporablja Luno za moško rojstvo in Sonce za žensko, da presoja čas in število zakonskih zvez ter lastnosti zakonca; nato primerja svetila v obeh rojstnih kartah za obstojnost skupnega življenja. Gre za starorimski družbeni okvir, ne sodobno univerzalno teorijo vseh partnerstev.

**Lilly, *Christian Astrology* III.137 in III.181:** prav tako loči metode za »žensko« in »moško« rojstno karto ter presoja možnost, čas, število zvez in opis zakonca. III.181 je prikaz konkretne karte in sklepa iz več kazalnikov, ne splošna formula. Njegove napovedi videza, števila zakonov, družinskega statusa in premoženja zakonca hranimo samo kot zgodovinski primer. Horarna poglavja o sklenitvi zakona ali odnosu odgovarjajo na izrecno vprašanje v trenutku vprašanja in niso zamenljiva z natalno metodo.

**Loti in sorodne točke:** formule za lot partnerstva/zakona ter njihove razlike po virih so zabeležene v predhodnem modulu 8.9. Lot je dodatna izračunana točka; ni sopomenka za 7. hišo, planetarni označevalec ali primerjavo dveh kart.

**Blinkita 13 — predlagana nevtralna struktura:** ločimo (1) željo ali izbiro partnerske zveze, (2) zavezanost in dogovore, (3) vzajemnost, skupno življenje in sodelovanje, (4) dinamiko oziroma kakovost odnosa ter (5) varnost in osebne meje. To je sodobna uredniška zasnova Blinkite, ne sklep, ki ga lahko izpeljemo neposredno iz starih virov. Sistem ne sme predpisovati zakona kot nujnega življenjskega izida, sklepati o številu partnerjev ali potrjevati, da je škodljiv odnos usojen. Preslikava v 13 hiš ostaja odprta.

Viri: Ptolemaj, *Tetrabiblos* IV.5, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; Lilly, *Christian Astrology* III.137, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-137/ ; III.181, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-181/ ; predhodno: 8.9, loti partnerstva in zakona.



### 8.25 Otroci in starševstvo v natalnih virih

**Ptolemaj, *Tetrabiblos* IV.6:** presoja otroke iz planetov na oziroma v aspektu z MC in njegovim sledečim mestom, po potrebi tudi iz nasprotnih mest; med pokazatelje vključi Luno, Jupitra, Venero ter druge planete. Poglavje obravnava možnost, število, spol in usodo otrok po takratnih bioloških ter družbenih predpostavkah. Te napovedi so zgodovinski artefakt, ne zanesljiv podatek o plodnosti ali prihodnosti otroka.

**Lilly, *Christian Astrology* III.138 in III.182:** III.138 se posveča številu otrok, pri čemer uporablja predvsem 5. in 11. hišo, njuna znamenja in planete; III.182 je dodatna študija primera. Tudi Lilly združuje več pričevanj, a sklepa v predmodernem okviru plodnosti, spola in preživetja. Njegov horarni Book II, poglavja o otrocih, odgovarja na konkretno vprašanje in ni natalni opis starševstva.

**Lot otrok:** Dorotejeva in Pavlova formula je že dokumentirana v modulu 8.8. Izračun lota ni isto kot presoja 5./11. hiše, osebna želja po otrocih ali medicinska ocena plodnosti.

**Blinkita 13 — predlagana ločitev:** (1) izkušnja in izbira starševstva, (2) odnos in skrb za otroke, (3) ustvarjalno mentorstvo oziroma skrb za mlajše, (4) reproduktivno zdravje kot izključno nemedicinska tema aplikacije — brez ocenjevanja plodnosti, števila nosečnosti, spola, preživetja ali izida. Prve tri so sodobni interpretativni predlogi; četrta je meja proizvoda. Sistem mora dopuščati, da oseba nima otrok ali jih ne želi, in ne sme predpostavljati biološkega ali zakonskega modela družine. Preslikava teh tem v 13 hiš ostaja odprta.

Viri: Ptolemaj, *Tetrabiblos* IV.6, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; Lilly, *Christian Astrology* III.138, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-138/ ; III.182, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-182/ ; Valensov pregled porazdelitve tem za otroke, https://raw.githubusercontent.com/janegca/latex-valens/main/Valens-Anthologies-Annotated.pdf#page=444 ; Lot otrok: glej 8.8.



### 8.26 Komunikacija, novice in pisno izražanje

**Valens — bližnje vezi in izmenjave:** v *Anthology* IV.12 3. mesto združi s sorojenci, sorodniki, prijatelji in zadevnimi čustvenimi vezmi; njegova osnovna razdelitev ni sodobna kategorija »komunikacijskega sloga«. V II.15 se 3. in 9. mesto pojavita ob novicah, potovanjih, stikih s tujino in orakljih, vendar v kontekstu časovnih predaj in drugih kazalnikov.

**Lilly — tretja hiša v praksi:** *Christian Astrology* I.7 povezuje 3. hišo s sorojenci, sorodniki, sosedi, kratkimi potmi ter novicami, pismi in poročili. Knjiga II nato te teme razdeli v konkretna horarna vprašanja: ali je govorica resnična, ali bo prispelo sporočilo, kakšen bo nasvet ali kratka pot. To so vprašanja o posameznem dogodku, ne samodejni natalni opis človekove komunikacije. Dorotejova *Carmen Astrologicum* V.15 podaja elektivno pravilo za čas pisanja/poučevanja — Merkur z Luno, brez škodljivcev in v določenem stanju; to je izbira primernega trenutka, ne natalna presoja.

**Ločitev od intelekta:** Lilly III.109 obravnava »wit or understanding« predvsem prek Merkurja in Lune. Ta modul ohrani znanje, učenje in miselne sposobnosti ločeno od vsakodnevnega sporočanja, pisanja, govora ter širjenja informacij. Teme se lahko prekrivajo, vendar niso isti kazalnik.

**Blinkita 13 — predlagane teme:** (1) vsakodnevno izražanje in poslušanje, (2) pisanje in izmenjava informacij, (3) lokalno okolje in kratke poti. To so sodobne uredniške skupine, ne dokazani rezultati iz karte. Odnos s sorojenci ostane ločen pod družinsko temo. Preslikava v 13 hiš in morebitna povezava z Merkurjem ostajata odprti.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.15, https://zodiac.stream/library/valens/97-15-on-the-third-and-ninth-place-from-the-ascendant/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Book II, III.90–93, kazala in horarna vprašanja za 3. hišo, https://www.fortunetelling.link/Astrology/Christian_Astrology_1-2.pdf#page=13 ; Lilly III.109, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-109/ ; Dorotej, *Carmen* V.15, https://sevenstarsastrology.com/elections-art-choosing-times-3-dorotheus-letters-teaching/ .



### 8.27 Ustvarjalnost, užitek in prosti čas

**Lilly — 5. hiša kot veselje in razvedrilo:** *Christian Astrology* I.7 izrecno poveže 5. hišo z užitkom, veseljem in zabavo; našteje tudi pojedine, gostilne, igre in gledališke predstave, skupaj z otroki ter nekaterimi drugimi zgodovinskimi temami. To je konkreten zapis družbenega življenja 17. stoletja, ne moderna definicija »ustvarjalnosti«. V III.170 (profections) opis 5. hiše prav tako poveže z veseljem, razvedrilom in otroki; gre za časovno tehniko, ne splošno natalno lastnost.

**Valens — 5. mesto ni zgolj rekreacija:** *Anthology* IV.12 našteje otroke, prijateljstvo, partnerstvo in dobroto/dar kot teme 5. mesta. V tem seznamu ni Lillyjeve enake eksplicitne poudaritve predstav in zabave. Skupaj razkrivata prekrivanje, ne pa ene izvorne, nespremenljive definicije.

**Ločitev od sorodnih tem:** starševstvo je že v 8.25; zakonsko partnerstvo v 8.24; prijatelji in podporniki v 8.20. Ne bomo teh kategorij ponovno združili v eno 5. hišo. Ljubezenska zabava ali romantično dvorjenje prav tako ni nujno isto kot trajna zveza ali zakonska zaveza.

**Blinkita 13 — predlog in status:** prosti čas, igra, ugodje, nastopanje in ustvarjalno izražanje so predlagana sodobna življenjska področja. »Ustvarjalnost« je nova razširitev Blinkite, ki jo je treba opredeliti z uporabniškimi primeri in preveriti, da se ne prekriva preveč s poklicem, učenjem ali duhovno prakso. Nobenemu področju še ne dodeljujemo določene od 13 hiš; prav tako iz karte ne sklepamo, kako se mora oseba zabavati ali kaj mora ustvarjati.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Lilly III.170, profekcija v 5. hišo, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-170/ .



### 8.28 Sanje in notranje podobe

**Lilly — dve različni nalogi:** *Christian Astrology* III.143 obravnava natalno nagnjenost oziroma značilnosti sanj prek planetarnih pokazateljev. Book II, poglavji LXXVII–LXXVIII, pa sta horarni: odgovarjata na konkretno vprašanje, ali sanje kaj pomenijo oziroma kaj pomenijo strašljive sanje. Horarne metode ne prenašamo v natalni profil; Lillyjevi sklepi o napovedni veljavnosti sanj ostajajo zgodovinska astrologija.

**Artemidor — sanjska razlaga zunaj natalne astrologije:** *Oneirocritica* (2. stoletje n. št.) je samostojen priročnik za razlago sanj, ne natalna karta ali hišni sistem. V I.1 razlikuje sanje, ki odražajo trenutno stanje/izkušnjo (enhypnion), od alegoričnih preroških sanj (oneiros), ki naj bi napovedovale prihodnje dogodke. Delo je pomemben primarni vir za zgodovino antične kulture in razlage sanj, ne dokaz, da so sanje preroške.

**Blinkita 13 — predlagana sodobna obravnava:** ločimo (1) zapis in priklic sanj, (2) čustva/teme, ki jih sanje odsevajo, (3) simbolno ali duhovno osebno razlago in (4) trditev o prerokovanju. Prve tri so lahko refleksivna orodja, če so jasno predstavljene kot osebna interpretacija; četrte ne smemo potrditi kot dejstvo iz karte ali sanjskega simbola. Noben astrološki pokazatelj ne diagnosticira motnje spanja ali duševnega zdravja. Preslikava na 13 hiš ostaja odprta; to področje morda sodi v enciklopedijo orodij, ne v eno samo življenjsko hišo.

Viri: Lilly, *Christian Astrology* III.143, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-143/ ; horarni II.77–78, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-77/ in https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-78/ ; Artemidor, *Oneirocritica* I.1, https://www.attalus.org/translate/artemidorus.html ; sodobna akademska obravnava, https://academic.oup.com/book/40085 .



### 8.29 Dom, bivališče, zemljišče in pripadnost kraju

**Valens — dom in sprememba kraja:** v *Anthology* IV.12 4. mesto poveže z mestom, hišo, imetjem, bivališči, preobrati in spremembami kraja; na istem seznamu navede tudi otroke in starejše osebe. II.2 pri uporabi »dvanajstih obratov« razporedi teme glede na izhodiščno osebo, zato se pomen mesta spreminja glede na to, čigavo življenje opazujemo. Ne moremo ga skrajšati na psihološki pojem »notranjih korenin«.

**Lilly — fizični in pravni pomen četrte hiše:** *Christian Astrology* I.7 našteva očeta, zemljišče, hiše in posestva, dediščino, obdelavo zemlje, skrite zaklade, mesta, stare domove, vrtove, polja in naravo zemljišča. Book II uporablja 4. hišo pri konkretnih vprašanjih o nakupu ali kakovosti hiše/zemlje; to je horarno vprašanje, ne natalna trditev o tem, koliko se bo nekdo selil. V natalnih poglavjih III.122–126 pa ločeno obravnava mater, očeta, njuno razmerje in odnos staršev do domačina.

**Prekrivanje, ne enačenje:** stara 4. hiša združuje starša, dom, zemljišče, dediščino, mesto in konec zadeve. Za Blinkitin katalog jih obravnavamo kot povezana, vendar ločena življenjska področja. Selitev kot potovalni dogodek ostane pri travel modulu; dolgoročna nastanitev in občutek pripadnosti kraju sta druga vprašanji. Lastništvo/premoženje se ne enači z občutkom doma.

**Blinkita 13 — predlog:** ločimo (1) vsakodnevni dom in bivanjsko okolje, (2) dolgoročno naselitev ter povezanost s krajem, (3) zemljišče/nepremičnino in pravno lastništvo ter (4) širše družinske korenine. To je nova uredniška struktura. Še nismo odločili, ali so to podteme ene Blinkitine hiše ali več ločenih področij; ne preslikamo jih samodejno na četrto od 13 hiš.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.2, https://zodiac.stream/library/valens/151-2-on-the-twelve-turning-for-the-topic-of-action-and-inaction/ ; Lilly, *Christian Astrology* I.7, https://zodiac.stream/library/lilly/8-of-the-twelve-houses-their-nature-and-signification/ ; natalni starši III.122–126: https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-126/ ; horarna vprašanja o hiši/zemlji, Book II, https://tianmu.org/good-work-library/aquarian/occult-revival-and-neo-hermeticism/an-introduction-to-astrology-william-lilly .



### 8.30 Ugled, družbeni položaj in javno priznanje

**Valens — 10. mesto:** *Anthology* IV.12 ga poveže z dejanjem/delovanjem, ugledom in napredovanjem. V II.2 poudari, da se tematska hiša pri »dvanajstem obratu« spremeni glede na osebo, o kateri se sprašuje; ugled zato ni en sam univerzalen izid ali planetarna oznaka.

**Ptolemaj — čast kot zunanja okoliščina:** *Tetrabiblos* IV.1–3 loči materialno bogastvo od časti oziroma ranga; presojo časti poveže s svetili in planeti, ki ju spremljajo. Ptolemaj govori o javnem statusu v tedanji hierarhični družbi, ne o sodobnem notranjem občutku lastne vrednosti.

**Lilly — tri natalna vprašanja:** *Christian Astrology* III.144 obravnava, ali je javno priznanje oziroma položaj sploh verjeten; III.146 sprašuje, kakšne vrste je napredovanje in iz katerih okoliščin ali dejavnosti izhaja; III.147 posebej obravnava, ali se čast/položaj ohrani. Lilly izrecno opozori, da en sam aforizem ne zadošča in da se možen ugled presoja v mejah družbenega položaja in priložnosti domačina. Ta opozorila so zgodovinsko uporabna kot metodološka previdnost, ne kot današnja družbena teorija.

**Ločitev od kariere:** predhodni karierni modul 8.15 obravnava dejavnost, delo in poklicne označevalce; tukaj gre za javno prepoznavnost, priznanje, odgovornost ali vpliv, ki se lahko pojavijo skozi poklic, skrb, skupnost, umetnost ali druge vloge. Poklicni uspeh ni samodejno enak slavi ali statusu.

**Blinkita 13 — predlog:** razločimo (1) javno vidnost/prepoznavnost, (2) priznanje in ugled, (3) odgovornost/avtoriteto ter (4) trajnost javne vloge. To je sodobna interpretativna struktura. Ne vrednotimo človekove vrednosti po statusu, bogastvu ali slavi; preslikava v 13 hiš ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.2, https://zodiac.stream/library/valens/151-2-on-the-twelve-turning-for-the-topic-of-action-and-inaction/ ; Ptolemaj, *Tetrabiblos* IV.1–3, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4A%2A.html ; Lilly, *Christian Astrology* III.144, https://zodiac.stream/library/lilly/148-whether-the-native-shall-have-dignity-or-preferments-or-none-at-all/ ; III.146, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-146/ ; III.147, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-147/ .



### 8.31 Vsakodnevne obveznosti, služenje in delovni pogoji

**Valens — 6. mesto:** *Anthology* IV.12 ga poveže s služabniki, poškodbami, sovraštvom, trpljenjem in boleznijo. V seznamu ni sodobnega sklopa »dnevna rutina, navade, produktivnost«. II.2 prav tako poudari, da se pomen mesta spreminja pri izpeljanem štetju od drugih oseb.

**Lilly — 6. hiša:** *Christian Astrology* I.7 našteje služabnike, dnevne delavce, najemnike/kmete in pastirje, manjšo živino ter bolezen in njeno takratno presojo; III.130 obravnava služabnike in majhne živali v natalnem poglavju. To odraža hierarhično družbo, v kateri je delo služabnikov obravnavano z vidika gospodarja. Ne preslikamo ga nekritično v sodobno službo, sodelavce ali prekarnost.

**Ločitev od drugih modulov:** bolezen/telesna konstitucija je že obravnavana v 8.22 in ni del nove interpretacije delovne rutine. Poklic, spretnost in karierna smer so v 8.15; javni ugled je v 8.30. »Vsakodnevno delo« lahko pomeni neplačano skrb, gospodinjstvo, prostovoljstvo ali ponavljajoče se naloge, zato ga ni primerno enačiti s kariero ali služabništvom.

**Blinkita 13 — predlog:** kot novo področje lahko raziskujemo (1) vsakodnevne obveznosti in ritem, (2) skrbno delo in storitve, (3) razmerje med naporom, počitkom in vzdržnostjo ter (4) delovne pogoje in neenakost moči. To niso potrjeni tradicionalni pomeni, ampak sodobna interpretativna zasnova. Ne bomo predpisovali »pravilne produktivnosti« ali vrednotili človeka po tem, koliko služi drugim. Zdravstvene diagnoze in napovedi ostanejo izključene. Preslikava v 13 hiš ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://zodiac.stream/library/lilly/8-of-the-twelve-houses-their-nature-and-signification/ ; III.130, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-130/ .



### 8.32 Dolgovi, skupno premoženje, dediščina in izguba

**Valens — 8. mesto:** *Anthology* IV.12 našteje smrt, korist od umrlih, sojenje/preizkušnjo in bolezen. V II.20 posebej obravnava 11. mesto od Lotu Sreče kot pridobitev in premoženje, pri čemer navaja tudi dediščino in darove. To sta različni analitični plasti; ne gre za eno samo splošno »osmo hišo denarja«.

**Lilly — zapuščina in pravni prenosi:** *Christian Astrology* I.7 opisuje 8. hišo kot posest umrlih, oporoke, volila, dediščino in doto; dodaja smrt, strah in tesnobo. V III.115 osmo hišo uvrsti med možne vire bogastva oziroma izgube (npr. nepričakovano dediščino), poleg drugih hišnih virov. Horarne odločitve o dolgu ali dediščini zahtevajo konkretno vprašanje in ne pomenijo, da natalna 8. hiša napove dogodek.

**Ločitev od osebnih financ:** 2. hiša/loti, obravnavani v finančnih modulih 8.10–8.12, se nanašajo na lastne vire, zaslužek ali dolgove po posameznih zgodovinskih formulah. Dediščina, dote, sredstva umrlih in druga sredstva, ki pripadajo drugim ali se prenesejo, so drug sklop. Sodoben »skupni denar para« je dodatna analogija, ki zahteva samostojno utemeljitev; ne smemo ga samodejno izenačiti z dediščino ali smrtjo.

**Blinkita 13 — predlog in meja:** za refleksivno, nemedicinsko področje lahko ločimo (1) obveznosti in dolgove, (2) skupne finance/pravne finančne dogovore, (3) dediščino in prenos premoženja ter (4) izgubo, žalovanje in spremembo po zaključku. Četrta točka je sodobna podporna tema, ne astrološka napoved. Smrt, način ali čas smrti, samopoškodovanje in nevarnost ne bodo napovedovani iz karte. Loti dolga ostanejo v svojih virih in formulah; ne pripišemo jih avtomatično 8. hiši. Preslikava v 13 hiš ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; II.20, https://pdfcoffee.com/valens-anthologies-annotated-pdf-free.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; III.115, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-115/ .


### 8.33 Ascendent, utelešena prisotnost in osebno delovanje

**Zgodovinsko:** Valens v opisu prvega mesta (Horoskopos) poveže Ascendent z življenjem, telesom in krmilom oziroma usmerjanjem življenja. Ptolemaj pri presoji telesne konstitucije obravnava Ascendent skupaj z Luno in njunima vladarjema; to je del njegovega zgodovinskega sistema, ne sodobna klinična metoda. Lilly v *Christian Astrology* I.7 prvi hiši pripiše življenje in telo, v horarni praksi pa vladarja Ascendenta uporablja tudi kot označevalca spraševalca. Natalne, horarne in telesno-konstitucijske rabe zato beležimo ločeno.

**Predlog področja Blinkita:** osebna navzočnost, začetek samostojnega delovanja, način vstopanja v okoliščine in utelešena izkušnja. Beseda »identiteta« je lahko sodobna razlagalna bližnjica, vendar je ne predstavljamo kot dobesedni starodavni pomen. Hiša je življenjsko področje; znamenje oziroma ekliptični sektor na njenem začetku je ločen opisni sloj. Ascendent ni isto kot njegovo znamenje, vladar ali prva hiša kot celota.

Telesne navedbe so zgodovinska pričevanja, ne zdravstvena diagnoza, napoved zdravja ali nadomestilo za strokovno obravnavo. Zdravstvene tradicije ostanejo v ločenem modulu 8.22. Osebni pomen področja je treba še preveriti v primerjalnih profilih; preslikava v dokončni sistem 13 hiš ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* III.1–3, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3A%2A.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ .

### 8.34 Lastna sredstva, preživljanje in pridobivanje

**Zgodovinsko:** Valens v *Anthology* IV.12 drugo mesto označi kot preživljanje oziroma način življenja, dajanje in prejemanje, izmenjavo ter korist od pokojnih in oporoko. Različni pomeni se prekrivajo, vendar niso vsi sopomenke za dohodek. V helenističnem kontekstu druga hiša ni kotna; Valensovo prvo mesto je Ascendent, drugo pa naslednje mesto od njega. Lilly v *Christian Astrology* I.7 drugo hišo uporablja za premoženje oziroma stanje spraševalca, bogastvo ali revščino, premičnine, posojen denar, dobiček in izgubo. Ptolemaj *Tetrabiblos* IV.2 materialno pridobivanje presoja predvsem prek Lota Fortune, njegovega vladarja ter planetarnih pričevanj; zato ga ne smemo skrčiti na Lillyjevo hišno vprašanje.

**Delovna razmejitev Blinkita:** to področje zajema osebne vire za preživljanje, lastna sredstva, pridobivanje in razpolaganje z lastnino. Plačano delo in delovni pogoji so v modulu 8.31; dolgovi, skupna sredstva, dediščina in izguba v 8.32. Valensova oporoka oziroma korist od pokojnih sta zgodovinska pomena, ki ju ne enačimo avtomatično z vso dediščino. Loti premoženja in drugi izračunani loti ostanejo ločeni od hišnega področja ter ohranijo svoje vire in formule.

To je primerjalni opis zgodovinskih sistemov, ne finančno svetovanje ali obljuba bogastva. Pomen drugega življenjskega področja v Blinkitinih 13 hišah in njegova neenakomerna geometrija sta še odprta; ne določamo ga z vnaprejšnjo preslikavo stare druge hiše.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* IV.2, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4a%2A.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ .

### 8.35 Bližnje okolje, sorojenci, sporočila in krajša potovanja

**Zgodovinsko:** Valens v *Anthology* IV.12 tretje mesto poveže s sorojenci, življenjem v tujini, oblastjo, prijatelji, sorodniki in drugimi temami. Seznam ni enoten sodobni »psihološki profil«. Lilly v *Christian Astrology* I.7 tretji hiši pripiše brate in sestre, sorodnike, sosede, krajša oziroma notranja potovanja, pisma, govorice, glasnike in poročila. V *Christian Astrology* II nato obravnava konkretna horarna vprašanja o teh temah; to je vprašanje-karta, mitte natalna obljuba o dogodkih. Lillyjeva »krajša pot« je razmejena v razmerju do daljših potovanj njegovega časa, ne po sodobnem univerzalnem številu kilometrov.

**Delovna sinteza Blinkita:** bližnje okolje in vsakodnevna izmenjava informacij; sorojenci in bližnje sorodstvo; sosedje; kratke poti in lokalno gibanje. Sorojenci so že podrobneje obravnavani v 8.19, komunikacija in pisanje v 8.26, zato ta modul beleži zgodovinsko združevanje tem in njuna presečišča, ne podvaja njunih razlag. Daljša potovanja, tuje dežele, višje učenje, religija in divinacija sodijo v ločene profile.

Pomeni tretjega mesta niso samodejno pomen treh hiš Blinkita. Ne prenašamo Lillyjevih horarnih sodb v natalno razlago in ne obravnavamo govoric ali znamenj kot dokazov o dejstvih. Preslikava v 13 področij ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Lilly, *Christian Astrology* II, vprašanja tretje hiše, https://www.skyscript.co.uk/pdf/ca1.pdf#page=110 .

### 8.36 Starši, dom, korenine in zasebno okolje

**Zgodovinsko:** Valens v *Anthology* IV.12 četrto mesto poveže z ugledom, otroki, lastno ženo in starejšimi, delovanjem, mestom, hišo, posestjo, prebivališči ter spremembami kraja; njegov seznam vključuje tudi nevarnosti, smrt in zaprtje. Te zadnje teme beležimo kot del zgodovinskega besedila, ne kot priporočilo za napovedovanje smrti ali nasilja. Lilly v *Christian Astrology* I.7 četrto hišo poveže s starši, zemljišči in nepremičninami ter z izidom oziroma koncem vprašane zadeve; II. knjiga vsebuje konkretne horarne sodbe o zemljiščih in hišah. Ptolemaj v *Tetrabiblos* III.4 starše obravnava v ločenem poglavju in uporablja planetarna označevalca (Sonce in Saturn za očeta, Luno in Venero za mater); njegove razlage ne smemo poenostaviti v trditev, da je pri njem ves starševski pomen četrta hiša.

**Delovna sinteza Blinkita:** družinski izvor in starši; dom, prebivališče, zasebno okolje ter občutek korenin; zemlja in nepremičnine kot materialni vidik bivanja. Tema doma se navezuje na 8.29, družinski loti na 8.8. Ta modul razlikuje družinsko razmerje od fizičnega kraja in lastnine; ne določa, da mora posamezna tema soditi v eno samo hišo.

Starodavne razlage odsevajo svoje družbene ureditve in pogosto predpostavljajo določene spolne, zakonske ter lastninske vloge. Ohranimo jih kot zgodovinske vire, ne kot nevtralne univerzalne resnice. Smrt, zaprtje, nasilje ali izguba se ne napovedujejo iz karte. Preslikava v trinajst življenjskih področij ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* III.4, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3A%2A.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ .

### 8.37 Otroci, užitek, ustvarjalnost in dobrohotno dajanje

**Zgodovinsko:** Valens v *Anthology* IV.12 peto mesto opiše kot mesto otrok, prijateljstva, povezovanja ter dokončanja dobrega dejanja ali dobrotnosti. Lilly v *Christian Astrology* I.7 peto hišo poveže z otroki in nosečnostjo v okviru horarnih vprašanj, pa tudi z užitkom, veseljem in zabavo. Ptolemaj v *Tetrabiblos* III.6 obravnava rojstvo otrok kot ločeno natalno temo in uporablja takratne metode presoje rodnosti; te metode so zgodovinsko pomembne, ne pa medicinsko veljavne.

**Primerjalna razmejitev:** otroci in starševstvo so podrobneje obravnavani v 8.25; ustvarjalnost, užitek in prosti čas v 8.27. Peti modul beleži skupno zgodovinsko vozlišče teh tem in Valensovo dodatno povezavo z dobrotnostjo ter sodelovanjem. Sodobna »ustvarjalnost« je razlagalna kategorija, ki se ne sme pripisati vsakemu viru kot izrecen pomen. Horarna vprašanja o spočetju ali otrocih niso natalne napovedi in jih ne uporabljamo za plodnost, nosečnost ali zdravstveni izid.

Preslikava starega petega mesta v eno od 13 življenjskih področij Blinkita ostaja odprta. Otroci, užitek in ustvarjalno izražanje so lahko povezane teme, vendar niso nujno isti življenjski dogodek ali eno samo področje.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Ptolemy, *Tetrabiblos* III.6, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3A%2A.html .

### 8.38 Služba, vsakodnevna opravila in bolezen v šestem mestu

**Zgodovinsko:** Valens v *Anthology* IV.12 šesto mesto poveže s služabniki, poškodbami, sovražnostjo, trpljenjem in boleznijo; ohranjen odlomek ima v tem seznamu vrzel, zato ga ne dopolnjujemo ugibanjem. Lilly v *Christian Astrology* I.7 združuje služabnike, dninarje in druge delavce, živali za gospodarstvo ter bolezen in njene takratne razlage. Ptolemaj v *Tetrabiblos* III.12 razpravlja o telesnih boleznih in poškodbah kot natalni temi, vendar ne istovetni hišnemu seznamu šeste hiše.

**Delovna sinteza Blinkita:** vsakodnevne naloge, služenje in podporno delo; praktična vzdrževalna opravila; obremenitev in skrb za dobrobit kot sodobna ne-diagnostična tema. Zgodovinska raba besede »služabnik« odraža razmerja gospodarja, delavca in lastništva iz svojega časa ter se ne prenese kot moralna kategorija na sodobnega uporabnika. Splošni delovni pogoji so v 8.31, zgodovinska telesna konstitucija in bolezen v 8.22; ta zapis kaže, da so se teme v nekaterih virih znašle skupaj, ne da so identične.

Zgodovinske astrološke metode ne uporabljamo za diagnozo, določanje vzroka ali trajanja bolezni, izbiro zdravljenja ali napoved zdravstvenega izida. Bolezen in delo nista ena sama življenjska tema, njuna preslikava v Blinkitinih 13 hiš pa ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Ptolemy, *Tetrabiblos* III.12, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3C%2A.html .

### 8.39 Partnerstva, zveze in odnos ena na ena

**Zgodovinsko:** Valens v *Anthology* IV.12 sedmo mesto poimenuje Descendent in ga poveže z zakonom, uspehom, ljubezensko zvezo z žensko, prijateljstvom in potovanjem. Lilly v *Christian Astrology* I.7 sedmo hišo uporablja za zakon in ljubezenska vprašanja, pa tudi za pogodbe, odprte nasprotnike, tožbe in spore; v II. knjigi poda konkretne horarne postopke. To so različne vrste vprašanj, ne trditev, da je vsak partner nasprotnik. Ptolemaj v *Tetrabiblos* IV.5 obravnava zakonsko zvezo kot natalno temo in združljivost/odnos s tedanjimi planetarnimi in družbenimi predpostavkami; vloga Lune in Sonca je pri njem spolno asimetrična.

**Delovna sinteza Blinkita:** vzajemna zveza, zaveza in sodelovanje ena na ena; dogovor, pogodba ali pravni spor pa sta sorodni, vendar ločeni obliki odnosa. Partnerstvo in zakon sta podrobneje obravnavana v 8.24, nasprotniki in meje v 8.21. Sedmo mesto je uporabno primerjalno vozlišče teh tem, ne razlog za njihovo zlitje ali za domnevo, da karta razkriva nevarnost, nasilje ali značaj druge osebe.

Stare natalne in horarne metode vodimo ločeno. Zgodovinske spolne in zakonske norme označimo kot kontekst vira, ne kot pravila Blinkita. Dokončna razmejitev in preslikava v 13 hiš ostajata odprti.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* IV.5, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ .

### 8.40 Zapuščine, skupna sredstva in zgodovinska smrtna tematika

**Zgodovinsko:** Valens v *Anthology* IV.12 osmo mesto poveže s smrtjo, koristjo od pokojnih, sojenjem in boleznijo; v nadaljevanju istega poglavja obravnava dediščino skozi svoje časovne postopke. Lilly v *Christian Astrology* I.7 osmo hišo poveže s premoženjem pokojnih, oporokami, zapuščinami, doto in smrtjo; horarna vprašanja v II. knjigi vključujejo tudi strah in vprašanja o smrti. Ptolemaj razpravlja o pridobivanju in izgubljanju premoženja v *Tetrabiblos* IV.1–2, kakovost smrti pa obravnava ločeno v IV.9. Zato osmega mesta ne smemo obravnavati kot univerzalni edini kazalec smrti ali kot sopomenko za vse skupne finance.

**Delovna sinteza Blinkita:** premoženje in obveznosti, ki prehajajo med osebami ali po smrti; zapuščine in razdelitev skupnih sredstev; pravne in čustvene posledice skupnih finančnih vezi. Lastni viri in pridobivanje so v 8.34; dolgovi, skupno premoženje, dediščina ter izguba so popisani v 8.32. Ta modul pojasni, zakaj so se določene teme v starih hišnih katalogih prekrivale; ne dodaja nove napovedne tehnike.

**Meja Blinkite:** ne napovedujemo smrti, časa ali načina smrti, samopoškodovanja, nasilja ali življenjske dobe. Lillyjeve in Ptolemajeve zgodovinske tehnike umrljivosti hranimo samo v enciklopedičnem kontekstu in jih ne pretvorimo v uporabniške rezultate. Preslikava v 13 življenjskih področij ostaja odprta; finančni sklopi in zgodovinska smrtna tematika ostanejo ločeni.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* IV.1–2 and IV.9, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4C%2A.html ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ .

### 8.41 Dolga potovanja, učenje in širši duhovni svet

**Zgodovinsko:** Valens v *Anthology* IV.12 deveto mesto poveže s potovanjem v tujino, koristmi od tujcev, božanskim in kraljevskim pokroviteljstvom, astronomijo, oraklji, vedeževanjem ter skritimi oziroma mističnimi zadevami. V IV.15 posebej primerja tretje in deveto mesto pri potovanju. Lilly v *Christian Astrology* I.7 deveto hišo poveže z dolgimi potovanji čez morje, duhovščino, tujimi deželami, sanjami in videnji, knjigami, učenjem ter cerkvenimi službami. Ptolemaj v *Tetrabiblos* IV.8 ločeno obravnava potovanja v tujino; ne uporablja samo hišnega kataloga.

**Delovna sinteza Blinkita:** daljše poti in bivanje zunaj domačega okolja; formalno ali poglobljeno učenje; srečevanje z drugačnimi kulturnimi in verskimi pogledi; iskanje smisla in sistematično raziskovanje neznanega. To so sodobne združitvene oznake: ne pomenijo, da vsak vir vse našteto pripisuje devetemu mestu na enak način. Kratke poti in bližnje okolje so v 8.35; sanje v 8.28; religija in duhovna praksa v 8.23. Valensove astrologija, oraklji in vedeževanje so zgodovinske dejavnosti, ne potrditev njihove znanstvene veljavnosti.

Potovanj ne napovedujemo kot gotovega izida, niti jih ne povezujemo z nevarnostjo brez neodvisnih dejstev. Preslikava v trinajst področij ostaja odprta; dolgo potovanje, izobraževanje in duhovno iskanje lahko ostanejo ločena življenjska področja.

Viri: Valens, *Anthology* IV.12 in IV.15, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Ptolemy, *Tetrabiblos* IV.8, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4C%2A.html .

### 8.42 Delovanje, poklic in javni položaj

**Zgodovinsko:** Valens v *Anthology* IV.12 deseto mesto poveže z delovanjem, ugledom, napredovanjem, spremembo in inovacijo. Lilly v *Christian Astrology* I.7 desetemu mestu pripiše čast, dostojanstvo, urad, oblast in poklic oziroma obrt; v natalni III. knjigi obravnava poklic in ugled, v horarni II. knjigi pa vprašanja o službi, uradu ali napredovanju. Ptolemaj v *Tetrabiblos* IV.4 posebej obravnava kakovost delovanja oziroma zaposlitve ter uporablja več označevalcev; njegovega poglavja ne enačimo z enim samim hišnim pomenom.

**Delovna sinteza Blinkita:** usmerjeno delovanje in prispevek v svetu; poklicna ali ustvarjalna pot; javna odgovornost, vidnost in vpliv; priznanje, ugled ali sprememba družbenega položaja. Ugled in javno priznanje sta podrobneje obravnavana v 8.30, delovni pogoji in vsakodnevne obveznosti v 8.31. Ta modul poveže pojme, ki jih stare tradicije pogosto združujejo, vendar niso sopomenke: zaposlitev ni nujno poklicna identiteta, javna prepoznavnost ni nujno čast, delovanje pa ni nujno plačano delo.

Stare razlage »časti«, »dostojanstva« in »napredovanja« odsevajo hierarhične družbe, državno službo, razredne položaje in spolne omejitve svojega časa. Teh meril ne prenašamo kot univerzalnih lestvic vrednosti ljudi. Natalne razlage ločimo od horarnega vprašanja, ali bo določena služba ali položaj dosežen. Pomen desetega mesta v trinajstih življenjskih področjih Blinkita ostaja odprt.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* IV.4, https://sacred-texts.com/book/ptolemy-s-tetrabiblos/chapter-iv-the-quality-of-employment ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Lilly, natalni poklic in ugled, III.184, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-3-chapter-184/ .

### 8.43 Prijatelji, podpora in upanja v enajstem mestu

**Zgodovinsko:** Valens v *Anthology* IV.12 enajsto mesto poimenuje s prijatelji, upanji, darovi, otroki, telesi oziroma sužnji in osvobojenci. Seznam združuje različne družbene teme; ne dokazuje, da so otroci ali darovi v vseh tradicijah izključno teme enajstega mesta. Lilly v *Christian Astrology* I.7 našteje prijateljstvo, upanje, zaupanje, zvestobo ali nezvestobo prijateljev ter pohvalo ali grajo; za kralje doda ljubljence, svetovalce, zaveznike in zaklad, v vojnem kontekstu strelivo in vojake, v primeru Londona pa mestni svet. To so njegovi konkretni politični in družbeni konteksti, ne neposredni ekvivalenti današnjim spletnim skupnostim ali vsakemu uporabnikovemu omrežju.

Ptolemaj uporablja pojem Dobrega dajmona za enajsto mesto, vendar ga ne poenostavi v splošen seznam »prijateljev in želja«. V *Tetrabiblos* IV.6 v postopku o otrocih upošteva planete na vrhu neba in v njegovem naslednjem mestu, Dobrem dajmonu; v IV.7 pri prijateljstvu in sovraštvu primerja pomembne točke dveh rojstnih kart in opisuje različne vezi, ki nastanejo po izbiri, potrebi ali užitku oziroma bolečini. Zato Ptolemajevo metodo vodimo ločeno od Lillyjevega hišnega kataloga.

**Delovna sinteza Blinkita:** prijateljstvo in zavezništvo; podpora, ki se izmenjuje med osebami; upanja in pričakovanja, ki se lahko uresničujejo skozi sodelovanje; dar ali korist, ki jo oseba prejme od drugih. To so sorodne, a različne teme: želja ni obljuba izida, dar ni trajno premoženje, prijateljstvo pa ni samodejno jamstvo varnosti ali zvestobe. Otroci ostanejo ločeno obravnavani; Valensova vključitev otrok v enajsti seznam se zabeleži kot zgodovinsko prekrivanje, ne kot Blinkitino dokončno pravilo.

Sodobne skupine, združenja in spletna omrežja so možna raziskovalna razširitev pojma zavezništva, ne pa pomen, ki bi ga smeli pripisati Valensu, Ptolemaju ali Lillyju brez dodatnega vira. Ne napovedujemo, kdo bo zanesljiv prijatelj, ali se bo želja zagotovo izpolnila, niti ne sklepamo iz karte o prikritih sovražnikih. Preslikava enajstega mesta v eno od trinajstih življenjskih področij Blinkite ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* IV.6–7, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; Lilly, *Christian Astrology* I.7 and II.87, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ and https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-2-chapter-87/ .

### 8.44 Omejitve, izključitev in prikrito breme v dvanajstem mestu

**Zgodovinsko:** Valens v *Anthology* IV.12 dvanajsto mesto poveže s tujino, sovražnostjo, sužnji, poškodbami, nevarnostmi, sodišči, trpljenjem, smrtjo in boleznijo. Več teh tem se pojavi tudi drugje v njegovem seznamu: sovražnost je pri njem tudi tema šestega mesta, bolezen in smrt pa se pojavita še v osmem. Lilly v *Christian Astrology* I.7 našteje zasebne sovražnike, čarovništvo, veliko živino, žalost, stisko, zapor, stisko oziroma prizadetost in samouničevanje; doda ljudi, ki naj bi skrivaj spodkopavali druge ali jih na skrivaj ovadili. V II. knjigi ta razpon razdeli na konkretna horarna vprašanja o zaporu, živini in neimenovanih zasebnih sovražnikih. »Čarovništvo« je Lillyjeva zgodovinska kategorija vprašanj, ne dokaz, da tak pojav obstaja; »velika živina« odraža tedanjo gospodarsko rabo.

Ptolemaj dvanajsto mesto imenuje hiša Zlega dajmona, vendar ga v *Tetrabiblos* ne uporabi kot preprost dokaz skrivnega sovražnika. V III.10 ga v svoji posebni tehniki za določanje prorogatornih mest izloči, ker je mesto pred Ascendentom po njegovem geometrijskem in kozmološkem okviru skrito, padajoče in nepovezano z Ascendentom. V IV.7 pojem Zlega dajmona vključi v obravnavo sužnjev in njihovega odnosa z gospodarji. To so zgodovinski tehnični konteksti, ne sodobna diagnoza ali univerzalna razlaga dvanajste hiše.

**Delovna sinteza Blinkita:** omejitve, ki osebi zmanjšujejo možnost svobodnega delovanja; osamitev ali izrinjenost; nevidno oziroma posredno breme in položaji, v katerih je težko dobiti podporo ali vplivati na dogajanje. Zasebni spori in skrite ovire so možna vprašanja za previden opis okoliščin, ne podlaga za sklep, da ima uporabnik sovražnike ali da mu nekdo škoduje. Povezava s stisko ali boleznijo ostane samo zgodovinski zapis; karta ne diagnosticira, ne pojasnjuje vzroka trpljenja in ne napoveduje zapora, nasilja, smrti ali bolezni.

Stare omembe suženjstva, služenja, izgnanstva, živine in ovaduhov dokumentirajo družbeni svet virov. Ne prenašamo jih v Blinkitino razlago kot vrednostno sodbo o človeku. Morebitna sodobna povezava z institucionalnimi ovirami, osamitvijo ali nevidnim delom je nova interpretativna razširitev in mora biti tako označena. Dvanajsto mesto ne pomeni samodejno nezavednega, duhovnosti ali »skritega jaza«; za te novejše pomenske plasti bi potrebovali ločene vire. Preslikava v trinajst življenjskih področij Blinkite ostaja odprta.

Viri: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Ptolemy, *Tetrabiblos* III.10 and IV.7, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3B%2A.html and https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; Lilly, *Christian Astrology* I.7 and II.89, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ and https://zodiac.stream/library/lilly/92-of-secret-enemies-not-named/ .

### 8.45 Prvi prečni zemljevid: 12 zgodovinskih mest in 13 življenjskih področij Blinkite

Ta modul primerja zgodovinske hišne teme z obstoječim delovnim katalogom 13 življenjskih področij v aplikaciji. Zaporedje 1–12 ohranja prepoznavne teme iz hišnih katalogov, vendar noben vir ne pripisuje vsake spodnje sodobne oznake isti hiši ali z enako težo. Trinajsto področje je izrecna novost Blinkite, ne »izgubljena starodavna hiša«. Zodiakalno ozvezdje in življenjsko področje ostaneta dva ločena sloja.

| Št. področja | Delovna tema Blinkite | Zgodovinsko sidro in uredniška meja |
|---:|---|---|
| 1 | Jaz, telo in osebna smer | Ascendent: življenje, telo, dih in oseba, ki sprašuje ali je rojena. Telesne diagnoze in usoda niso del sodobnega opisa. |
| 2 | Lastna sredstva in preživljanje | Premoženje, denar, prihodki, dobiček in izguba. Ločiti od skupnega premoženja, dediščine in državne blagajne. |
| 3 | Bližnje okolje in izmenjava | Sorojenci, sorodniki, sosedje, sporočila in krajša potovanja. Učenje tu pomeni vsakodnevno izmenjavo; višje učenje in dolge poti sodijo v 9. področje. |
| 4 | Dom, korenine in zasebno okolje | Dom, zemljišče, bivališče, starši in izvor; v nekaterih virih tudi konec ali izid zadeve. Nepremičnina ni isto kot osebna premična sredstva. |
| 5 | Otroci, ustvarjalnost in veselje | Otroci in nosečnost ter užitek, igre, zabave in ustvarjalni izraz. Ustvarjalni projekti so sodobna razširitev; Valensova vključitev otrok tudi v 11. mesto se beleži kot virsko prekrivanje. |
| 6 | Vsakodnevno delo, služenje in dobrobit | Dnevni delavci, opravila, služenje, živali in bolezen oziroma poškodbe v starih virih. Karta ne diagnosticira bolezni ali zdravljenja. |
| 7 | Partnerstva, dogovori in odprti spori | Zakon ali odnos ena na ena, pogodbe, tožbe in javno prepoznani nasprotniki. Odnos in spor sta ločeni vprašanji, ne ena lastnost osebe. |
| 8 | Skupna sredstva, zapuščine in vezi zaupanja | Zapuščine, oporoke, premoženje pokojnih in druga sredstva, vezana na drugo osebo. Intimnost, ranljivost in »preobrazba vezi« so sodobne razširitve, ne enotno potrjen starodavni hišni seznam. Smrtne tehnike ostanejo zgolj zgodovinski zapis in se ne uporabljajo za napovedi. |
| 9 | Dolge poti, učenje in svetovni nazor | Potovanja v tujino, višje oziroma poglobljeno učenje, knjige, religija, sanje in tuje dežele se pojavljajo v različnih kombinacijah. Vedeževanje in astrologija sta zgodovinsko navedeni dejavnosti, ne dokaz njune znanstvene veljavnosti. |
| 10 | Poklic, delovanje in javna vloga | Poklic, dejavno delo, urad, ugled, čast in javni položaj. Dnevna opravila ostanejo v 6. področju; vrednost človeka ni odvisna od dosežkov ali statusa. |
| 11 | Prijatelji, podpora in upanja | Prijateljstvo, zaupanje, zavezniki, upanje ter darovi oziroma pomoč. Organizirane skupine in spletne skupnosti so sodobna razširitev; »prihodnost« ni napoved zagotovljenega izida. |
| 12 | Omejitve, osamitev in prikrito breme | Zgodovinski katalogi omenjajo izgnanstvo, zapor, stisko, ovire in zasebne sovražnike. »Umik, počitek in dokončanje« iz trenutnega opisa aplikacije niso jasno potrjeni kot skupno jedro teh virov; treba jih je označiti kot novo interpretacijo ali pretehtati naslov. Ne sklepamo, da uporabnik ima sovražnike, in ne napovedujemo zapora, bolezni ali smrti. |
| 13 | Okrevanje, povezovanje in obnova po prelomnici | Nova simbolna plast Blinkite, brez zgodovinskega ekvivalenta 13. hiše. Ophiuchus je v klasični ikonografiji povezan z Asclepijem, zdravilcem s kačo; ta mitološka vez lahko utemelji simbol okrevanja in ponovne povezanosti. Ne utemeljuje medicinske obljube, diagnoze ali napovedi zdravljenja. |

#### Pravila za razreševanje prekrivanj

- Sorojenci, sosedje, novice in kratke poti ostanejo v 3.; izbrani prijatelji, podpora, zavezniki in upi v 11.
- Otroci so primarno tema 5.; če jih Valens navede tudi pri 11., to ostane izrecna posebnost njegovega kataloga, ne podvojena avtomatska razlaga.
- Kratke oziroma bližnje poti sodijo v 3.; dolge poti, tujina in poglobljeno učenje v 9.
- Vsakodnevno delo in služenje sodita v 6.; poklicna usmeritev, javno delovanje in položaj v 10. Zgodovinsko prisilno delo pri 12. ni isto kot sodobna zaposlitev.
- Osebni denar in premično premoženje sodita v 2.; skupni viri, dolgovi in zapuščine v 8. Lillyjeve kraljeve blagajne in vojaške zaloge pri 11. so politični kontekst, ne osebni proračun vsakega človeka.
- Odprti spor ali nasprotna stranka sodita v 7.; »zasebni sovražnik« je staro horarno vprašanje pri 12., ne sklep iz natalne karte o dejanskem človeku.
- Bolezen se pojavi v več zgodovinskih mestih, zlasti 6., 8. in 12.; to prekrivanje ne postane večkratna zdravstvena napoved. Smrtne teme v 8. in 12. ostanejo brez napovedne rabe.

Ta zemljevid je **delovna uredniška sinteza**, ne dokaz, da je vsaka sodobna oznaka starodavna ali da jo je mogoče astronomsko potrditi. Trinajsto področje je v tem osnutku določeno kot simbolna obnova in povezovanje po prelomnici; njegova mitološka utemeljitev in meje so zapisane v 8.46. Računska pravila za hiše ostajajo tista iz razdelka C: 13 neenakih ozvezdnih hiš, natalno zaporedje se začne v ascendentalnem ozvezdju, stalni izvorni vrstni red od Strelca pa ostane prikazan ločeno.

Viri za primerjavo: Valens, *Anthology* IV.12, https://zodiac.stream/library/valens/94-12-on-the-names-of-the-12-places-and-on-the-twelve-turning/ ; Lilly, *Christian Astrology* I.7, https://theemeraldtablet.com/books/lilly-christian-astrology-1647/book-1-chapter-7/ ; Ptolemy, *Tetrabiblos* III.10 and IV.6–7, https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/3B%2A.html and https://penelope.uchicago.edu/Thayer/E/Roman/Texts/Ptolemy/Tetrabiblos/4B%2A.html ; NASA Chandra X-ray Observatory, “Constellation Ophiuchus”, https://chandra.si.edu/photo/constellations/ophiuchus.html .


### 8.46 Trinajsto področje: Ophiuchus, Asklepij in simbol obnove

**Astronomsko in ikonografsko izhodišče:** Ophiuchus je ozvezdje Kačenosec, upodobljeno kot oseba, ki drži oziroma obvladuje kačo. Arat v *Pojavih* opisuje Kačenosca in Kačo kot sosednji, prepleteni figuri; ta opis sam po sebi Kačenca ne poimenuje za Asklepija in ne določa astrološkega pomena. [Arat, *Phaenomena*, odlomek o Kačenoscu in Kači](https://ftp.theoi.com/Text/AratusPhaenomena.html).

**Zgodovinski mitološki vir:** Psevdo-Higin v *Astronomica* II.14 navaja več različic identitete in izvora Kačenca. Ena od njih pravi, da so ga mnogi astronomi razumeli kot Asklepija, sina Apolona in zdravilca; pripoved vključuje kačo in zelišče ter oživitev Glavka. To je ena antična identifikacija, ne edina nesporna razlaga ozvezdja. [Pseudo-Hyginus, *Astronomica* II.14](https://readancienttexts.com/hyginus/de_astronomia_libri_qvattuor/2). Ovid v *Fasti* VI.733–762 pripoveduje sorodno zgodbo o Asklepiju in Hipolitu ter oživljanju; odlomek podpira mitološki motiv zdravljenja oziroma vrnitve v življenje, vendar ga ne uporabljamo kot dokaz za astrološko hišo. [Ovid, *Fasti* VI](https://www.greekmythology.com/sources/ovid/fasti/6-late-june-asclepius-and-hippolytus).

**Novo pravilo Blinkite — simbolna raven:** trinajsto življenjsko področje se imenuje **Obnova in povezovanje po prelomnici**. Opisuje simbolni proces, v katerem oseba po spremembi, izgubi ali razpadu starega načina življenja ponovno poveže izkušnje, znanje, odnose in izbrane vire ter oblikuje naslednji korak. Ophiuchus–Asklepij je mitološki navdih za motiv spretnega ravnanja s kačo in obnovitvenega znanja; kača je tu podoba preobrazbe v mitu, ne dokaz naravne ali nadnaravne sposobnosti.

To področje je uredniška zasnova Blinkite in **ni** zgodovinska trinajsta hiša, tradicionalni pomen celotnega ozvezdja, astronomsko izmerjena psihološka lastnost ali zagotovljena napoved. Ne določa, da bo nekdo okreval, se pobotal, premagal stisko ali dosegel določen izid. Besedi »obnova« in »zdravljenje« sta lahko samo metaforični; izračun ne diagnosticira bolezni, ne izbira zdravljenja in ne obljublja zdravstvenega učinka.

**Kaj iz mita ne izpeljujemo:** mitološka povezava sama ne določi Kirona kot vladarja, elementov vode–ognja–etra, trojnosti, dostojanstev, hišnega vrha, časovnega pravila ali številčnega koeficienta. Kiron ostaja ločeno dogovorjeni simbolni vladar po razdelku 4. Vsako dodatno pravilo mora imeti svojo utemeljitev, označbo »novo pravilo Blinkite« in ločeno preverjanje. Astronomski izračun položaja Ophiuchusa je ločen od mitološke oziroma interpretativne plasti.

**Uredniško pravilo za aplikacijo:** pri prikazu trinajstega področja naj bo jasno označeno »simbolna plast Blinkite«. Besedilo naj govori o možnem procesu povezovanja in ponovne orientacije, ne o usodi ali zdravstvenem rezultatu. Če uporabniški prikaz omenja Asklepija, naj pove, da gre za eno od antičnih identifikacij ozvezdja v Psevdo-Higinu.

**Viri za enciklopedijo:** Arat, *Phaenomena*, https://ftp.theoi.com/Text/AratusPhaenomena.html ; Psevdo-Higin, *Astronomica* II.14, https://readancienttexts.com/hyginus/de_astronomia_libri_qvattuor/2 ; Ovid, *Fasti* VI.733–762, https://www.greekmythology.com/sources/ovid/fasti/6-late-june-asclepius-and-hippolytus .


### 8.47 Tehnični pregled obstoječega kalkulatorja in meja natančnosti

Pregled trenutne kode strani **13-zodiac.html** pokaže, da kalkulator položaje računa v brskalniku iz vgrajenih približnih orbitalnih elementov in krajših analitičnih formul. Koda pretvori čas rojstva v UT, izračuna geocentrične ekliptične dolžine ter jih z lastno približno funkcijo precesije preslika v okvir J2000, kjer jih razvrsti po tabeli sektorjev iz razdelka 1. Ascendent določa iz krajevnega časa, koordinat in lokalnega zvezdnega časa. To je obstoječa implementacija, ne Swiss Ephemeris ali neposreden izračun JPL Horizons. Koda na tej strani trenutno ne izračuna Kirona.

**Dogovor za primerjave in naslednjo različico:**

1. Astronomski vhod mora biti geocentrični ekliptični položaj z jasno zapisano epoho. Za razvrščanje po sedanji tabeli sektorjev se položaj in meje izrazita v istem okviru **J2000 ekliptika**; položaja ekliptika datuma se ne primerja neposredno z mejami J2000.
2. Rojstni lokalni čas se pretvori v UT z zgodovinsko veljavnim časovnim pasom in poletnim časom. Kraj ter koordinate se uporabijo za Ascendent; geocentrični planetarni položaji niso odvisni od krajevne dolžine.
3. Približne trenutne formule ostanejo označene kot približki, dokler jih ne primerjamo z neodvisno visoko natančno efemerido. Ne zapisujemo več, da so izhodne vrednosti »natančne« samo zato, ker se izračun ponovi.
4. Kiron je treba izračunati iz ločenega vira, ki dejansko pokriva asteroid **(2060) Chiron**. JPL Horizons lahko poda numerično integrirane položaje; če se kliče neposredno iz spletne strani, se rojstni čas oziroma datum pošlje zunanji storitvi. Ker uporabniški podatki trenutno ostajajo v brskalniku, neposrednega klica s podatki obiskovalca ne uvajamo brez ločene, izrecne odločitve.
5. Lokalni WebAssembly ovitek Swiss Ephemeris podpira Kirona, vendar je njegova odprta koda AGPL-3.0; Swiss Ephemeris ima tudi komercialno licenčno možnost. Pred vključitvijo take odvisnosti je treba določiti licenčno pot in preveriti licenco izbranega paketa ter efemeridnih datotek.

**Uredniška meja:** obstoječi izpis aplikacije je mogoče ponoviti z obstoječo kodo, vendar je to preverjanje reproduktivnosti, ne neodvisna validacija astronomske natančnosti. Prejšnji primerjalni izračun iz pogovora ni referenčni standard in se ne prepisuje v uporabnikovo knjigo ali javno dokumentacijo. Osebnih rojstnih podatkov ne shranjujemo v ta metodološki dokument.

Viri: NASA/JPL, [Approximate Positions of the Planets](https://ssd.jpl.nasa.gov/planets/approx_pos.html) in [Horizons API](https://ssd-api.jpl.nasa.gov/doc/horizons.html); [Stjarnhimlen, Planetary positions](https://www.stjarnhimlen.se/comp/ppcomp.html); Swiss Ephemeris, [programska dokumentacija in licenca](https://www.astro.com/swisseph/swephprg.pdf); [swisseph-js browser package](https://github.com/swisseph-js/swisseph/blob/main/packages/browser/README.md).
