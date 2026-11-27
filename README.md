# gabbroad-fr

Tartalék kiszolgáló a **GabbRoad France** alkalmazás licencellenőrzéséhez.

Az app elsőként a saját tárhelyet kérdezi
(`https://gabbroad.t7hungary.eu/fr/`), és **csak annak kiesésekor** fordul ide.
A két hely tartalmának mindig egyeznie kell — ezért a feltöltés egyetlen
parancsból megy: `npm run feltoltes`.

## Mi van itt

| fájl | mi ez |
|---|---|
| `revocation.json` | **aláírt** tiltólista (ECDSA P-256 / SHA-256, IEEE-P1363). A `sorszam` monoton nő; az app nem fogad el kisebbet, mint amit már látott, így egy régi lista visszajátszásával nem lehet feltámasztani egy visszavont licencet. |
| `biralo.json` | **aláírt** bírálói engedély. Ugyanazzal a kulcspárral van aláírva, mint a tiltólista. Az `aktiv:false` vagy a lejárt `lejar` lezárja a bírálói módot. |
| `status.json` | nem aláírt távoli üzenet. Pontosan ezért **csak szöveget** jeleníthet meg: jogosultságot nem ad és nem vesz el. |

## Mi NINCS itt, és miért

Az eszközönkénti **kulcsfájlok** (`cles/`, illetve `kulcsok/<AZONOSÍTÓ>.json`)
**szándékosan nem** kerülnek ide. Ez a repó nyilvános, és egy nyilvános
repóban a fájlnevek listázhatók — azzal a teljes ügyfélkör eszközazonosítója
kigyűjthető lenne. A saját tárhelyen a könyvtár nem listázható
(`Options -Indexes`), ott ez nem áll fenn.

Amit ezzel elveszítünk: ha a tárhely kiesik, addig **új eszközt nem lehet
aktiválni**. Amit megtartunk: a már aktivált eszközök tovább dolgoznak, mert a
kötelező online ellenőrzés óráját már az itteni, aláírt tiltólista sikeres
letöltése is előreviszi.

## Ami itt nincs és soha nem is lesz

Adatkulcs, aláíró privát kulcs, aktiváló kód, ügyféladat. Ez a repó csak
**publikus, aláírt** állományt szolgál ki.

## A /fr/ és a /es/ külön világ

A GabbRoad France 2026-11-27 óta **saját** aktiváló központon fut: saját
adatkulcs, saját aláíró kulcspár, saját sók és saját adatverzió. Egy spanyol
kulcsfájl a francia appot nem nyitja ki, és fordítva sem. Ezért van külön
`gabbroad-es` és `gabbroad-fr` repó.
