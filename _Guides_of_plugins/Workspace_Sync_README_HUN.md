# Workspace Sync

Lehetővé teszi, hogy a mentett Obsidian workspace-eid desktopon és
mobilon is használhatóak legyenek, annak ellenére, hogy a sidebar
szerkezete a két platformon nem kompatibilis egymással (`split`
desktopon, `mobile-drawer` mobilon). A megnyitott tab-okhoz a plugin
sosem nyúl — ezek mindig szinkronban maradnak a platformok között,
beleértve az újonnan létrehozott vagy törölt workspace-eket is.

**Nincs mobilod? A plugin akkor is hasznos.** A workspace-specifikus kurzor- és scroll pozíció memória teljesen önállóan működik — framework importálás, mobilszinkron és második platform nélkül is. Az Obsidian saját pozíció memóriája csak az aktuális sessionre terjed — újraindítás után elveszik. Ez a plugin *workspace-enként* tárolja a pozíciót sessionök és újraindítások között: ugyanaz a fájl különböző workspace-ekből betöltve különböző soron nyílik meg, és megmarad amíg a tab-et vagy magát a munkaterületet nem törlöd.

---

## Hogyan működik (minden beállításnál ugyanaz a mechanizmus)

Nincs dokumentált Obsidian API arra, hogy "melyik workspace-bejegyzés
melyik platformhoz tartozik" egy `workspaces.json`-on belül, és nincs
esemény arra se, hogy "egy workspace mentve/létrehozva/törölve lett".
Ezért a plugin mindig **két teljes, azonnal betölthető** másolatát
tartja fenn a `workspaces.json`-nak a vault-odban:

```
<vault>/.workspace-sync/workspaces.pc.json      (minden workspace, a DESKTOP kerettel)
<vault>/.workspace-sync/workspaces.mobile.json  (minden workspace, a MOBIL kerettel)
```

A `.workspace-sync` itt nincs hardcode-olva — az a mappa, amit a
**megosztott keret-fájl útvonalánál** beállítasz a Settings fülön
(alapértelmezetten `.workspace-sync/frameworks.json`). Mindkét
snapshot-fájl mindig ugyanabban a mappában él, közvetlenül a
`frameworks.json` mellett. Ha az útvonalat pl.
`.sajat-sync-mappam/frameworks.json`-ra állítod, a snapshot-ok
`.sajat-sync-mappam/workspaces.pc.json` és
`.sajat-sync-mappam/workspaces.mobile.json` lesznek — nincs külön
beállítás ehhez, a mappanév mindhárom fájlra közös. Ennek a beállításnak
a megváltoztatása azonnal érvénybe lép (nem kell újraindítani Obsidiant);
a **régi** mappában maradt snapshot-fájlok érintetlenül megmaradnak,
ezért használd a "Sync now"-t közvetlenül átnevezés után, hogy az új
mappa is feltöltődjön.

**Időszakosan** (alapértelmezetten 30 másodpercenként, a Settings-ben
állítható), a plugin újraépíti **mindkét** fent említett fájlt a natív
`workspaces.json` jelenlegi állapotából — bármit is mentettél, vettél
fel, vagy töröltél a legutóbbi újraépítés óta. Ez bármelyik platformon
megtörténik, tehát ha desktopon mentesz, az azonnal létrehozza a
mobilra kész verziót is — nem kell előbb mobilon megnyitnod
Obsidiant ahhoz, hogy ez megtörténjen.

A plugin szándékosan **nem** figyel minden layout-változást, amíg
dolgozol (nincs event listener, ami minden tab-váltásra vagy
fájlmegnyitásra lefutna) — ez session közben feleslegesen, állandóan
ellenőrizné a vault-ot, valódi haszon nélkül. Az időzítő, plusz a
manuális **"Sync now"** gomb (Settings, Frameworks alatt), ha azonnal
szeretnéd, hogy valami átkerüljön — ez a két trigger, semmi más.

**Induláskor** a plugin egyáltalán nem merge-el — egyszerűen átmásolja
a jelenlegi platformhoz tartozó, már kész fájlt a natív
`workspaces.json`-ba, amit Obsidian olvas, mert Obsidian csak ezt a
formátumot tudja beolvasni egy valódi config mappából.

Ez ugyanaz a mechanizmus, akár egy közös config mappád van, akár kettő
külön — csak a célútvonal más (lásd alább). Nincs sehol külön
"mód"-kapcsoló: az, hogy a **workspaces.json útvonal** beállítás üres
vagy ki van töltve, ez az egyetlen dolog, ami eldönti, melyik natív
fájlból olvas és melyikbe ír a plugin, minden alkalommal, minden
platformon egymástól függetlenül.

---

## Beállítás

### Egy közös config mappa (a tipikus eset)

Hagyd üresen a **workspaces.json útvonal** mezőt a Settings fülön. A
plugin maga építi fel az útvonalat Obsidian valódi config
mappanevéből (`Vault.configDir`), tehát akkor is működik, ha a
`.obsidian`-t átnevezted valami másra.

### Külön config mappa platformonként

Ha kézzel állítottad be, hogy Obsidian platformonként külön config
mappát használjon (pl. `.windows` desktopon), állítsd a
**workspaces.json útvonalat** az adott platform saját fájljára (pl.
`.windows/workspaces.json`) — ezt **külön, mindegyik platform saját
plugin-telepítésén** kell beállítani, mindig az adott platform saját
fájljára mutatva, sosem a másikéra. Ez a `data.json`-ban tárolódik,
ami a config mappa belsejében él, tehát minden telepítés csak a saját
útvonalát ismeri.

### Több desktop config (pl. `.obsidian` + `.light`)

Ha ugyanazon a platformon (desktop) **több config mappát** használsz —
pl. a teljes `.obsidian`-t és egy `.light` profilt az Obsidian
„Override config folder" beállításával —, akkor is **hagyd üresen** a
**workspaces.json útvonalat mindkét configban**. Ne a másik config
fájljára mutass: ilyenkor a plugin a `Vault.configDir`-ből építi fel a
natív útvonalat, így minden profil a saját `workspaces.json`-át írja,
és a kettőt a közös `.workspace-sync/` snapshotjai kötik össze.

A snapshotok `builtOnConfigDir` mezője alapján a plugin eredendően
blokkolja az azonos platformon, de más configból származó betöltést
(kontamináció ellen). **A jelen build két asztali profil között
engedélyezi az átjárást** (`.obsidian` ↔ `.light`) — feltéve, hogy
mindkét oldalon ez a build van telepítve —, de továbbra is blokkolja
a mobilon (`builtOnPlatform: "mobile"`) épített snapshotot desktopon,
és a `.obsidian-mobile` configból származót is.

Gyakorlatban: ments workspace-et az egyik desktop configban, zárd be az
Obsidiant, nyisd meg a másik configot — a változás betöltődik. Tehát
mindkét configban `workspacesJsonPath: ""`, a `sharedStorePath` pedig
ugyanaz maradjon.

A megosztott mappa, ahol a kész snapshot-ok és a keret-fájl is él,
mindkét esetben ugyanaz — a vault gyökerében van (a neve az, amit a
**megosztott keret-fájl útvonalánál** beállítasz, lásd fent), nem egy
config mappa belsejében, tehát a vault-szinkronod (Git, Obsidian Sync,
iCloud, Syncthing, stb.) ugyanúgy átviszi mindkét platformra, mint
bármelyik más fájlt.

### Keret importálása

Minden, ami egy workspace-ben van, a megnyitott tab-okat kivéve — a
bal/jobb oldali sidebar-ok és a ribbon — az a "framework" (keret). Ezt
egy, a vault-odban már létező fájlból választod ki, platformonként
egyet:

1. Mindegyik platformon állítsd be Obsidiant úgy, hogy a ribbon és a
   sidebar elemei pontosan úgy nézzenek ki, ahogy szeretnéd, hogy
   mindenhol kinézzenek — ez a "kívánt" állapot, amit keretként
   szeretnél használni. Ehhez nem kell külön semmit "elmenteni":
   Obsidian mindig kiírja a legutóbbi sessionödet a `workspace.json`-ba
   desktopon, illetve a `workspace-mobile.json`-ba mobilon — tehát
   amint a layout jónak néz ki a képernyőn, az a fájl már tartalmazza
   azt.
2. Használd a **"Pick file (desktop)"** / **"Pick file (mobile)"**
   gombokat a Settings fülön — ezek csak a pontosan ilyen nevű fájlokat
   listázzák, tehát nincs esély arra, hogy rossz fájlt válassz.

Mindkét keret együtt tárolódik a
`<vault>/.workspace-sync/frameworks.json`-ban (vagy ahová a megosztott
keret-fájl útvonalat beállítottad, lásd fent).

---

## Korlátozás

### Fájlátnevezés a fő tab-csoportban (main)

Ha egy olyan jegyzetet nevezel át, amely egy mentett workspace fő
tab-csoportjában van megnyitva, a plugin automatikusan átírja az új
fájlnevet mindhárom érintett fájlban — `workspaces.pc.json`,
`workspaces.mobile.json`, és a natív `workspaces.json` — abban a
pillanatban, ahogy Obsidian jelzi az átnevezést. Nincs szükség
manuális beavatkozásra.

A plugin emellett **azonnal, szinkronban frissíti a core Workspaces
plugin memóriában lévő registryjét** is. Erre azért van szükség, mert
a workspace-re való átváltás innen tölt, nem a lemezes JSON-ból —
enélkül a közvetlenül átnevezés utáni váltás üres tabot eredményezett
(a régi elérési úttal), még akkor is, ha a fájlok már az új nevet
tartalmazták.

Ha az Obsidian egy átnevezés során mégis nullázza egy elmentett tab
`file` mezőjét (és csak a `title`-t hagyja meg az új névvel), a plugin
induláskor — és közvetlenül a rename eseménynél is — a cím alapján
visszaállítja a fájlútvonalat mind a lemezes JSON-okban, mind a
memóriában lévő registryben. Csak egyértelmű fájlnévre avatkozik közbe.

**A sidebar-ban megnyitott fájlokat a plugin nem figyeli.** Ha egy
bal vagy jobb oldali sidebar-panelben rögzített fájlt nevezel át, a
plugin nem patcheli át. A sidebar-elrendezés az importált
framework-fájlból érkezik, nem az élő workspace-állapotból — tehát ha
egy sidebar-ba kitűzött fájlt átneveztek, a frameworköt kell
frissíteni: rendezd el újra a sidebar-t a kívánt állapotba, majd
importáld újra a **"Pick file (desktop)"** / **"Pick file (mobile)"**
gombokkal a Settings fülön.

### Split tab-csoportok és mobil szinkronizálás

A split tab-csoport elrendezések (Split right, Split down) mind a desktop, mind a tablet snapshot-ban megmaradnak — a teljes split struktúra érintetlenül kerül be a `workspaces.pc.json`-ba és a `workspaces.mobile.json`-ba egyaránt. A tablet natívan támogatja a split view-t az Obsidianban, ezért nem történik flatten.

**Csak telefonon:** az Obsidian mobil app telefonokon nem támogatja a split tab-csoportokat a fő területen. Ha egy workspace-t telefonon mentesz, a natív `workspaces.json`-ban az a workspace flat tab-sorként szerepel. Amikor a plugin ebből a fájlból építi újra a snapshot-okat, a split struktúra elvész arra a workspace-re. A split-ek megőrzéséhez desktopon vagy tableten mentsd a workspace-t, ne telefonon.

### Workspace-mentések és szerkezeti változások

Mivel nincs event listener, ami session közben figyelné a
változásokat, minden módosítást — workspace mentése, új létrehozása,
törlése — csak az időszakos újraépítés vesz észre (alapértelmezetten
30 másodpercenként). Ha módosítasz valamit, és ezen az ablakon belül
zárod be Obsidiant, az esetleg nem fog megjelenni a snapshot-fájlokban
addig, amíg a következő időszakos újraépítés le nem fut, bármelyik
platformon is történjen ez meg legközelebb. Használd a **"Sync now"**-t
(Settings > Frameworks) közvetlenül egy módosítás után, ha biztos
akarsz lenni benne, hogy az azonnal átkerül.

**A tab-változások szinkronizálásához szükséges a "Save workspace"
parancs futtatása (core Obsidian parancs).** Az Obsidian nem írja
folyamatosan vissza a megnyitott tab-ok állapotát a
`workspaces.json`-ba — egy workspace-bejegyzés csak akkor frissül ott,
ha expliciten elmented. A mi pluginunk időszakos újraépítése ebből a
fájlból olvas, tehát ha megnyitsz egy új tabot, de nem mentesz, a
snapshot még a régi tab-állapotot fogja tartalmazni. A helyes
folyamat: új tab megnyitása → "Save workspace" → (a plugin 30
másodpercen belül felveszi, vagy azonnal a "Sync now"-val) → push.

Ez fejlesztői döntés, nem technikai korlát, amin könnyen lehetne
segíteni. Egyes pluginok (pl. Workspaces Plus) kínáltak
"auto-save workspace-váltáskor" funkciót, de ha a mentés a háttérben,
automatikusan történik, a user elveszíti az irányítást afelett, hogy
mi kerül a `workspaces.json`-ba — egy véletlenszerű állapot
(átszervezés közben, félig bezárt tab-okkal) csendben kiíródhat, és
átkerülhet a másik platformra is. A "Save workspace" mint tudatos,
explicit aktus megtartása ezt elkerüli.

---

## Kizárt workspace-ek

Settings > Excluded Workspaces — azok a nevek, amikhez a plugin sosem
nyúl a snapshot-ok újraépítésekor.

Ezek tipikusan azok a workspace-ek lesznek, amiknek saját, eltérő
ribbon és sidebar beállítása kell egy speciális esethez — pl. egy
külön elrendezés kereséshez, kutatáshoz, íráshoz, vagy egy workspace,
amit több külső monitorhoz állítottál be. Ezekben a workspace-ekben a
fő szempont az, hogy a sidebar/ribbon szerkezete sértetlen maradjon az
adott platformon, nem az, hogy melyik fájl van megnyitva a platformok
között szinkronban.

**A kizárás mellékhatása: a fő tab-csoport (main) sem szinkronizálódik.**
A kizárás egy workspace-en belül mind-vagy-semmi — nincs olyan
beállítás, hogy a megnyitott tab-okat szinkronizáljuk, miközben a
sidebar-t mégis érintetlenül hagyjuk. Egy workspace kizárása teljesen
kihagyja minden jövőbeli snapshot-újraépítésből. Tehát természetesen
egy kizárt workspace-ben a megnyitott fájlok sem kerülnek át desktop
és mobil között — kizárólag az adott workspace szerkezete van védve az
adott platformon.

**Ez teljesen manuális.** A plugin önmagától nem tudja felismerni, hogy
"ennek a workspace-nek speciális sidebar-ja van, hagyjuk békén" — nincs
erre semmilyen automatikus heurisztika, és nem is kellene lennie, mert
ez user-intent kérdés (melyik workspace-eknek kell követnie a közös
keretet, és melyiknek szabad szándékosan eltérnie), nem egy mintázat,
amit a plugin a layout-ból kikövetkeztethetne. Ha hónapokkal később
felvesz egy új workspace-t, aminek saját sidebar/ribbon kell, azt
neked kell kizárnod — a plugin nem fogja észrevenni, és nem fog
rákérdezni.

Egy workspace hozzáadása vagy eltávolítása a kizárt listából a
Settings fülön azonnali újraépítést indít mindkét snapshot-fájlra.
Amikor egy workspace-t felveszel a kizárt listára, a bejegyzése
automatikusan törlődik mindkét snapshot-fájlból ugyanabban az
újraépítésben — tehát ha a sidebar/ribbon-ját korábban már felülírta
egy framework-build, a szennyezett bejegyzés azonnal kitakarításra
kerül. A workspace saját, érintetlen natív állapota marad meg a
diszken, és ez az állapot kerül megőrzésre a továbbiakban.

---

## Parancsok

A legtöbb művelet a Settings fülön gombként él. A Command Palette csak
azt listázza, amihez nincs egy-kattintásos Settings-megfelelő, plusz
az egyetlen, leggyakrabban használt műveletet (gyors, billentyűzetes
eléréshez) — szándékosan rövidre fogva, hogy egy új user ne ütközzön
bele egy csomó számára ismeretlen parancsba.

| Parancs | Mit csinál |
|---|---|
| Sync now | Azonnal újraépíti mindkét snapshot-fájlt. Megegyezik a Settings-ben lévő "Sync now" gombbal — ugyanaz a név, ugyanaz a művelet, csak a Command Palette-ből is elérhető. |
| Reload frameworks from shared file | Újra beolvassa a megosztott frameworks.json-t, anélkül hogy újra kellene indítani Obsidiant. |
| Workspace tab tartalom keresése | Keresési inputot nyit az aktív workspace-ben megnyitott markdown tab-ok tartalmában. Lásd alább. |
| [Debug] Reload core Workspaces registry | Kézzel újraalkalmazza a legutóbb betöltött snapshot-ot Obsidian core Workspaces registry-jébe, újraindítás nélkül. Kizárólag hibakereséshez — nincs Settings UI megfelelője. |
| Load recent workspaces | Megnyit egy a .workspace-sync\recents.json file-ban nyilván tartott listát az utolsó 10 legutóbb használt workspace-ről (időbélyeg szerint csökkenő sorrendben, a legfrissebb felül). Kattintásra betölti az adott workspace-t a core Workspaces pluginon keresztül. Ez csak visszajelzés és gyors navigáció — a rögzítés automatikusan történik minden workspace-belepéskor, függetlenül a "Sync now"-tól. |
---

## Workspace tab tartalom keresése

A **Workspace tab tartalom keresése** parancs teljes szöveges keresést tesz lehetővé az aktív workspace-ben jelenleg megnyitott tab-ok fájljaiban — anélkül, hogy a fájlneveket kézzel kellene felsorolni.

### Hogyan működik

1. A parancs futtatásakor a plugin összegyűjti az aktív workspace összes megnyitott markdown tab-ját. A deferred (háttérbe töltött, dormant) tab-ok előbb betöltődnek, hogy a fájlelérési útjaik biztosan elérhetők legyenek.
2. Egy kis beviteli modal nyílik meg. Írj be egy keresőkifejezést — sima szöveget vagy regex kifejezést. Több feltétel egyidejű kereséséhez használj `|` elválasztót (pl. `\bwork\b|project|opera`). Nyomj **Enter** a megerősítéshez, vagy **Escape** a megszakításhoz.
3. Az Obsidian beépített Search panelje megnyílik egy előre felépített query-vel, amely az összegyűjtött fájlokra szűkíti a találatokat, és tartalmazza a beírt keresőkifejezést. A teljes query a vágólapra is kerül, hogy szükség esetén tovább szerkeszthesd.

Ha az aktuális workspace-ben nincs egyetlen megnyitott markdown tab sem, értesítés jelenik meg, és a keresés nem indul el.

### Mire jó ez

Egy mentett workspace jellemzően egy fókuszált kontextus — egy projekt, egy kutatási téma, egy írói session. A keresési parancs lehetővé teszi, hogy pontosan ebben a kontextusban keress, anélkül hogy ismernéd a fájlneveket, vagy manuálisan kelljen mappa-alapú keresési szűrőt beállítani. Kiegészíti a workspace tab-szinkron funkcióját: a tab-okban gondosan összeválogatott fájlok egyben a keresés hatókörét is megadják.

### Megjegyzések

- Csak a **gyökér-szintű** tab-ok (a fő tab-csoport és annak split-jei) kerülnek a hatókörbe. A sidebar panelek nem.
- Csak **markdown fájlok** kerülnek bele. Canvas, PDF és web viewer tab-ok nem.
- A keresési query egy `file:` regex szűrőt és egy tartalom-regex feltételt kombinál. Ha a keresőkifejezésed perjelet (`/`) tartalmaz, az automatikusan escape-elődik.
- A query az `obsidian://search?query=...` URI-n keresztül kerül az Obsidian Search core pluginhoz, ami megnyitja vagy fókuszba hozza a Search panelt.

---

## Fejlesztés

```bash
npm install
npm run dev      # watch mode, esbuild
npm run build    # type-check + production build
```

Másold a `main.js` és `manifest.json` fájlokat a vault-od
`.obsidian/plugins/workspace-sync/` mappájába (vagy a saját config
mappád megfelelő helyére).

---

## Workspace-specifikus kurzor pozíció memória

A plugin megjegyzi és visszaállítja a scroll pozíciót és a szövegkurzort azokban a markdown fájlokban, amiket egy workspace-ben megnyitsz. Ha hetekkel később visszatérsz egy workspace-be, a fájlok pontosan azon a soron nyílnak meg, ahol legutóbb jártál — nem a tetején.

### Hogyan működik

- **Mentés:** a plugin reaktív módon rögzíti az éppen aktív (fókuszált) tab pozícióját — scroll eseményekre és minden tab-váltáskor — polling helyett. Ez elkerüli a korábbi polling-alapú implementációk CPU-terhelését és görgetési akadozását. Workspace-váltáskor az aktuális workspace összes felhalmozott pozícióját kiírja a `.workspace-sync/scroll-positions.json` fájlba (ugyanabba a megosztott mappába, ahol a `workspaces.pc.json` és `workspaces.mobile.json` is él), workspace neve és **leaf ID** szerint rendezve.
- **Visszaállítás:** amikor egy fájl megnyílik (`file-open` esemény), vagy két tab között váltasz (`active-leaf-change` esemény), a plugin a leaf saját ID-ja alapján keresi meg a mentett pozíciót. Ha talál ilyet, rövid várakozás után visszaállítja mind a scroll pozíciót, mind a kurzort — ugyanazt a mechanizmust (`setEphemeralState`) használva, amelyet maga az Obsidian is használ belül.
- **Hatókör:** a pozíciók workspace-enként vannak tárolva. Ugyanaz a fájl, ha két különböző workspace-ben van megnyitva, két független mentett pozícióval rendelkezhet.
- **Duplikált tab-ok:** ha ugyanaz a fájl egyszerre két tabban is meg van nyitva, mindkét tab önállóan tárolja a saját scroll pozícióját és kurzorát. Az Obsidian minden tabhoz stabil belső ID-t rendel (ez látható a `workspaces.json`-ban is); a plugin ezeket az ID-kat használja tárolási kulcsként, tehát ha két tab között váltasz, amelyek ugyanazt a fájlt mutatják, mindkét tab a saját utolsó pozícióját kapja vissza — nem az egyik tab pozícióját alkalmazza a másikra.
- **Elavult bejegyzések törlése:** ha egy tabot kivesznek egy workspace-ből, a pozíció bejegyzése automatikusan törlődik — nincs szükség manuális beavatkozásra. A nem mentett tabok (megnyitottak, de "Save workspace"-szel nem rögzítettek) sem kerülnek bele a `scroll-positions.json`-ba.

### Mi kerül mentésre és mi nem

- **Csak azok a fájlok kerülnek mentésre, amiket ténylegesen megnyitsz.** Ha egy workspace-nek öt tabja van, és egy session alatt csak háromra kattintasz rá, csak azok háromnak a pozíciója mentődik. A másik kettőhöz a plugin nem nyúl — ha volt korábban elmentett pozíciójuk, az megmarad; ha nem volt, a fájl azon a pozíción nyílik meg, ahová az Obsidian helyezi (jellemzően a tetején).
- **Csak markdown fájlok kerülnek mentésre.** A sidebar panelek, web viewer tabok, PDF tabok és canvas tabok nem tartoznak ide.

### Együttműködés kurzor-követő pluginokkal

Ha a [Remember Cursor Position](https://github.com/dy-sh/obsidian-remember-cursor-position) plugint vagy annak forkját, a [Cursor Navigator](https://github.com/MaleleStudySpace/cursor-navigator)-t is használod ezzel párhuzamosan, mindkettő ugyanarra a `file-open` eseményre hallgat, és mindkettő `setEphemeralState`-et hív. Amelyik utoljára fut le, az érvényesül. Ez a plugin szándékosan **400 ms** késleltetéssel állítja vissza a pozíciót — ez hosszabb, mint a Remember Cursor Position maximálisan beállítható 300 ms-es késleltetése — ezért ez a plugin workspace-specifikus pozíciója mindig felülírja a kurzor-követő plugin által beállítottat, azoknál a fájloknál, amelyek egy mentett workspace-ben szerepelnek.

**A gyakorlatban, ha egyáltalán használsz workspace-eket, szinte mindig ez a plugin pozíciója érvényesül.** Az Obsidianban nincs workspace-en kívüli állapot — mindig valamelyikben vagy. Ez azt jelenti, hogy a Remember Cursor Position / Cursor Navigator csak akkor lép valóban működésbe, ha nulla mentett workspace-ed van, vagy olyan fájlt nyitsz meg, amely soha nem volt egyetlen mentett workspace-ben sem.

Nem kell eltávolítani egyik plugint sem. Zavartalanul megférnek egymás mellett — de ha következetesen workspace-eket használsz, a kurzor-követő plugin nagyrészt feleslegessé válik, és nyugodtan kikapcsolható.
