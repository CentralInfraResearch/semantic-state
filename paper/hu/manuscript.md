# Provenienciaőrző szemantikai állapot: eredet, megfigyelési bizonyosság és döntési határok

**Munkakézirat v0.12 · 2026-12-14**  
**Kutatási állítás:** CIR-03-C001 — proposed  
**Megerősítő eredmény:** nincs  
**Review-státusz:** draft; szakmai lektorálás még nem történt

## Absztrakt

A tanulmány azt vizsgálja, hogy az érték eredetének és a megfigyelés bizonyosságának megőrzése megváltoztatja-e a szemantikai állapotdöntések helyességét egy csak értékeket figyelembe vevő alapvonalhoz képest. A CIC Forms meglévő kódja normalizálás közben megőrzi, hogy egy értéket kifejezetten megadtak-e, vagy a séma alapértelmezése szolgáltatta. A rögzített Forms–Engine L2 útvonal forrásvizsgálata azonban azt mutatja, hogy a híd eredet-metaadat nélkül továbbítja a mezőértékeket. Az útvonal által ténylegesen használt Engine-revízió az összehasonlítás előtt authored eredetűként rekonstruálja a beérkező szándékot. A jelenlegi upstream döntési pont ezért csak értékalapú. Emellett a rögzített forrásszerződések nem határoznak meg olyan oracle-döntést, amelynek csak az eredet megváltozása esetén el kellene térnie. Ilyen forrásszerződés nélkül eredetérzékeny ground-truth eset nem adható meg saját szabály kitalálása nélkül. Ezért V/O kísérlet vagy megerősítő eredmény nem szerepel. A rendelkezésre álló evidencia forrásszintű integrációs határt és meglévő implementációs mechanizmusokat mutat, de nem igazol jobb döntési pontosságot, szemantikai megfelelőséget vagy kutatási állítást.

## 1. Bevezetés és kutatási kérdés

A szemantikai állapot-összehasonlítás során azonos skalárértékek eltérő előzményekből származhatnak. Egy kifejezetten megadott mezőérték és ugyanaz az alapértelmezésből származó érték egy értékalapú eljárásban egyenlő lehet, miközben eredetük későbbi szabályozási vagy auditkérdésben számíthat. Kapcsolódó különbség a megfigyelés bizonyossága: a le nem kérdezett mező nem feltétlenül egyenértékű azzal a mezővel, amelyről megfigyeltük, hogy hiányzik. Az „ismeretlen” és a „nincs jelen” összevonása megváltoztathatja a döntés jelentését.

A CIR-03 azt vizsgálja, hogy az értékeredet és a megfigyelési bizonyosság megőrzése javítja-e a downstream szemantikai döntések helyességét. A kutatási kérdés:

> **Forrásban definiált és függetlenül indokolt döntési szabályok mellett helyesebb döntéseket eredményez-e az értékeredet és a megfigyelési bizonyosság megőrzése, mint egy explicit, csak értékalapú alapvonal?**

A kérdés szűkebb annál, hogy általában hasznos-e a proveniencia vagy az eredet-metaadat. A metaadat megőrzése önmagában nem bizonyít pontosságjavulást. A többletinformációnak el kell jutnia a döntési határig, ott változtatnia kell a döntést, ahol ezt a ground truth előírja, és változatlanul kell hagynia az eredetérzéketlen kontrollokat.

A CIR-03-C001 státusza **proposed**, és a CIR-03-E001 evidenciára hivatkozik; review-hivatkozása nincs. Az itt közölt forrásaudit feltáró implementációs evidencia, nem megerősítő összehasonlítás vagy claim promotion.

## 2. Kapcsolódó munkák

Az eredet-metaadatnak jelentős előzményei vannak. Az [RFC 8342, Network Management Datastore Architecture, 5.3.4. szakasza](https://www.rfc-editor.org/rfc/rfc8342.html) a működési adatok eredet-metaadatait definiálja, többek között intended, dynamic, system, learned, default és unknown eredeteket. Az adatbázis-proveniencia kutatása megkülönbözteti a where-provenienciát, amely a forráshelyeket azonosítja, a why-provenienciától, amely megmutatja, mely forrástények hatottak egy kimenetre. Későbbi munkák a bizonytalanságot és az eredetvonalat együtt modellezik ([Buneman, Khanna és Tan, ICDT 2001](https://doi.org/10.1007/3-540-44503-X_20); [Benjelloun, Das Sarma, Halevy és mtsai., VLDB Journal 2008](https://doi.org/10.1007/s00778-007-0080-z)).

E munkák jelentős előzményt adnak a proveniencia, eredetvonal és eredet-metaadat terén. Az itt áttekintett bizonyítékok alapján azonban nem válaszolják meg, hogy a kifejezetten megadott/alapértelmezett eredet és a megfigyelési bizonyosság adott kombinációja változtatja-e a döntések helyességét a CIC Forms–Engine útvonalán. Az összevetés kezdeti, nem szisztematikus áttekintés, nem újdonsági értékelés. Az RFC 6243 és a YANG NMDA keresési irányként merült fel, de relevanciájukat és lefedettségüket ez a draft nem vizsgálta.

### A proveniencia már formális lekérdezésekben és működési döntésekben is szerepel

A proveniencia nem korlátozódik utólagos magyarázatra. A proveniencia-szemiringek algebrai keretet adnak a pozitív relációs lekérdezések és a Datalog „miért” provenienciájához (Green, Karvounarakis és Tannen, PODS 2007, [DOI 10.1145/1265530.1265535](https://doi.org/10.1145/1265530.1265535); [teljes tanulmány](https://www.cs.ucdavis.edu/~green/papers/pods07.pdf)). A W3C PROV Constraints a provenienciarekordok érvényességi és konzisztenciafeltételeit írja elő; ezek teljesítése önmagában nem bizonyítja, hogy a rögzített esemény valódi, friss vagy megbízható ([W3C-ajánlás, 2–3. §](https://www.w3.org/TR/prov-constraints/)).

Közvetlenebb előzmény Keshavarz, Huynh és Moreau munkája: a provenienciát futás közben használják a CollabMap adatminőségi és befejezettségi döntéseihez, explicit érvényességi, megbízhatósági és befejezettségi mérőkkel (2014, [DOI 10.1007/978-3-319-16462-5_4](https://doi.org/10.1007/978-3-319-16462-5_4); [szerzői teljes szöveg](https://eprints.soton.ac.uk/365013/1/ProvenanceForOnlineDecisionMaking.pdf)). Calvanese és mtsai az ontológiaalapú adathozzáférésben és lekérdezéskiértékelésben terjesztik tovább a provenienciát, Bourgaux és mtsai pedig formalizálják az ELHr provenienciáját, és elemzik a következtetéshez szükséges algebrai szerkezetet (IJCAI 2019, [DOI 10.24963/ijcai.2019/224](https://doi.org/10.24963/ijcai.2019/224); IJCAI 2020, [DOI 10.24963/ijcai.2020/258](https://doi.org/10.24963/ijcai.2020/258)). Ezek az eredmények cáfolják a provenienciaalapú döntéshozatalra vagy következtetésmegőrzésre vonatkozó tág újdonságállításokat.

A fennmaradó kérdés nem az, hogy a proveniencia általában befolyásolhat-e döntést. Hanem az, hogy a meghatározott Forms–Engine útvonal külön megőrzi-e az érték eredetét és a megfigyelés bizonyosságát, és ezek külön-külön relevánsak-e a forrásszemantikából rögzített orákulum szerint. A korábbi munkák ezt tesztelhető rendszerkérdéssé, nem általános proveniencia-újdonsággá teszik. A jelenlegi L2 útvonal a döntési pont előtt elveszíti az eredetet, a független orákulum pedig még hiányzik.


### Gap-closure megállapítás: az eredet és a forrásmegbízhatóság már együtt támogathat döntési következtetést

A tág „az eredet döntési relevanciája újdonság” állítás közvetlen ellenpéldája Chapman, Blaustein és Elsaesser *Provenance-based Belief* című munkája (TAPP 2010). Oksági modelljük az eredetfüggőségeket az adatforrások és transzformációk becsült pontosságával kapcsolja össze, hogy következtessenek a világállapotokba vetett bizalomra; a cikk kifejezetten amellett érvel, hogy az eredet önmagában nem elegendő szigorú bizalmi döntésekhez ([teljes konferenciacikk, absztrakt és modell](https://www.usenix.org/legacy/event/tapp10/tech/full_papers/chapman.pdf)). Ez fogalmilag közel áll az adatvonal és a megfigyelési megbízhatóság szétválasztásához, de valószínűségi adatbizalmi modell, nem a CIR Forms–Engine útvonala, és nem igazolja a CIC-re jellemző hatást. Ezért sem az eredetérzékeny döntés, sem az eredet és bizonyosság összekapcsolása nem állítható újdonságként. A védhető, nyitott kérdés szűkebb: a rögzített Forms–Engine integrációban külön továbbítódik-e az értékeredet és a megfigyelési bizonyosság, és egy forrásszemantikából levezetett oracle szerint külön-külön módosítják-e a döntést. Ehhez eredettudatos upstream útvonal és független oracle kell; a szakirodalom egyiket sem helyettesíti.

## 3. Kutatási terv

A tervezett összehasonlítás két döntési feltételt használ:

- **V (csak érték):** a döntési eljárás értékeket és a többi rögzített bemenetet kapja meg, de nem kap értékeredet-metaadatot.
- **O (eredetérzékeny):** ugyanazokat a bemeneteket kapja meg, kiegészítve a forrásban definiált eredet- és megfigyelésbizonyossági információval.

Minden eset kimenetét az implementációs címkéktől függetlenül meghatározott ground truth-hoz kell mérni. A tervnek eredetérzékeny eseteket is tartalmaznia kell, ahol a forrásban megadott szabály eltérő döntést ír elő, valamint eredetérzéketlen kontrollokat, ahol önmagában az eredetváltoztatás nem módosíthatja a döntést. Jelölt esetcsaládok: authored és defaulted értékek egyenlősége; explicit, hiányzó és unknown megfigyelés; FULL és DELTA megfigyelés; valamint olyan kollekciók, ahol a sorrend változik, de a stabil elemazonosság nem. További jelölt kontroll a hibás vagy duplikált kulcs, illetve a nyelvek közötti egyezés.

A teljes, review-zható protokollhoz verziózott fixture-korpusz, explicit döntési feladat, függetlenül alátámasztott ground-truth szabályok, a hiányos megfigyelések reprezentációja és az implementációs címkékre vak adjudikáció szükséges. Az elfogadott protokoll elsődleges végpontja a párosított pontosságkülönbség; a false acceptance, false drift, tartózkodás/unknown kezelés és nyelvek közötti eltérés külön eredmény marad. A helyes tartózkodást el kell különíteni a döntési lefedettségtől. A korpusz nincs befagyasztva, V/O mérési eredmény nincs.

A kritikus tervezési előfeltétel az oracle: olyan forrásban definiált vagy másként függetlenül indokolt szabály, amely az eset eredetét és bizonyosságát a helyes döntéshez kapcsolja. Enélkül az eredetérzékeny címke kutatói kitalálás lenne, nem ground truth. Ha ilyen oracle nem határozható meg, az eset nem jogosult megerősítő pontozásra, és feloldatlan marad.

Az értékeredet és a megfigyelés bizonyossága külön tényező. A jelenlegi V/O összevetés a megfigyelési információt rögzítve csak az eredet hatását becsülheti. Ha mindkét tényezőt vizsgáljuk, a V, O, C és OC négy feltételű terv szükséges; ennek elsődleges becsléseit, kölcsönhatását és többszörös összehasonlításait még előre rögzíteni kell, ezért ez a bővítés nincs befagyasztva.

A ground truth-ot a vizsgált rendszer szabályaitól független forrásokból kell levezetni. A korpuszban eredetérzékeny és eredet-inszenzitív esetek egyaránt legyenek; az előbbiek kiválasztása önmagában nem bizonyítja, hogy az eredet a valós feladatokban gyakran releváns. A döntési pontosság mellett külön kell közölni a döntési lefedettséget, helyes tartózkodást, téves elfogadást és téves elutasítást. Indokolt, előre befagyasztott költségsúlyok nélkül ezekből nem képezhető egyetlen összesített veszteségpontszám.

## 4. Implementáció és forrásalap

### 4.1 Forms-reprezentáció

A Forms 3656153ca44cfeb902a5b3b73a6104e7ba325efe revíziójánál a Rust- és Go-implementáció közös konformanciakorpuszt használ. A forrás dokumentumok feldolgozását, primitívek pars-olását és kibocsátását, sémához kötött validációt, rövid és kibővített reprezentáció közötti átalakítást, valamint olyan normalizálást ír le, amely alkalmazza a séma alapértékeit, miközben megőrzi az érték eredetét. A denormalizálás így el tudja különíteni a megadott értékeket a beillesztett defaultoktól. A policy-feloldást pozíciók tényleges hozzáférési és módosítási szabályait leíró adat reprezentálja.

A [rögzített projektkontraktus](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md), a [Go-normalizáló implementáció](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/normalizewithpolicy.go), a [kulcsos materializálás](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/materialize_keyed.go) és a közös [konformanciakorpusz](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe/corpus) ellenőrizhetővé teszi ezeket a mechanizmusokat. A Forms megőrzi az érték eredetét és kiszámítja a policy-felületeket; ezek a mechanizmusok önmagukban nem döntik el, hogy egy megfigyelt infrastruktúraállapot elfogadható-e, egy szereplő jogosult-e, vagy végre kell-e hajtani egy műveletet.

### 4.2 Engine-reprezentáció és L2-híd

Egy külön felülvizsgált Engine-revízió, 91c412d30fd4d510bcf0c9550125fcb84013f840, materializált objektumon dolgozik, és elkülöníti a mezők összehasonlítását/osztályozását, a kollekció-topológiát és elemazonosságot, a teljes objektum kiértékelését, valamint a digestprojekciókat. A Rust- és Go-implementációkat közös differenciális vektorokkal ellenőrzik. A [rögzített kontraktus](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md), a [Rust-konformanciaértékelő](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/conformance.rs), a [kollekcióazonossági logika](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/collection.rs) és a [differenciális korpusz](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840/conformance/differential) írja le a forrásreview célpontját. Az Engine korai fejlesztésűként, API-ja instabilként van leírva. Ez a Rust-revízió **nem** az az Engine-kiértékelő, amelyet az alább tárgyalt Forms L2 CI futtat.

A Forms L2 teszt intentOf(m) függvénye mezőértékeket továbbít az Engine-nek; az eredet, képesség és Forms-projekciós digest nem kerül be a protocol-2 intent mapbe. A CI-ben használt tényleges Engine-revízió a Forms pin-fájljában és workflow-jában rögzített 109d3e2b57b7b21bef3c5e29e2f2335e422b9860 Go-commit. Ezen a verzión a [protocol-2 request típus](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/v2.go) értéktérképet visz át; az [adapter](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/evalcli.go) minden beérkező intentet Authored eredetűként állít elő; a [plan](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/plan/plan_v2.go) pedig feloldja a mezőértékeket az összehasonlításhoz.

Az elvi adatút:

**megadott dokumentum → Forms parse/validálás/normalizálás eredettel → materializált objektum → L2-híd → Engine-összehasonlítás → konformancia- vagy drift-evidencia**

A vizsgált L2-híd jelenleg eltávolítja az eredethordozó információt az Engine-döntés előtt. Az adatút ezért megszakad az eredet továbbításában, noha a Forms reprezentációja megőrzi azt.

## 5. Eredmények és rendelkezésre álló evidencia

A forrásszintű eredmény szerint a jelenlegi upstream Forms–Engine L2 útvonal döntési határa csak értékeket használ. A Forms képes authored vagy schema_default eredetet materializálni, de az intentOf(m) csak értékeket továbbít. A Go Engine-adapter ezután minden beérkező intentet authored eredetűként rekonstruál, a plan pedig feloldott értékeket hasonlít össze. A meglévő útvonal így nem tudja végrehajtani a vizsgálat által előírt eredetérzékeny feltételt.

A meglévő [Forms L2 CI-futás](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543) sikeresen lefuttatta a valós értékelőt és receipt-ellenőrzéseket. Nem vizsgál eredetérzékeny döntést, ezért nem V/O eredmény.

A külön felülvizsgált Rust-forráspin alapján leírható egy forrásból levezetett eredetérzéketlen kontrolljelölt: az értéket, lefedettséget és plant változatlanul tartva az intent bizonyítékát Authored(v)-ről SchemaDefault(v)-re változtatjuk; a plan::evaluate mindkettőt ugyanarra az értékre oldja fel összehasonlítás előtt. Ez kódból levezetett várt ekvivalencia, **nem végrehajtott teszt, nem L2-eredmény és nem független ground-truth megfigyelés**.

A rögzített forrásszerződések nem írnak elő olyan oracle-döntést, amelynek csak az eredet megváltozásakor el kell térnie. Ezért saját, forrásban nem szereplő policy bevezetése nélkül jelenleg nem alakítható ki eredetérzékeny ground-truth eset. V/O-futtatás, összehasonlító pontossági eredmény vagy megerősítő eredmény nincs.

## Történeti evidencia integrálása

Az Engine WP3 acceptance ugyanazt a 355 mutánsazonosságot hasonlította össze két tesztkészlet-állapotban: 28 mindkettőben nem volt életképes, ezért kimarad az életképes nevezőből (327). Az azonosság szerinti párosítás eredményátmenetei: 280 caught→caught; 13 timeout→caught; 31 missed→caught; 3 missed→missed; 28 non-viable→non-viable. A bővített tesztkészlet tehát a 327 életképes mutánsból 324-et kapott el; három továbbra is kimaradt. A forrás nem igazolja, hogy ez a három ekvivalens vagy elérhetetlen lenne, ezért nem címkézzük át őket. A bővített tesztkészlet HEAD-jén végzett duplikált futás ugyanazt a populációt ismétli, nem további 355 mutánst jelent. Egy külön Forms L2 futás hét receiptet elfogadott és 34 módosított vagy idegen receiptet elutasított. A forráskód szerint a Forms–Engine kulcs/érték híd elhagyja az eredetet, az adapter pedig `Authored` értéket állít vissza. Ez integrációs határ, nem bizonyíték arra, hogy az eredetérzékeny döntés pontosabb. A tervezett V/O vizsgálathoz továbbra is független oracle és az eredet × bizonyosság tényezők szétválasztása kell.

A tételenkénti eredet, hatókör, kapcsolat, forrásrevízió, deduplikációs család és korlát a [történeti evidencia-dossziéban](../../artifacts/CIR-03-E001-dossier.json) található. A dosszié evidenciaindex, nem helyettesíti a rögzített upstream forrásokat. Az ebben a körben nem ellenőrzött nyers upstream SHA-256 értékek UNKNOWN státuszban maradnak.

## 6. Diszkusszió

A fő eredmény integrációs és oracle-határ, nem annak bizonyítéka, hogy az eredetérzékeny döntések jobbak vagy rosszabbak. A vizsgált Forms-forrásban van eredetőrző normalizálás, de az L2-híd nem viszi el az eredetet az Engine döntési pontjáig. Emellett a jelenlegi forrásszerződésekből nem vezethető le olyan döntési szabály, amely eredetérzékeny oracle-t adna. Két külön akadályról van szó: a felület módosítása elérhetővé tenné az eredetet, de nem mondaná meg, melyik döntés helyes; az oracle meghatározása önmagában nem juttatná el az eredetet a jelenlegi L2 útvonal értékelőjéhez.

Az Engine közös differenciális vektorai megmutathatják, hogy az implementációk egyeznek a deklarált esetekben. Nem bizonyítják, hogy az esetek lefedik a releváns állapotteret, vagy hogy az egyező ítélet független működési igazságnak felel meg. Hasonlóképpen a kiválasztott digestprojekciók rögzítenek bizonyos kanonikus reprezentációkat; a digest vagy konformanciadöntés önmagában nem bizonyítja egy megfigyelés igazságát.

A forrásból levezetett eredetérzéketlen kontroll hasznos jövőbeli protokolljelölt lehet: azt ellenőrizheti, hogy a többlet-metaadat változatlanul hagyja-e azokat a döntéseket, amelyeknél az oracle invarianciát kíván. Nem helyettesíti az eredetérzékeny esetet, és nem oldja meg a hiányzó upstream L2-utat. A hiányzó szemantikát biztosító lokális shim megváltoztatná a vizsgált rendszert; ilyet itt nem használtunk.

## 7. Korlátok

Ez implementációs és forrásaudit, nem szisztematikus szakirodalmi áttekintés vagy megerősítő kísérlet. A korábbi forrásfelmérésben vizsgált lokális cic-observe-core revízió ezen SHA-n nem érhető el a nyilvános távoli repositoryból; a reprodukálható forrásleltárból kizártuk, amíg nem azonosítható hozzá megváltoztathatatlan nyilvános revízió.

Nincs rögzítve független működési ground truth, vak adjudikáció, befagyasztott verziózott korpusz, korpuszszintű döntési pontosság vagy állításszintű tudományos review. A protokoll elsődleges végpontja rögzített, de korpuszszintű mérés nem történt. A forrásból levezetett Rust-kontroll nincs lefuttatva. A meglévő L2 CI a valós értékelőt és receipt-eket teszteli, az eredetérzékeny viselkedést nem. A külön felülvizsgált Rust Engine-pin nem azonos a hivatkozott L2 CI által használt Go Engine-revízióval.

A szakirodalmi áttekintés előzetes. Az RFC 6243 és a YANG NMDA keresési irány, amelynek relevanciáját és lefedettségét még nem értékeltük. A repository CI sikere csak az adott szoftverellenőrzéseket igazolja; a CIR-03-C001-et nem validálja.

## 8. Következtetés

A CIR-03 azt kérdezi, hogy az értékeredet és a megfigyelési bizonyosság javítja-e a szemantikai döntések helyességét egy csak értékalapú alapvonalhoz képest. A vizsgált Forms-forrás megőrzi az eredetet a normalizálás során, de a rögzített L2-híd csak értékeket továbbít, és az adott CI által használt Engine-útvonal authored eredetűként rekonstruálja a beérkező intentet. Hiányzik az eredetérzékeny esetek címkézéséhez szükséges, forrásban meghatározott döntési oracle is. A jelenlegi evidencia ezért konkrét integrációs határt és blokkolt kísérlettervet támaszt alá, nem összehasonlító eredményt. A CIR-03-C001 státusza proposed; megerősítő eredmény és claim promotion nincs.

## Reprodukálhatóság

A forráskód-szintű integrációs finding hatóköre a CIR-03 evidencia-dossziéban rögzített Forms- és Engine-revíziókra, valamint workflow-ra korlátozódik. A Forms-revízió a normalizálás során megőrzi az authored/default eredetet; az L2-híd az eredetmetaadat nélkül továbbítja az értékeket; az útvonal Go Engine adaptere authored eredetként rekonstruálja a beérkező intentet. A külön WP3 Go/Rust acceptance-rögzítések más revíziók, nem szabad őket az L2 CI által használt futásként bemutatni.

Az 58 közös protokollvektor, a 355 mutánsból álló populáció (28 nem életképes; 327 életképes) és az L2 receipt-ellenőrzések külön evidenciacsaládok. A 280/327 és 324/327 mutációs eredmény ugyanazon életképes populáció ismételt értékelése, nem 710 független mutáns. Az L2 futás hét receiptet elfogadott és 34 módosított vagy idegen receiptet elutasított; eredetérzékeny döntést nem vizsgál. Egyes upstream nyers digestek és egy korábban ellenőrzött forrásrevízió nem érhető el; a hiányzó forrásokat kizárjuk vagy UNKNOWN státuszban hagyjuk. Független oracle és V/O/C/OC eredménykorpusz nincs.

A visszanyert 11 WP3 ZIP-fájl helyi munkapéldányban van megőrizve. Mind a 11 külső digestet újraszámoltuk, és egyeztek a szolgáltató által közölt értékkel; a nyolc nyers shard-ZIP CRC-ellenőrzése sikeres volt, a mutánsazonosságokat és eredményeket beolvastuk, majd párosítottuk. A CRC a ZIP-elemek belső konzisztenciáját ellenőrzi, nem a forrás hitelességét. A visszanyerés során nem futtattunk archivált binárist vagy történeti tesztet. A [manifest](../supplementary/CIR-03-WP3-mutation-archive-manifest.json) rögzíti a futásazonosítókat, forrás-HEAD-eket, artifact ID-ket, digesteket, párosítást és korlátokat; a bináris ZIP-ek helyben maradnak, nem részei ennek a repositorynak.

## Kiegészítő artifactok

A csomag a rögzített Forms-forrást, a pontos L2 workflow-t és Engine-revíziót, a külön WP3 pin-eket, a protokollvektor-korpuszt, a mutációs jelentéseket és receipt-evidenciát a `CIR-03-E001` rekordhoz kapcsolva sorolja fel. Minden tételnél rögzíti a mérési egységet és az evidenciacsaládot, hogy elkerülje a kettős számítást. A forrásút findingjának reprodukciójához a pinned blobokat kell lekérni és a híd–adapter útvonalat ellenőrizni; a közölt CI-eredmény reprodukciójához a hivatkozott workflow-futás és megőrzött artifactjai szükségesek. Új V/O kísérlet nincs a csomagban, a hiányzó nyers blob-digestek UNKNOWN státuszúak.

## Hivatkozások

1. [CIC Primitive Forms, rögzített forrás és konformanciakorpusz, 3656153ca44cfeb902a5b3b73a6104e7ba325efe commit](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe), többek között a [projektkontraktussal](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/README.md), [normalizáló implementációval](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/normalizewithpolicy.go), [kulcsos materializálással](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/materialize_keyed.go), [L2-teszttel](https://github.com/CentralInfraCore/cic-primitive-forms/blob/3656153ca44cfeb902a5b3b73a6104e7ba325efe/go/l2_engine_test.go) és [korpussszal](https://github.com/CentralInfraCore/cic-primitive-forms/tree/3656153ca44cfeb902a5b3b73a6104e7ba325efe/corpus).
2. [CIC Primitive Engine, külön felülvizsgált forrás és differenciális korpusz, 91c412d30fd4d510bcf0c9550125fcb84013f840 commit](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840), többek között a [kontraktussal](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/README.md), [Rust-konformanciaértékelővel](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/conformance.rs), [kollekcióazonossági logikával](https://github.com/CentralInfraCore/cic-primitive-engine/blob/91c412d30fd4d510bcf0c9550125fcb84013f840/engine/src/collection.rs) és [differenciális korpusszal](https://github.com/CentralInfraCore/cic-primitive-engine/tree/91c412d30fd4d510bcf0c9550125fcb84013f840/conformance/differential).
3. [CIC Primitive Engine Go-kiértékelő, 109d3e2b57b7b21bef3c5e29e2f2335e422b9860 commit](https://github.com/CentralInfraCore/cic-primitive-engine/tree/109d3e2b57b7b21bef3c5e29e2f2335e422b9860), többek között a [protocol-2 requesttel](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/v2.go), [adapterrel](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/evalcli/evalcli.go) és [plan-kiértékeléssel](https://github.com/CentralInfraCore/cic-primitive-engine/blob/109d3e2b57b7b21bef3c5e29e2f2335e422b9860/go/plan/plan_v2.go).
4. [RFC 8342, Network Management Datastore Architecture](https://www.rfc-editor.org/rfc/rfc8342.html).
5. Buneman, P., Khanna, S. és Tan, W.-C. (2001). “Why and Where: A Characterization of Data Provenance.” ICDT 2001. [https://doi.org/10.1007/3-540-44503-X_20](https://doi.org/10.1007/3-540-44503-X_20).
6. Benjelloun, O., Das Sarma, A., Halevy, A. Y., Theobald, M. és Widom, J. (2008). “Databases with Uncertainty and Lineage.” VLDB Journal. [https://doi.org/10.1007/s00778-007-0080-z](https://doi.org/10.1007/s00778-007-0080-z).
7. [Forms L2 evaluator és receipt CI-futás](https://github.com/CentralInfraCore/cic-primitive-forms/actions/runs/47526432543).

### További feldolgozott szakirodalom

- W3C Provenance Working Group. (2013). PROV Constraints. W3C Recommendation. https://www.w3.org/TR/prov-constraints/.

### További feldolgozott szakirodalom

- Green, T. J., Karvounarakis, G., & Tannen, V. (2007). Provenance Semirings. *Proceedings of PODS 2007*, 31–40. https://doi.org/10.1145/1265530.1265535.
- Keshavarz, A. S., Huynh, T. D., & Moreau, L. (2014). Provenance for Online Decision Making. *LNCS 8628*, 44–55. https://doi.org/10.1007/978-3-319-16462-5_4.
- Calvanese, D., et al. (2019). Enriching Ontology-based Data Access with Provenance. *Proceedings of IJCAI 2019*, 1616–1623. https://doi.org/10.24963/ijcai.2019/224.
- Bourgaux, M.-L., et al. (2020). Provenance for the Description Logic ELHr. *Proceedings of IJCAI 2020*, 1862–1869. https://doi.org/10.24963/ijcai.2020/258.
- Chapman, A., Blaustein, B., & Elsaesser, C. (2010). Provenance-based Belief. *Proceedings of the USENIX Workshop on the Theory and Practice of Provenance (TaPP 2010)*. https://www.usenix.org/legacy/event/tapp10/tech/full_papers/chapman.pdf.

