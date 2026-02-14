# POVZETEK NALOG (NE SPREMINJAJ)

\
*****Sem vnašam stvari, ki sem jih prebral, razumel oz. imam idejo kako
jih nasloviti. Nove težave, želje in vrparšanja porism vpisujte pod
sklopa 2 in 3. Lp, Miha*****

## Manjkajoče funkcije

-   v stransko vrstico dodaj moznost prikaza seznama spomenikov, vidnih
    v trenutnem pogledu

-   ločen pogled/povezava s podrobnostmi o nekem konkretnem spomeniku 

    -   vključeval bo tudi seznam spomenikov v bližini in pomanjšan
        zemljevid - podobno kot na
        <https://www.hikuk.com/si/slovenija/goriska/obcina-tolmin/dolenja-trebusa/lokacije/spomenik-padlemu-edamirju-hvali-983527DF-4E47-544F-B8D1-6D85F64AAFE1/>

-   manjka rubrika za kataster in parcelno št.

    -   Pri GURS-u je potrebno preveriti ali dajejo na voljo dostop do
        strežnika s ploščami s številkami parcel (tako kot za
        ortofoto). 
    -   Mi smo te podatke vnašali ročno, ker včasih ni bilo čisto jasno,
        na kateri parceli je spomenik : ortofoto je namreč pokazal, da
        so ga postavili par metrov stran od odmerjene parcele. Ime
        lastnika smo izpustili. Seveda bi bile samodejne številke
        enostavnejše! 

-   nalaganje več slik hkrati, z enakimi podatki, razen morda opisa, pa
    še ta je pri slikah enega spomenika enak

-   pri prenosu oblikovanega besedila pogrešam možnost razveljavitve
    oblikovanja, klik na ikono Tx namreč ne deluje

-   Pri zahtevnem iskanju bi bilo fino, če bi se kje prikazalo tudi
    število zadetkov.

-   Ševilo spomenikov v osnovnih informacijah

-   Omogočiti iskanje tudi po številki spomenika.

## Preveri

-   Kako najdem zapise brez koordinat, tj. brez zvezdice na zemljevidu?
    Taki so bili zapisi za Moskvo, Ciudad de Mexico in Argentino (zdaj
    so že ozvezdičeni), sicer pa lahko nastanejo zaradi napake vnašalca.
    Mogoče bi bilo dobro sploh preprečiti shranjevanje zapisa brez točke
    na zemljevidu.

-   Iskalnik je našel zapis (id 5908), katerega ime je imelo 88 znakov,
    s klikom nanj se ni odprl. Ročno sem ga poiskal na zemljevidu in
    zapis normalno odprl. Ko sem ga skrajšal na 79 znakov se je odprl
    tudi v iskalniku. V Excelu je bilo ime izpisano v dveh vrsticah.
    **ALI JE DOLŽINA IMENA SPOMENIKA ***ZA ISKALNIK*** OMEJENA?**

-   Zapis o spomeniku v levem stolpcu je od danes odrezano na desnem
    robu.    To sem opazil v naslednjih primerih: 

    -   *na telefonu*, **ukrep**: telefon je potrebno postaviti v
        *\"ležeči\"* položaj;       
    -   *na računalniku*: kadar je v nizu preveč znakov *brez
        presledka*. To se rado zgodi, če vstavljamo dolgo povezavo na
        drugo internetno stran, na primer na Google Maps ali kadar
        želimo ločiti dva smiselno različna odstavka s podčrtaji, pikami
        ali kako drugače. Velja za vse rubrike v zapisu. **Ukrep**:
        skrajšaj niz znakov brez presledka. V drugih primerih še nisem
        opazil. MKER 28.9.2025.
    -   Danes pa se tekst spet lepo prikazuje v celoti. Za dolge URL-je
        rešitev, da jih vtaknemo pod kako besedo ali krajši niz kot
        hiperlink; navajanje http-jev je v vsakem primeru okorno.     V
        nekaj zapisih na tržaškem sem imel lokacijo predstavljeno
        prikazano v rubriki Lokacija in dodtop in tudi po tem popravku
        je ostal na telefonu problem. Zato sem take primere oddstranil
        povezavo na Google Maps, ki je včasih nemogoče dolga in jo je
        kar za prepovedati. Bolje je vpis GPS koordinat, s katerimi
        lahko pridemo na isto lokacijo. MKER 2.10.2025.

-   Ko kliknem na vnos novega obeležja, se zemljevid za vnos koordinat
    na začetku vnosne maske samodejno nastavi nekam na sredo Slovenije
    in je na njem težko najti želeno točko. Okno levo zgoraj \"Za
    filtriranje začni tipkati\", ki bi lahko približalo zemljevid na
    želeno mesto, ne deluje. Velika olajšava bi bila, če bi vnosna maska
    prikazovala lokacijo, ki sem si jo ogledoval pred vnašanjem.    V
    začetku me je to motilo. Motilo me je tudi, ker preko OSM nisem
    mogel pozicionirati zvezdice dovolj natančno (predvsem na
    pokopališčih). Sedaj na Google Maps poiščem lokacijo, nanjo kliknem,
    da se pojavi siva solzica in v pripadajočem okencu GPS koordinate.
    Te kopiram v rubriko Edit Coordinates na Partizanstvu in sem takoj
    na pravi lokaciji, da bolje ne bi mogel biti. Tudi na misel mi ne
    pride, da bi delal drugače. MKER 2.10.2025.

## Potrjeni hrošči

### Urejevalnik

-   v rubriki z bogatim besedilom se zvezdica za rojstvo na začetku
    vrstice samodejno spremeni v alinejsko piko
-   pri kopiranju oblikovanega besedila iz Worda v rubriko s privzetim
    oblikovanjem se linki izgubijo

### Slike

-   Nekatere slike so v predogledu obrnjene na glavo, ko jih kliknem, se
    v povečavi postavi v pravi položaj

(npr.
<https://partizanstvo.si/sl/zemljevid/?zoom=12&lat=46.50368488742511&lng=15.484886169433596&layers=&layer=partisanmemorial&id=5992>)

-   Kako ležeče slike
    (<https://partizanstvo.si/sl/zemljevid/?zoom=17&lat=-24.777179&lng=-65.440355&layers=&layer=partisanmemorial&id=9383>)
    postaviti pokonci, ne da jih drugo za drugo naložimo še enkrat v
    pravem položaju?  

    -   Jaz pokončne slike pred vnosom odprem v slikarju, zasučem za 180
        stopinj, shranim, PONOVNO zasučem za 180 stopinj in shranim.
        Taka slika stoji tudi na \"gumbu\" v pravem položaju. MKER
    -   TODO: upostevaj EXIF rotacijo pri slikah iz telefona

### **Filtriranje**

\
Na Geopediji mi je zelo všeč filtriranje.

-   Izberemo ENO rubriko za filtriranje in določimo pogoje.
-   Nato lahko dodamo pogoj INA ali ALI 
-   Izberemo NASLEDNJO (**lahko tudi isto!** Še z drugom pogojem)
    rubriko za filtriranje in določimo pogoje.

```{=html}
<!-- -->
```
-   -   Možne oblike ujemanja so;

        -   =
        -   \<\> 
        -   Vsebuje
        -   Ne vsebuje
        -   Kot
        -   Ni enako
        -   Je prazno
        -   Ni prazno

```{=html}
<!-- -->
```
-   Po potrebi dodajamo dodatne rubrike za filtriranje.

\
Na Geopediji je filtriranje povezano točno s takim nizom znakov, kot so
zapisani. To pomeni, da upošteva tudi zapis velikih in malih črk. Pri
mojem delu mi je to bilo **bolj ovira, kot pomoč**.\
\
Ali je opisano pripombo na filtriranje sploh možno vključiti na
Partizanstvo.si **brez korenitih sprememb** vsega drugega?\

## Tehnikalije

### Prikaz zemljevida

-   <https://makinacorpus.github.io/Leaflet.Spin/>

-   <https://ptma.github.io/Leaflet.Legend/examples/legend.html>

-   <https://github.com/smeijer/leaflet-geosearch> 

    -   <https://github.com/geoapify/leaflet-address-search-plugin>

-   <https://github.com/stefanocudini/leaflet-search/>

-   Zemljevid OSM v modusu slovenščina nima dvojezičnih imen krajev v
    zamejstvu, ta se pojavijo šele, če odkljukamo angleščino kot jezik
    spletišča.  \> Naj bodo imena dvojezična v vsakem primeru.

    -   IZVEDLJIVO ŠELE KO BOMO IMELI LASTNI STREYNIK S PLOSCICAMI

### Django

-   izbirno polje za id spomenika pri dodajanju zunanjih povezav

-   maska za povezovanje sistory, wikidata. 

    -   osm se lahko dobi tudi prek dobi prek wikidata, osm nima zares
        trajnih identifikatorjev!

-   preveri če lahko vse dam v en UI  z uporabo \"inlines\"

-   v urejevalni maski slik prikaži sličico

\

## Netehnične zadeve

-   prevodi, npr. pri zahtevnem iskanju *Last changes*, pri urejanju
    *Show count*s in Po *Last changed. obrazci za vnos povezav na
    objekte v zunanjih zbirkah, Show more filters*

## Dolgoročno

-   Pod okriljem občanske znanosti pri CTK-ju postavi svoj strežnik za
    deljenje in arhiviranje CC-BY-SA fotografij slovenske arhitekturne
    dediščine. Pravice fotografij so lahko drugačne od zakonskih
    omejitev glede svobode panorame. Živimo v paradoksu, ko je na voljo
    izobilje slikovnega gradiva, nič pa ni prosto.

-   Lasten strežnik za plošče z zemljevidi na ločenem VPS-ju pri ARNESu.

-   Aplikacija za nalaganje slik neposredno iz telefona.

-   Do neke mere mobilni prikaz že dela, le naslovna vrstica se malo
    nerodno razširi.

    -   Tu bi pa res vključil fanta iz Bleda. Če se prav spomnim dela na
        frontendu (ki se lahko brez opaznejših motenj na sistemu
        nadgrajuje tudi po maju). To je stvar, ki se jo lahko bolj ali
        manj elegantno naredi z nekaj CSS-ja, sam pa pri tem nisem
        najbolj močan. 

-   Naj dodam še dolgoročni načrt wikipedizacije spomenikov, tj poglavja
    o NOB pri posameznih krajih, ki jim bo izhodišče seznam obeležij v
    kraju (za začetek lahko samo to), in samostojna gesla o večjih
    spomenikih na Wikipediji. Žal brez slik kipov in avtorskih
    spomenikov. 

-   Avtomatični izvozi na OSM:

    -   preveri katera polja so primerna za izvoz; dodaj polje z
        zastavico \"primerno za izvoz/izvoženo\...\"
    -    preveri v kakšnem formatu se lahko na OSM uvozi (verjetno kar
        geojson ali kak csv)

# ŽELJE (nerazporejeno)

-   Ali bi se dalo posamezni spomenik prestaviti iz ene zbirke v drugo
    le s spremembo imena zbirke? Zdaj je treba vnesti spomenik na novo
    in ga potem v prejšnji zbirki pobrisati.

-   Ali bi bile kategorije spomenikov zaradi lažje najdljivosti lahko
    razporejene po abecedi?

-   Pogrešam opise ikonic pod kazalcem skrajno levo zgoraj (iskanje
    \...)

-   Pogrešam možnost izvoza filtriranih zadetkov zahtevnega iskanja.
    Trenutna rešitev je izvoz, filtriranje in izpisovanje v excelu.

-   1070 zapisov nima določenega statusa, verjetno smo popisovalci to
    rubriko pozabili izpolniti oziroma so iz časa, ko rubrika še ni
    obstajala. Mogoče je bil za take zapise predviden status nedoločen?
    Prosim, da se ta prazna rubrika označi s statusom 1, tj. kot
    obstoječi spomeniki.

-   V rubriki Kategorija partizanskega spomenika naj se pri ogledu
    zapisa namesto šifre pojavi ime: OF, TIGR, piloti \...

    -   Res je, kot ugotavlja Miloš, da klik na modro črto obhodnice ne
        odpre zapisa o njej. Na seznamu zbirk v modusu naprednega
        iskanja manjkajo obhodnice in hrvaški spomeniki, vendar se
        zapisi o hrvaških spomenikih normalno odpirajo, obhodnice pa še
        ne.

-   Ali bi se dalo na partizanstvo.si GPS s telefona tudi uvoziti?

-   Ali lahko za načrtovano obhodnico (za razliko od obstoječe) izberemo
    drugačno barvo linije?

-   Pri urejanju posameznega spomenika pogrešam možnost hitrega
    preklapljanja na spomenik na zemljevidu za preverbo urejanja; zdaj
    hodim po obvoznici Prikaži zemljevid \> lupa \> poišči spomenik Jaz
    delam vsaj na dveh zavihkih. Na enem vnašam, na drugem gledam kaj
    sem vnesel. Po vnosu že imam ime spomenika, ki ga kopiram in na
    drugem zavihku poiščem. Po potrebi osvežim stran. MKER

-   Nekatera obeležja so več vrst, npr. plošča + kip + infotabla.
    Trenutno lahko izberemo obeležju samo eno možnost, koristno pa bi
    bilo, da bi lahko odkljukali več vrst obeležja hkrati, tako kot
    lahko to počnemo s kategorijami obeležja.

# TEŽAVE (nerazporejeno)

-   slika spomenika se znajde pri napačnem zapisu, čeprav smo v rubriko
    vpisali številko pravega spomenika; to se zgodi, kadar pri
    vpisovanju kaj popravljamo (npr. velikost posnetka) in spregledamo,
    da se je v rubriki za ime spomenika medtem spet pojavila neka druga
    samodejna izbira (Dobje pri Planini).  

-   Z drugimi besedami; Pri vnašanju fotografij je v zadnji rubriki
    privzeto zapis iz Dobja. Za vpis drugega obeležja ne smemo klikniti
    na polje z imenom, ampak na trikotni gumbek na koncu vrstice oz.
    prej s klikom na križec na koncu vrstice izprazniti to polje. Naj bo
    raje to polje privzeto prazno, da ne bo prihajalo do napačnih
    umestitev. Fino bi bilo tudi, ko bi vnašalec lahko vanj vpisal
    številko spomenika; trenutno deluje samo vpisovanje imena spomenika.

```{=html}
<!-- -->
```
-   -   PROSIM ZA POVEZAVO DO PRIMERA

```{=html}
<!-- -->
```
-   -   Zadnja rubrika pri vnosu nove slike se samodejno zapolni s
        prednastavljeno vsebino ob izbiri zbirke v predzadnji rubriki:
        pri Partizanskih spomenikih je to zapis Dobje pri Planini,
        pokopališče, Anton Tržan (1), pri Bolnicah je to bolnica v
        Robanovem kotu (42) itd., večinoma ima spomenik v zbirki
        številko (1). 
    -   Vnašalec mora biti pozoren, da ne klikne v to polje, ampak da za
        izbiro pravega zapisa klikne trikotniček na koncu vrstice.
    -   ![](./36ede8d4195a059b5cc6c42189c9bca1b0682906.jpg){width="10.6665in"
        height="4.4374in"}

```{=html}
<!-- -->
```
-   Pri vnašanju vrste spomenika je med možnostmi čudna alineja četačp
    \-- izbrisati, pač pa manjka vrsta spomenika kapelica oz. znamenje.
    Ugotovil sem, da so zaradi majhnega števila takih obeležij odveč
    tudi izbire Obelisk, Sidro, Smerokaz, pač pa pride v poštev še
    Relief. Spominska soba je podobno muzeju in se lahko ukine. Ker je
    na enem mestu več objektov (npr. grobišče, spomenik in infotabla),
    bi bilo koristno imeti več vzporednih izbir hkrati.

    -   misterioni četačp je bilo letalo/avion
    -   odstranjeno: letalo, obelisk, sidro, smerokaz
    -   dodano: kapelica, znamenje
    -   tukaj je možna samo ena izbira, v kolikor želimo da se polje
        uporabi za izbiro ikonce na OSM

# NAPOTKI

## Besedilo za začetno stran

\
Odločil sem se da se vsebino začetne strani postavi kar v stransko
vrstico, ki se prikaže ob odprtju spletišča. Dokler ne bo potrebna še
kakšna maska za iskanje po literaturi in poeziji, pravzaprav tudi
začetna stran ni potrebna. Bomo gradili sproti.  \
\
Vsebino se spreminja prek:
<https://www.partizanstvo.si/admin/zemljevid/translatedcontent/3/change/>

## Dobre prakse

-   Posebej na britofih, kjer so grobovi za vnos drug zraven  drugega,
    bi bilo koristno, če bi zemljevid pri vnosu prikazoval tudi okoliške
    zvezdic.    Jaz imam za tak primer odprti dve okni Partizanstva in
    na drugem gledam ter po potrebi kopiram podatke (npr. katastrske
    podatke na pokopališčih) za novi zapis. MKER 2.10.2025.

-   ~~kako označiti spomenik z več kategorijami hkrati, npr. talec in
    TIGR~~ \> s tipko ctrl!

-   Kako najdem hiperlinke na druge spomenike na Geopediji v rubriki
    opis spomenika, da jih zamenjam z linki na spomenike v zbirki
    partizanstvo.si, saj je niz geopedia le v url-jih? Ker jih ni
    veliko, zamenjave naredim ročno.

    -   FILTER, opis vsebuje niz geopedia
    -   <https://partizanstvo.si/filter/partisanmemorial/?name=&name_lookup=&description=geopedia&description_lookup=icontains&memorial_access=&memorial_access_lookup=&memorial_text=&memorial_text_lookup=&memorial_author=&memorial_author_lookup=&memorial_start=&memorial_start_lookup=&status=&remarks=&remarks_lookup=&entry_author=&entry_author_lookup=&entry_date_after=&entry_date_before=&last_changed_after=&last_changed_before=&changes=&changes_lookup=&memorial_type=&memorial_type_lookup=&obcina=&obcina_lookup=&katastrski_podatki=&katastrski_podatki_lookup=>

# DISKUSIJA

-   Predlog MM: Uteži posameznih lokacij. npr. spomenik v Dražgošah je
    \"bolj pomemben\" od ene spominske plošče. Mogoče bi lahko bile tudi
    zvezdice pri tistih lokacijah večje

    -   Ja/ne?
    -   Določanje pomembnosti spomenika je arbitrarno in bi kompliciralo
        vnašanje. Tudi na ZVKD tehtajo spomenike zelo samovoljno,
        delitev na nacionalne, regionalne in lokalne je brez trdnih
        pravil, zato sem proti.

-   Za sodelovanje z MORS-om bomo jeseni potrebovali novo zbirko
    Osamosvojitvenih spomeniki oz. Osamosvojitev 1991.  Nekaj spomenikov
    te vrste imamo trenutno že v zbirki Ostalo, od koder bi jih
    \"osamosvojili\" v novo zbirko.  Bi to šlo lahko preko serijskega
    uvoza?

    -   Ali bi bilo to isto v sklopu osnovnega spletisca?

-   Vprašanje za Wikipedijo: kaj storiti s stotinami linkov na Geopedijo
    znotraj wikiprojektov?

    -   Ali ni bil računalniški muzej zainteresiran za arhiviranje
        Geopedije?

        -   Ja, povprašam, če se je kaj premaknilo.

    -   TODO: Bot, nadomesti povezave iz geopedije na
        partizanstvo.si     Nadomestil povezave na Geopedijo, zabeležil
        v rubriko Opombe. Geslo Geopedia še obstaja, a ni več
        povezava.   10.10.2025

-   Katera verzija obrvanja bo obveljala?

-   -   druge barvice za še neobiskane (doslej modra), odstranjene,
        propadle, spravljene, vandalizirane, premaknjene (po miloševem
        seznamu) še določiš, mi pa jih ročno, od primera do primera,
        uredimo. da ne bi bilo preveč pisano, bi barve lahko ostale kot
        doslej, pri zelenih pa bi le z besedo povedali, za katero od
        zgoraj naštetih odstranitev gre (glej šifrant zgoraj).

    -   **zdaj so zvezdice pravih barv, tako kot na geopediji. nekje
        vmes smo si zaželeli, da bi zeleno zvezdico za odstranjene
        spomenike (šifra 2) specificirali, seveda ročno, v premaknjene
        (5), umaknjene v muzeje, ZB, KS (6) in poškodovane (4), dodati
        pa bi morali še uničene (7). smo se pa bali nepreglednosti
        zaradi preveč barv zvezdic. zdaj imam rešitev, in sicer različne
        prosojnosti zelene zvezdice. zato možnosti 4-6(7) ne bi brisal,
        bi pa splošno oznako za 3, ki je zdaj destroyed (uničen), raje
        opisal kot removed (odstranjen).**

    -   Za deponirane plošče je na zemljevidu črna zvezdica, kar je v
        redu, za plošče z nedoločenim statusom (ko še ne vemo, ali so
        bile spravljene v muzej ali uničene) pa bi bilo namesto rdeče
        zvezdice bolje uporabiti drugo barvo, ki bi spodbujala k
        pojasnilu, lahko tudi modro. Namesto \"uničeni spomeniki\" bi
        bilo ustrezneje  imeti status \"odstranjeni spomeniki\".

        -   Barve so v redu, pojasnjene so v uvodnem besedilu in v
            napotkih za iskanje
            ([https://sl.wikiversity.org/wiki/Partizanski_spomeniki_na_zemljevidu/Navodila,\_namigi_in_dogovori#Za_prvo_sre%C4%8Danje_z_zemljevidom](https://sl.wikiversity.org/wiki/Partizanski_spomeniki_na_zemljevidu/Navodila,_namigi_in_dogovori#Za_prvo_srečanje_z_zemljevidom)).
            Brez barve sta le prvi dve alineji med izbirami:
            \-\-\-\-\-\-\-- in Ni določeno. Za Ni določeno predlagam
            modro zvezdico, ki spodbuja k raziskavi usode spomenika, za
            \-\-\-\-\-\-\-\-- pa ne vem, kaj pomeni, mogoče možnost, da
            rubrike sploh ne izpolnimo oz. za stare zapise, ki tega
            podatka niso vsebovali? Če gre za stare zapise, ko smo
            vpisovali le obstojoče spomenike, bi črtice \-\-\-\-\-\--
            zamenjal z Obstoječi (rdeča zvezdica). Možnost
            neizpolnjevanja te rubrike bi pa ukinil. Če jo urejevalec
            pozabi zapolniti, naj bo opozorjen, da mora to storiti.

-   Brisanje napačnih vnosov ni priporočljivo, če hočemo, da številka
    zadnjega vnesenega spomenika pomeni število spomenikov v zbirki;
    namesto da napačni vpis izbrišemo, ga raje uporabimo za naslednji
    spomenik. Zdaj je takih praznih mest okrog 900. Ali jih je smiselno
    zapolniti, tako da bo številka zadnjega vpisanega spomenika pomenila
    tudi trenutno število vseh spomenikov v zbirki? 

    -   Najbrž to ni smiselno spreminjati, bilo  bi pa vendarle dobro,
        da je na vidnem mestu trenutno število spomenikov v zbirki.  
    -   Miha: Mislim, da je smiselno imeti nek trajen identifikator
        posameznega spomenika. Iz tega vidika ni dobro, da se spomenik
        pod nekim ID-jem spreminja. ok
    -   TODO: DODAJ STEVILO SPOMENIKOV V ZAVIHEK Z INFORMACIJAMI

-   Pri vnosu novega spomenika z uporabo tipke ENTER v rubriki Avtor
    spomenika, Katastrski podati in verjetno še kje, kjer Enter ne
    pomeni skok v novo vrsto, se vnosna stran zapre in zapis shrani. 
    Ikona za vračanje nazaj sicer vrne na stran za vnašanje, a s
    shranjevanjem z ikono SHRANI shranimo dvojnika zapisa, kar
    **privede** ob nepozornosti do **neljubega podvajanja zapisa**. Prav
    je, da se prvotno shranjeni zapis ponovno odpre in nadaljuje z
    urejanje. Ali je nujno, da je tako? MKER 13.10.2025. Sam še nisem
    imel te izkušnje, vidim pa, da je ta hrošček večkrat ponagajal
    Stanetu in sem moral dvojnike pobrisati. \-- miran    Ko boš vnesel
    koordinate in vpisal ime spomenika, pritisni ENTER. Spomenik se bo
    shranil. 

Do podvojitve vpisa pride tudi, če nekje na sredi pritisnem na Shrani in
se potem z klikom na puščico nazaj v levem zgornjem kotu vrnem k
izpolnjevanju obrazca.  Ne vračaj se torej k urejanju s klikom na
puščico nazaj, ampak v seznamu spomenikov še enkrat odpri nazadnje
shranjenega.\
\
Pri vpisovanju zunanjih povezanih objektov je treba vedeti za številko
spomenika; vpisovanje slik je udobnejše, ker spomenik, h kateremu slika
pripada, lahko poiščeš s tipkanjem besed iz njegovega naslova. Fino bi
bilo povsod imeti obe možnosti: iskanje po številki spomenika in iskanje
po izrazih iz naslova.\
\
Pri nalaganju starih slik ni mogoč vpis približnega datuma posnetka,
npr. pred 1940; v takih primerih zdaj zapišem npr. 01.01.1940. \
\
Če pri vnosu izbereš vrsto spomenika z**n**amenje, se v zapisu pojavi
z**m**amenje.\
\
Pri prenosu zapisov iz zbirke Spomenikov v **zbirko Točk brez obeležja**
se je pokazalo, da v vnosni maski tu:

-       manjka rubrika kategorija (tu bi označili, ali gre za bolnico,
    kraj spopada itd.)
-       odveč je rubrika vrsta spomenika, ker obeležja ni
-       odveč je rubrika Besedilo na spomeniku
-       manjka rubrika Datum vnosa

Zbirka **Bolnice** je podedovana od neznanega popisovalca na Geopediji,
vse  podatke iz nje imamo že skopirane v zbirko Spomeniki, zato
~~prosim, da se urejanje te zbirke izključi iz paketa privzetih
urejanj.  ~~ sem si dovolil celi skupini ukiniti možnost dodajanja novih
bolnic.\
\
Zelo pogrešam na zemljevidu občinske meje, meje krajevnih in
mestnih/četrtnih skupnosti. Podobno kot parcelne meje s številkami
parcel zasedejo prostor in upočasnijo iskanje, zato bi jih vklapljali le
po potrebi.\
\
~~Ortofoto zadnje dni ne dela, pri GURSU so montirali nove posnetke iz
leta 2025.~~\
\
Pri filtriranju bi si želel poleg rubrik: \"vsebuje\" ,\"se ujema
popolnoma\", \"začne se z\", \"konča se z\" DODATNO rubriko \"**NE
VSEBUJE**\". Pri urejanju zbirke bi mi bilo zelo v pomoč. V pomoč bi
bilo tudi, če bi bilo v Excel izvoženo polje **Kategorija partizanskih
spomenikov**    M. Kermavnar, 13.1.2026\
\
**Zunanja povezava na Sistory**. Pri več osebah ni jasno, katera
povezava ustreza kateri osebi. Tudi vpisovanje povezave je nerodno, ker
si mora človek prej zapomniti ali napisati številko spomenika, h
kateremu povezava spada.  Enostavnejše je vpisovanje povezave kar v
seznam literature o spomeniku.\
\