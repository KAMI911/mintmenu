# mintMenu indulási teljesítmény (linuxmint/mintmenu#56)

Ez a dokumentum az induláskori lassúság javítására irányuló munka állását, az
elkészült lépéseket és a jövőbeni terveket rögzíti.

## Háttér

**[linuxmint/mintmenu#56](https://github.com/linuxmint/mintmenu/issues/56) — "Speed up the startup"**

> When MATE session starts, it's visible that mintMenu is loading quite slow
> compared to all the other MATE applets. I think it should be sped up a
> little.

Kapcsolódó, korábbi, lezárt issue-k, amelyek ugyanerre a tünetre (lassú első
megnyitás/indulás) utalnak, de más hangsúllyal:

- **[#168](https://github.com/linuxmint/mintmenu/issues/168)** — "First run
  Mint Menu for Mate is very slow": az első menünyitás lassú, a user azt
  javasolja, hogy a menüadatok induláskor, előre töltődjenek be.
- **[#163](https://github.com/linuxmint/mintmenu/issues/163)** — "slow first
  launch after session connexion": az első popup lassú a session indulása
  után, a következő popupok gyorsak.
- **[#284](https://github.com/linuxmint/mintmenu/issues/284)** — "Mint Menu
  Lag in Mint 22.1/Mate": 30+ másodperces lag, végül egy beállítási hibára
  (nem beállított gyorsbillentyű) vezethető vissza — nem ugyanaz a probléma,
  nem releváns a jelen munkára.

## Elkészült munka

Branch: [`speedup-startup`](https://github.com/KAMI911/mintmenu/tree/speedup-startup)
a saját fork-ban (`KAMI911/mintmenu`), 4 commit, még nincs PR nyitva az
upstreamhez.

Minden állítást Docker-alapú, Xvfb + marco + mate-panel + dbus-run-session
teszteléssel igazoltunk, nem csak kódolvasással.

1. **`740d7c0` — `positionMenu`: redundáns `get_size()` hívás elkerülése**
   Mért hatása elhanyagolható, de helyes/olcsó mikro-optimalizálás.

2. **`a4e9e2c` — `ApplicationLauncher`: per-app desktop-fájl monitor
   felállításának idle-re halasztása**
   Kis nyereség, csökkenti az induláskori blokkolást.

3. **`aed0055` — `applications`: az app-gombok építése idle-time
   batchekben**
   A ~171 app gombjának felépítése (korábban egy blokkoló ciklusban) most
   `GLib.idle_add()`-dal, kis csomagokban (chunked) fut — **ugyanannyi
   munka**, de **nem blokkolja** a GTK main loopot induláskor.

4. **`6dca0c8` — `applications`: az app-gomblista felépítésének halasztása
   az első tényleges igényig**
   A teljes gomblista-építés (`buildButtonList()`) **nem induláskor**, hanem
   csak akkor fut le, amikor a user először az "Összes alkalmazás" fülre
   vált, kategóriát választ, vagy keresésbe kezd (`ensureAppButtonsBuilt()`
   gate a `changeTab(1)`, `Filter()`, `Search()` hívásoknál). A
   `MateMenu.Tree` `"changed"` szignálja (`menuChanged()`) ugyanehhez a
   flaghez van kötve, hogy favorit-only munkamenetben az élő-reload jelzés
   se okozzon felesleges munkát.

   Empirikusan igazoltuk Dockerben, hogy a `"changed"` szignál esemény-
   vezérelt (GFileMonitor), nem periodikus: azonos fájlrendszer-állapot
   mellett egy újraindítás után **nem** tüzel újra, csak az első betöltéskor
   egy adott állapotra. A live-reload (új app telepítése futás közben)
   továbbra is helyesen működik, ha a lista már felépült.

## Mért eredmények

| Állapot | `applications` plugin induláskori költsége | Blokkol? |
|---|---|---|
| Eredeti (patch előtt) | ~0.14s (171 app szinkron építése) | igen |
| 3 korábbi patch után | ~0.14s (idle-batchekre bontva) | nem |
| Mind a 4 patch után, tipikus (kedvencek) munkamenetben | ~0.07–0.11s | nem, és a gombépítés el sem indul |

Összesítve: a tipikus (Favorites-alapértelmezésű) munkamenetben az
`applications` plugin induláskori költsége kb. **30–50%-kal csökkent**, és a
maradék munka sem blokkolja a főciklust. Ha a user ennek ellenére megnyitja
az "Összes alkalmazás" fület vagy keres, a ~100ms-es gombépítés lefut, de már
nem induláskor, hanem az első ilyen igénynél.

## Ismert trade-off

A `6dca0c8` a `#163`/`#168` által kért viselkedéssel **ellentétes irányba**
mozdít: azok a userek kérték, hogy a menüadatok induláskor, előre töltődjenek
be, hogy az első megnyitás gyors legyen. A lazy-build miatt, ha a user
**rögtön** az első megnyitáskor az "Összes alkalmazás" fülre vált, az addig
háttérben (idle-ben) már elkészült build helyett most **akkor és ott**
történik meg az építés — ami azoknak a usereknek, akik nem a Favorites fülről
indulnak, visszahozhatja a "lassú első popup" érzést, csak most nem
session-indulásnál, hanem az első All-váltásnál.

Azoknak a usereknek, akik a Favorites fülről indulnak (ez az alapértelmezett
`default-tab`/`last-active-tab` beállítás szerint a tipikus eset), ez nem
jelent hátrányt.

## Tervek / jövőbeni lehetőségek

- **Opcionális előre-épülés annak, aki tudottan használja az All fület**:
  egy flag/heurisztika (pl. "ha a user az elmúlt N indulásból M-ben
  megnyitotta az All fület, akkor induláskor, idle-ben, előre épüljön fel a
  lista") feloldaná a fenti trade-offot anélkül, hogy visszavonnánk a
  `6dca0c8` nyereségét a tiszta Favorites-userek számára. Nincs
  implementálva.
- **Viewport-virtualizáció az "Összes alkalmazás" listához**: csak a
  látható gombok épülnének fel/renderelődnének, a többi lazy módon, amikor
  scrollba kerül. Nagyobb architekturális változás, kockázat/hozam arány
  miatt jelenleg nem terveztük megcsinálni.
- **PR nyitása upstream (`linuxmint/mintmenu`) felé**: a `speedup-startup`
  branch készen áll, de még nem lett PR-ként beküldve.
