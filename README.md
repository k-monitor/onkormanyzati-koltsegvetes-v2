# Önkormányzati költségvetés vizualizáció 2.0+

_KöKö: Közérthető Költségvetés_

Egy KöKö létrehozása ától cettig számos elemből áll. Alább a keretrendszer telepítésének részleteit olvashatod. Amennyiben az ezen túli feladatokról olvasnál, nyisd meg a [Wiki oldalt](https://github.com/k-monitor/onkormanyzati-koltsegvetes-v2/wiki/K%C3%B6z%C3%A9rthet%C5%91-K%C3%B6lts%C3%A9gvet%C3%A9s-%E2%80%90-%C3%ADgy-kezdj-neki!). Gyakorlati útmutatóként ajánljuk [Balla Imre írását](https://ballaimre.hu/2024/07/11/koltsegvetes-kozerthetoen/) is!

Az oldal alapja a [StartBootstrap / Creative](https://github.com/BlackrockDigital/startbootstrap-creative) sablon, illetve az [önkormányzati költségvetés vizualizáció v1.x](https://github.com/k-monitor/onkormanyzati-koltsegvetes-v1).

_Copyright &copy; 2025 K-Monitor_

---

## Változások korábbi verzióhoz képest

- minimum Node verzió: v12 -> v22
- yarn -> pnpm
- `src/favicon.png` -> `static/assets/img/favicon.png` (a program automatikusan átmozgatja)
- az admin felületet build-elni kell indítás előtt: `cd admin && pnpm i && cd .. && pnpm build:admin && pnpm admin`
- `ADMIN_PORT` -> `PORT`

## Beüzemelés

A weboldal a Nuxt keretrendszeren alapul, ami a forrásfájlokból egy optimalizált weboldalt generál.

A beüzemelés lépései:

1. Telepíts Node.js-t (legalább v20) és PNPM-et, ezek adják az alapvető környezetet a projekthez.
1. A projekt mappájában futtasd le a `pnpm install` parancsot, ez letölti a szükséges csomagokat a `node_modules` mappába.
1. Másold be az önkormányzattól kapott XLSX fájlt az `input` mappába, `budget.xlsx` néven.
1. Futtasd le a `pnpm new-config` parancsot, ez legenerálja az `input/config.xlsx` fájlt, melynek tartalma részben függ a `budget.xlsx`-től.
1. Töltsd ki a `config.xlsx` fájlt, ez tartalmazza a weboldal beállításait és szövegeit.
1. Ellenőrizd, hogy az alábbiakban bemutatott XLSX fájlok mind jelen vannak-e az `input` mappában, és mindegyiknek megfelelő-e a formátuma.
1. A projekt mappájában futtasd le a `pnpm prepare` parancsot, ez az `input` mappában levő fájlokban rejlő adatokat átalakítja a vizualizációnak megfelelő formátumra. A generált adatfájlok az `src/data` mappába kerülnek, a weboldal fejlesztésekor és generálásakor innen lesznek kiolvasva.
1. A projekt mappájában indítsd el a `pnpm dev` parancsot, mely egy lokális webszervert nyit. Ezután a http://localhost:8080/ címen meg tudod tekinteni a weboldal előnézetét. Ahogy módosítod a fájlokat, az előnézet is frissülni fog. A programot a `Ctrl+C` kombinációval lehet leállítani.
1. A weboldal legenerálásához használd a `pnpm build` parancsot. (Ez lefuttatja a `prepare` szkriptet is.) A kész weboldal a `dist` mappába kerül, ennek tartalmát kell a webszervereddel hosztolnod.
1. A kereső naplózás funkciójához szükség van telepített PHP interpreterre is, valamint a következő parancs lefuttatására a hosztolt mappában: `touch search.log && sudo chown www-data:www-data search.log`. A `search.log` fájlt érdemes publikusan elérhetetlenné tenni (ld. `static/.htaccess`). Ha erre a naplózó funkcióra nincs szükség, a `track-search.php` fájlt ajánlott törölni a webszerverről.

## Beüzemelés almappába

Ha az oldalt egy meglévő honlap aloldalaként szeretnénk hosztolni, akkor a genenárálást ennek megfelelően kell megtenni. Az alábbi parancsban a `KOKO_DIR` változó értékének a kívánt almappa nevét kell megadni:

```bash
export KOKO_DIR=kv; NUXT_APP_BASE_URL=/$KOKO_DIR/ pnpm build; mv dist temp; mkdir -p dist; mv temp dist/$KOKO_DIR
```

Ekkor a generált weboldal a `dist/$KOKO_DIR`-be kerül. Az alábbi paranccsal lehet tesztelni:

```bash
pnpx live-server dist --open=$KOKO_DIR
```

## Mappastruktúra

- **admin/** - Ebben a mappában van definiálva az admin felület, ami egy külön webalkalmazás. (Használata opcionális.)
- **dist/ (generált)** - Ebbe a mappába generálja a Nuxt a kész weboldalt.
- **input/** - Ebbe a mappába kell helyezni az input adatokat.
- **scripts/** - Ebben a mappában segédszkriptek vannak.
- **src/** - A weboldal forrásfájljai.
- **static/** - A weboldal statikus fájljai, amik a generálási folyamat során érintetlenül át lesznek másolva a kimeneti mappába. Ezen belül lehet elhelyezni a képeket és videókat.

## Adatok

A vizualizáció az alábbi adatfájlokból dolgozik:

- **input/budget.xlsx** - A vizualizáció adatainak forrása.
- **input/config.xlsx** - A weboldal beállításai és szövegei.
- **input/tags.xlsx** - A kereső által használt címkehalmazok.
- **src/data/config.js** - A weboldal beállításai, szövegei.
- **src/data/data.json (generált)** - A vizualizáció adatai, előkészítve.
- **src/data/functions.tsv (generált)** - A funkcionális kategóriák fa struktúrája.
- **static/data/milestones.json (generált)** - A fejlesztések leírásai, előkészítve.
- **src/data/tags.json (generált)** - A kereső által használt címkehalmazok, előkészítve.
- **src/data/tooltips.json (generált)** - Az egyes kategóriákhoz tartozó tooltip-ek szövegei, előkészítve.

### Markdown formátum

Az alábbiakban bemutatott input fájlokban helyenként támogatott a Markdown formátum használata. Ez azt jelenti, hogy az egyszerű szöveghez hozzáadhatók a Markdown nyelv speciális karakterei és szerkezetei, annak érdekében, hogy a szöveg végül a honlapon formázottan jelenjen meg. A KÖKÖ által támogatott Markdown jelölések és formázások az alábbiak:

| Input (Markdown szöveg)                                              | Output (honlapon megjelenő formázott szöveg)                       |
| -------------------------------------------------------------------- | ------------------------------------------------------------------ |
| `A **második** szó félkövér lesz.`                                   | A **második** szó félkövér lesz.                                   |
| `A _második_ szó dőlt lesz.`                                         | A _második_ szó dőlt lesz.                                         |
| `Itt egy [linket](https://www.markdowntutorial.com/) helyeztünk el.` | Itt egy [linket](https://www.markdowntutorial.com/) helyeztünk el. |
| <code>- Ez<br>- egy<br>- lista</code>                                | <ul><li>Ez</li><li>egy</li><li>lista</li></ul>                     |
| <code>1. Ez pedig<br>1. egy számozott<br>1. lista</code>             | <ol><li>Ez pedig</li><li>egy számozott</li><li>lista</li></ol>     |

A listák esetében fontos, hogy az első listaelem előtt és az utolsó listaelem után legyen 1-1 üres sor.

### input/budget.xlsx

Az általános KGR rendszer importja. A munkafüzet több munkalapból állhat, melyek elnevezése a következő alakú lehet: `ÉVSZÁM <TÍPUS>` vagy `ÉVSZÁM_<TÍPUS>`, ahol a `<TÍPUS>` helyén `BEVÉTEL`, `BEVETEL`, `KIADÁS` vagy `KIADAS` állhat (a kis- és nagybetűk nincsenek megkülönböztetve). Az `ÉVSZÁM` tetszőleges szöveg lehet, nem csak számjegyek.

A munkalapoknak 2 formátumát ismeri a program. Az egyik az elmúlt évekre vonatkozik, a másik a prognózisokra. A bevételi és kiadási oldal adott éven belül azonos formátumú. Prognózisok esetében a funkcionális bontást nem tartalmazza az input.

#### Elmúlt évekre vonatkozó formátum

Az ilyen munkalapokon megtalálható a mátrix, vagyis nem csak közgazdasági bontásban vannak az adatok, hanem funkcionális bontásban is. Elvárt formátum:

- 1\. sor: lényegtelen
- 2\. sor: a 4. (D) oszloptól kezdve funkcionális kategóriák `<AZONOSÍTÓSZÁM> <ELNEVEZÉS>` formában. Az elnevezés lényegtelen. A programnak csak az azonosítószám kell, amit szóközzel kell elválasztani a többi adattól, pl.: _"042120 Mezőgazdasági támogatások"_. A program csak azokat az oszlopokat veszi funkcionális kategóriának, amelyek fejléce számmal kezdődik, így a 3. (C) oszlop és a funkcionális blokk közé beszúrt egyéb oszlopokat (pl. az alább leírt `AHT` oszlopot) figyelmen kívül hagyja.
- 3\. sortól kezdve:
    - 1\. oszlop: egy legalább kétjegyű számot kell tartalmaznia ahhoz, hogy a program az adott sort adatsornak vegye és feldolgozza, noha e cella értéke nem lesz másra használva (így kézileg hozzáadott soroknál megadható akár `99` is).
    - 2\. oszlop: közgazdasági kategória elnevezése és kiegészítő információi.
        - A cellákban szerepelnie kell a kategória azonosítójának, `(B123)` vagy `(K123)` formában. Ezek az azonosítók egymással hierarchiában vannak: egy `Bx` azonosító gyermekei a `Bx` prefixű, eggyel több számjegyű azonosítók, ÉS a `Bx` azonosítójú, _"ebből:"_ kezdetű kategóriák. Előfordul, hogy a szintek között nem egy, hanem két számjegy különbség van.
        - Az azonosítóknál az `FH` és `FT` prefix is engedélyezett, melyek 1 számjegyes szintje a Mérleg ábrán fog megjelenni, középen, zöld színnel.
        - A cellában opcionálisan szerepelhet egy összegképlet, de ezt a program nem használja, és ki is fogja vágni.
        - Példa: _"Működési célú támogatások államháztartáson belülről (=07+...+10+21+32) (B1)"_
    - 3\. oszlop: az adott közgazdasági kategóriához tartozó összeg
    - 4\. oszloptól kezdve: az adott közgazdasági (sor) és funkcionális (oszlop) kategóriához tartozó számérték.
    - A számértékből beolvasáskor a `,` és szóköz karakterek eltávolításra kerülnek.

#### AHT oszlop (opcionális)

A munkalapok tartalmazhatnak egy `AHT` oszlopot is, melyben az egyes tételek államháztartási azonosítója (AHT kód) szerepel. Ezt az idősor ábra használja: a közgazdasági azonosítók (pl. `K110104`) a tétel költségvetésen belüli _helyét_ kódolják, ezért minden be- és kiszúrás átszámozza őket, a nevek pedig évek között változhatnak — az AHT kód viszont a tételnél marad, így ez alapján az évek közt biztonságosan összepárosíthatók a tételek. Formátum:

- Az `AHT` oszlop fejlécében (az első 3 sor bármelyikében) pontosan az `AHT` szöveg kell, hogy szerepeljen. A program a fejléc alapján keresi meg, tehát az oszlop bárhol lehet.
- Az adatsorokban a tétel AHT kódja szerepel, jellemzően 6 számjegy (pl. `000110`). Ha a cella számként van formázva, a program visszapótolja a levágott kezdő nullákat.
- A kód nem kötelező minden sorban (a felsőbb, összesítő szinteken jellemzően nincs is), viszont egy munkalapon belül egyedinek kell lennie. Ismétlődés esetén a program figyelmeztet, és az első előfordulást használja.

Az oszlop beolvasása csak akkor történik meg, ha a `config.xlsx`-ben a `timeseries.aht` beállítás értéke `1`, egyébként a program a szokásos (AHT nélküli) formátumot olvassa. Részletek: [Idősor](#idősor).

#### Prognózisra vonatkozó formátum

Az ilyen munkalapokról hiányzik a funkcionális bontás. A formátum hasonló az előbbiekben leírtakhoz, az alábbi módosításokkal:

- 1.-3. sor: lényegtelen
- a közgazdasági kategóriák bontása a 4. sortól kezdődik

### input/config.xlsx

Ez a fájl írja le a weboldal beállításait és szövegeit. A szerkeszthető oszlopokat sárgás szín jelöli.

Ez a fájl a `budget.xlsx` alapján van generálva, a "tooltips <ÉVSZÁM>" munkalapok az aktuális költségvetésben szereplő kategóriákat tartalmazzák.

#### A "config" munkalap formátuma:

- az 1. sor a fejléc, melynek első 2 eleme kötelezően "key" és "value"
- a 2. sortól kezdve kulcs-érték párok, magyarázattal:
    - 1\. oszlop: kulcs, mely azonosítja a beállítást/szöveget a program számára
    - 2\. oszlop: testreszabható érték, bizonyos esetekben a Markdown formátum támogatott (ez a magyarázatban jelezve van)
    - 3\. oszlop: magyarázat
- A `welcome` alatti (pl.: `welcome.title`) beállítások értékei felülírhatók kiválasztott évek esetében. Például a `welcome.titles.2025` kulcsú sor hozzáadása 2025 esetében a megadott értéket használja, míg az összes többi évben a `welcome.title` sor értékét.
    - A sorfelülírások:
        - `welcome.title` -> `welcome.titles.[év]`
        - `welcome.leftBlock` -> `welcome.leftBlocks.[év]`
        - `welcome.rightBlock` -> `welcome.rightBlocks.[év]`
        - `welcome.aboveSignature` -> `welcome.aboveSignatures.[év]`
        - `welcome.name` -> `welcome.names.[év]`
        - `welcome.role` -> `welcome.roles.[év]`

#### A "tooltips <ÉVSZÁM>" munkalapok formátuma:

- az 1. sor a fejléc, a cellák értéke nincs megkötve
- a 2. sortól kezdve kulcs-érték párok, magyarázattal:
    - 1\. oszlop: funkcionális/közgazdasági kategória azonosító (funkcionális bontásnál egy természetes szám, közgazdasági bontásnál a `B123` vagy a `K123` alakú azonosító)
    - 2\. oszlop: funkcionális/közgazdasági kategória megnevezése
    - 3\. oszlop: testreszabható súgószöveg az adott kategóriához

#### A "milestones" munkalap formátuma:

- az 1. sor a fejléc, melynek oszlopai kötelezően (a sorrend mindegy):
    - "nodeId"
    - "year"
    - "imageFile"
    - "videoFile"
    - "title"
    - "descriptionInMarkdown"
    - "tags"
    - "pos"
    - "onlyOnMap"
- a 2. sortól kezdve a fejlesztések adatai:
    - "nodeId" oszlop: azon kategória azonosítója, amelyhez ez a fejlesztés tartozik (funkcionális bontásnál egy természetes szám, közgazdasági bontásnál a `B123` vagy a `K123` alakú azonosító). Több azonosító is megadható, vesszővel elválasztva. Opcionális.
    - "year" oszlop: azon év, amelyhez a fejlesztés tartozik
    - "imageFile" oszlop: a fejlesztéshez tartozó képfájl elérési útvonala vagy URL-je (linkje)
    - "videoFile" oszlop: a fejlesztséhez tartozó videó (opcionális), ami egy MP4 fájlra kell mutasson
    - "title" oszlop: a fejlesztés megnevezése, minél rövidebb, annál jobb
    - "descriptionInMarkdown" oszlop: a fejlesztés rövid leírása, Markdown formátum támogatott
    - "tags" oszlop: a fejlesztés címkéi, vesszővel elválasztva
    - "pos" oszlop: opcionális, itt adható meg térképes koordináta (hosszúság és szélesség vesszővel elválasztva), pl.: `47.673333, 19.0725`. Ez ilyen formátumban egyszerűen másolható a [google térképek](https://www.google.com/maps/)-ből a kiválasztott pozíción jobb egérgombbal kattintva megnyíló menüből.
    - "onlyOnMap" oszlop: opcionális, ha itt `1` érték van megadva, akkor a fejlesztések szekcióban nem jelenik meg, csak a térképen

#### A "functions munkalap formátuma:

A funkcionális kategóriák fa struktúráját írja le.

- az 1. sor a fejléc, melynek oszlopai kötelezően (a sorrend mindegy):
    - "id"
    - "name"
    - "parent"
- a 2. sortól kezdve a funkcionális kategóriák definíciói
    - "id" oszlop: a kategória azonosítója, egész szám
    - "name" oszlop: a kategória megnevezése
    - "parent" oszlop: a szülő kategória azonosítója, egész szám. Ha nem létező definiált kategóriára mutat, akkor az aktuális kategória a gyökérbe kerül.

### input/tags.xlsx

A kereső funkciónak 4 címkehalmazra van szüksége:

- bevételi oldal, közgazdasági bontás
- bevételi oldal, funkcionális bontás
- kiadási oldal, közgazdasági bontás
- kiadási oldal, funkcionális bontás

Ezeket az adatokat a `tags.xlsx`-ben, egyetlen munkalapon (az elsőn!) kell megadni, az alábbi szerkezetben:

- az 1. sor opcionálisan lehet fejléc
- további sorok:
    - 1\. oszlop az oldalt jelöli: `expense` (kiadás) vagy `income` (bevétel)
    - 2\. oszlop a bontást jelöli: `econ` (közgazdasági) vagy `func` (funkcionális)
    - 3\. oszlop a kategória azonosítót tartalmazza: funkcionális bontásnál egy természetes szám, közgazdasági bontásnál a `B123` vagy a `K123` alakú azonosítókat használni. A cellában az azonosító után opcionálisan szerepelhet egy szóköz után a kategória elnevezése is a szerkesztést segítendő, de ezt a program nem fogja olvasni.
    - 4\. oszlop tartalmazza a címkéket: vesszővel, és opcionálisan még szóközzel is elválasztott kifejezések

### src/data/functions.tsv (generált)

Tartalma a config.xlsx "functions" munkalappal ekvivalens, fejléc sor nélkül.

### src/data/data.json (generált)

Ezt a fájlt a `budget.xlsx` tartalmából generálja a `prepare-data.js` szkript. Ez a fájl tartalmazza a több éves költségvetési adatokat az alábbi struktúrában:

```json
{
	"<évszám>": {
		"expense": {
			"econ": { ... },
			"func": { ... }
		},
		"income": {
			"econ": { ... },
			"func": { ... }
		}
	},
	...
}
```

Az `expense` mező a kiadások, az `income` a bevételek adatait tartalmazza. Az `econ` a közgazdasági, míg a `func` a funkcionális bontásban írja le az adatokat. Mindkét bontás 1-1 gyökér node-ot tartalmaz. A node-ok struktúrája:

```json
{
	"id": 123,
	"name": "...",
	"value": 12345678,
	"children": [ ... ]
}
```

- **id** - A kategória azonosítója, funkcionális kategória esetén természetes szám, közgazdasági kategóriáknál `B123` vagy `K123` alakú azonosító.
- **name** - A kategória elnevezése.
- **value** - Az adott node-hoz tartozó összeg.
- **children** - Gyerek node-ok tömbje.
- **aht** - A tétel államháztartási azonosítója. Csak akkor kerül a fájlba, ha a `timeseries.aht` beállítás be van kapcsolva, és a `budget.xlsx`-ben ki van töltve az `AHT` oszlop az adott sorban.

### static/data/milestones.json (generált)

Ezt a fájlt a `milestones.xlsx` tartalmából generálja a `prepare-milestones.js` szkript. Ez a fájl tartalmazza a _Fejlesztések_ szakasz tartalmát.

A fájlt statikusan hosztoljuk, javascript-be bundle-ölés helyett, hogy nagy számú objektum esetén se terhelje le a build-et.

Formátuma JSON, struktúra:

```json
{
	"milestones": {
		"fejl-1": {
			"year": 2018,
			"picture": "...",
			"title": "...",
			"description": "...",
			"vid": "..."
		},
		...
	},
	"rels": {
		"2018": {
			"K123": "fejl-1",
			...
		},
		...
	}
}
```

A `milestones` objektumban a kulcsok a fejlesztés azonosítók, az érték pedig egy objektum az alábbi mezőkkel:

- `year`: évszám (amelyikhez a fejlesztés tartozik)
- `picture`: a képfájl elérési útvonala
- `title`: fejléc
- `description`: leírás

A `rels` objektum évekre bontva tartalmazza a kategóriákhoz tartozó fejlesztéseket. A bontásokhoz tartozó objektumban a kulcsok a kategória azonosítók, az értékek a fejlesztés azonosítók.

### src/data/tags.json (generált)

Ezt a fájlt a `tags.xlsx` tartalmából generálja a `prepare-tags.js` szkript. Ez a fájl tartalmazza a 4 címkehalmazt a 2 költségvetési oldalhoz és 2 bontáshoz.

Formátuma hasonló struktúrát követ, mint a `data.json`, csak itt nincsenek évszámok, és node-ok helyett címkehalmazokat ír le.

```json
{
	"expense": {
		"econ": [ "címke1", "címke2", ... ],
		"func": [ ... ]
	},
	"income": {
		"econ": [ ... ],
		"func": [ ... ]
	}
}
```

### src/data/tooltips.json (generált)

Ezt a fájlt a `config.xlsx`-ben levő `tooltips <ÉVSZÁM>` munkalapokból generálja a `prepare-tooltips.js` szkript. Ez a fájl tartalmazza a kategóriákhoz tartozó tooltip-ek szövegeit, évekre bontva.

Formátuma JSON: egyetlen objektum, benne év, ill. kategória azonosító (`B1`, `B2`, `K1`, `K2`, stb.) kulcsokhoz rendelve a tooltip szövegek.

Ha egy kategóriához nem szerepel tooltip szöveg ebben a fájlban, ott nem fog megjelenni a tooltip.

```json
{
	"2020": {
		"B1": "Lorem ipsum for B1",
		"B2": "Lorem ipsum for B2",
		...
	},
	"2020 MÓDOSÍTOTT": {
		...
	},
	...
}
```

## Szövegek és beállítások

Az oldalon megjelenő szövegeket és a SEO beállításokat (amik nem a `data.json`-ból jönnek) az `input/config.xlsx` fájlban lehet szerkeszteni, mely tartalmazza az egyes mezők magyarázatait is.

A képeket (favicon, logók, fejlesztések képei, stb.) az admin felület segítségével lehet egyszerűen cserélni. Az admin felületet az `npm run admin` paranccsal lehet indítani és alapértelmezésként a http://localhost:8081/ címen lesz elérhető, "admin" felhasználónévvel és "admin" jelszóval.

## Keresési napló

Az oldalon található kereső naplózza a beírt keresőkifejezéseket és a találatok számát. Mindezt a `search.log` fájlba menti ki, melynek formátuma TSV, oszlopai:

- előfordulások száma (hányszor szerepelt az alábbi keresőkifejezés az alábbi találatszámmal)
- keresőkifejezés
- találatok száma

## Ábrák beágyazása

A bevétel, kiadás és mérleg ábrák külön beágyazhatók más oldalakba az alábbi HTML kódokkal. A `[koko-url]` helyettesítendő a használt kökö url-jével (például: `https://kozertheto.k-monitor.hu`):

Bevételek:

```html
<iframe
	src="[koko-url]/bevetelek/"
	width="100%"
	height="1200px"
	frameborder="0"
></iframe>
```

Kiadások:

```html
<iframe
	src="[koko-url]/kiadasok/"
	width="100%"
	height="1200px"
	frameborder="0"
></iframe>
```

Mérleg:

```html
<iframe
	src="[koko-url]/merleg/"
	width="100%"
	height="1200px"
	frameborder="0"
></iframe>
```

Térkép:

```html
<iframe
	src="[koko-url]/terkep"
	width="100%"
	height="620px"
	frameborder="0"
></iframe>
```

## Idősor

Az idősor a költségvetés tételeinek évek közti alakulását hivatott ábrázolni.

Személyre szabás a `config.xlsx` fájl `config` lapján lehetséges.

A `timeseries.defaultView` beállítás adja meg, melyik nézet jelenjen meg először: `func` esetén a funkcionális, `econ` esetén a közgazdasági nézet. Üresen hagyva a funkcionális nézet az alapértelmezett. Ha a választott nézethez nincs adat, vagy a `timeseries.func` / `timeseries.econ` beállítással ki van kapcsolva, a másik nézet jelenik meg.

Az inflációszűrőhez szükséges értékek az `inflations.[év]` kezdetű sorokban adhatók meg. A funkció támogatja szöveget is tartalmazó évek ábrázolását, viszont ezekben az esetekben az ábrázolandó évek abc-rendjének és időbeli sorrendjének egyeznie kell. Kihagyott évek esetében a grafikonon a köztes infláció egyesítve lesz alkalmazva, ehhez viszont szükséges, hogy a köztes évek inflációs értékei is ki legyenek töltve.

Hasonlóan, a GDP arányú megjelenítés opciójához a `gdps.[év]` sorokat kell kitölteni az évek GDP adataival Forintban. Azoknál az éveknél, ahol nem elérhető GDP adat, az adott év nem jelenik meg a diagram GDP nézetén.

A `timeseries.aht` beállítással kapcsolható be, hogy az ábra a tételek államháztartási azonosítója (AHT kód) alapján kövesse az évek közti változást. Ehhez a `budget.xlsx` munkalapjain szükség van egy `AHT` oszlopra (ld. [input/budget.xlsx](#inputbudgetxlsx)); a beállítás nélkül a program be sem olvassa ezt az oszlopot. Bekapcsolva a közgazdasági idősor a tételeket nem a fában elfoglalt helyük (közgazdasági azonosítójuk), hanem az AHT kódjuk alapján párosítja össze az évek között, így az átszámozódó azonosítók és a változó elnevezések nem szakítják meg az idősort.

Előfordul, hogy egy tétel átszervezés miatt más helyre kerül a költségvetésben (más fejezet vagy cím alá). Ilyenkor a program az AHT kód alapján ott is megtalálja, és továbbvezeti az idősorát, viszont ezt bizonytalanként jelöli:

- a diagramon az érintett év sávja fölött ⚠ jel jelenik meg, rámutatva az adott év rövid összefoglalója olvasható (legfeljebb 3 tétel, utána darabszám);
- az érintett tétel sávrésze sávozott mintát kap;
- a jelmagyarázatban és a részletező táblázat érintett éveinél ⚠ jel jelzi, hogy hová került a tétel — a szomszédos, azonos magyarázatú évek egy sorba vonva (pl. „2021, 2022”, „2023–2026”), a hely pedig a két legszűkebb szinttel megadva;
- az ábra alatt figyelmeztető szöveg hívja fel a jelenségre a figyelmet.

Ha a tétel az adott évben az ábrán éppen látható szint _alá_ került (tehát az összege már egy másik, szintén megjelenített tétel sávrészének a része), akkor a kétszeres számolás elkerülése végett az összege csak a részletező táblázatban jelenik meg, a sávban nem.

A fejezetek és címek (minisztériumok, alapok) szintjén előfordul, hogy magának a tételnek is megváltozik az AHT kódja, vagy egyáltalán nincs is kódja. Ilyenkor a program a tétel _tartalma_ alapján párosít: az alatta levő tételek AHT kódjait hasonlítja össze a többi évben megszűnt tételekével, és a leginkább egyező tételhez kapcsolja (Jaccard-hasonlóság, legalább 0,4). Ezt csak akkor teszi meg, ha a tétel AHT kódja az adott évben és az utána következő években sem szerepel többé sehol a költségvetésben — ha később visszatér, akkor nem névváltásról van szó, hanem a költségvetés átszervezéséről (egy szint beszúrásáról vagy kivételéről), és a két tétel összekapcsolása félrevezető lenne. Az így összekapcsolt évek szintén ⚠ jelet kapnak, a megjelenő szövegben a korábbi elnevezéssel és a közös AHT kódok számával.

A `timeseries.kgrOnly` beállítás azt szabályozza, hogy a közgazdasági idősorban megjelenített tételek csak a kgr rovatkódok szintjéig menjenek-e le. Ha a rovatkódok évek közti kozisztenciája alacsonyabb szinteken is biztosítva van, ez kikapcsolható. Ezek a rovatkódok `config.xlsx` fájl `kgr` lapján vannak megadva. A kgr kódok változása esetén a lap tartalma frissítésre szorulhat.

## Admin felület beüzemelése

Magának a költségvetés site-nak a beüzemelése ezekből a fázisokból áll (ez van fentebb részletesebben):

1. A forráskódban cserélni/módosítani kell az Excel és képfájlokat.
2. Le kell generálni a site-ot a forráskódból (`pnpm build`).
3. Ezután a `dist` mappában egy statikus weboldal fájljai lesznek, ezt lehet egy webszerverrel (pl. Apache, Nginx) hosztolni.

Az admin modul eme 3 lépés megkönnyítésére szolgál. Ez egy webalkalmazás, ami a forráskód mappájában fut, így le tudja cserélni a fájlokat, és meg tudja hívni az `pnpm build` parancsot. Mindezen műveletekhez pedig egy webes felületet biztosít.

Admin beüzemelés lépései részletesen:

1. Telepíts Node.js-t és PNPM-et, ezek adják az alapvető környezetet a projekthez.
2. Lépj be az `admin` mappába.
3. Futtasd le a `pnpm install` parancsot.
4. Készíts másolatot az `.env.example` fájlról `.env` néven.
5. Szerkeszd az `.env` fájlt, hogy beállítsd az admin felületet:
    - `PORT=8081` - a port száma, amin a webes felület elérhető lesz
    - `ADMIN_USER=admin` - ezzel a felhasználónévvel lehet majd elérni az admin felületet
    - `ADMIN_PASS=admin` - ezzel a jelszóval lehet majd elérni az admin felületet
    - `SECOND_USER=user` - ezzel a felhasználónévvel is el lehet érni az admin felületet
    - `SECOND_PASS=user` - ezzel a jelszóval is el lehet érni az admin felületet
    - `PUBLIC_URL=https://pelda.koltsegvetes.hu/` - az admin felület jobb felső sarkában levő zöld gomb ide fog linkelni
    - `DEPLOY_CMD=` - itt lehet megadni azt a parancsot, ami a `dist` mappát (vagyis a legenerált költségvetés site-ot) a webszerverre kiteszi (pl. ez lehet akár másolás, feltöltés, de akár lehet üresen is hagyni, ha a költségvetést ugyanazon a gépen levő webszerverrel hosztolod és erre a mappára állítottad be a root-ot)
    - `SITE_BASE_URL` - ezzel lehet a generált site base url-jét (`https://example.hu/` utáni rész, pl.: `/koltsegvetes/`) beállítani
6. Lépj vissza egy mappaszinttel fejlebb, a projekt mappájába.
7. Futtasd le a `pnpm build:admin` parancsot.
8. Az admin felület az `pnpm admin` paranccsal indítható el, és böngészőben pl. a http://localhost:8081/ címen lesz elérhető.

Ahhoz, hogy az admin felület publikusan is elérhető legyen, az alábbiakra van szükség:

1. Állíts be egy domain nevet (pl. admin.pelda.koltsegvetes.hu) úgy, hogy arra a szerverre mutasson, ahol az admin fut.
2. Telepíts és indíts el egy webszervert (pl. Apache vagy Nginx) ugyanazon a gépen.
3. Állítsd be a webszervert úgy, hogy kiszolgálja az 1. pontban beállított domain nevet, és proxy-zza a kéréseket az admin felület portjára.

Apache példa konfig:

```
<VirtualHost *:80>
        ServerAdmin elek@teszt.hu
        ServerName admin.pelda.koltsegvetes.hu
        ProxyPass / http://localhost:8081/
        ProxyPassReverse / http://localhost:8081/
</VirtualHost>
```

Nginx példa konfig:

```
server {
    listen          80;
    server_name     admin.pelda.koltsegvetes.hu;
    location / {
        proxy_redirect                      off;
        proxy_set_header Host               $host;
        proxy_set_header X-Real-IP          $remote_addr;
        proxy_set_header X-Forwarded-For    $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto  $scheme;
        proxy_read_timeout          1m;
        proxy_connect_timeout       1m;
        proxy_pass                          http://127.0.0.1:8081;
    }
}
```

### Docker

Az admin felület konténerizáltan is futtatható. Ehhez példaconfig a `docker-compose.example.yml` fájlban érhető el.

```bash
cp docker-compose.example.yml docker-compose.yml
# módosítsd a docker-compose.yml környezeti változóit, domain nevet és portokat
docker compose up -d
```

Alapértelmezetten az admin a `7000`-es, a generált oldal statikus hosztolása pedig a `8080`-as porton elérhető.
