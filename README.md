# rtspcam – mozgásvezérelt RTSP rögzítő és lejátszó

A **rögzítő** a `src/` könyvtárban van (C, ffmpeg nélkül; működés, kapcsolók és fájlformátumok: [`src/README.md`](src/README.md)). Mozgásra
felvételt ír kameránként (`<kamera>/<dátum>/<kamera>_<óraperc>.mp4`), mellé a `.mvmap` (riasztási térkép) és a `--vectors` kapcsolóval a
`.mvvec` (cellánként a leghosszabb vektor) fájlt. A **lejátszó** (`player.py`) ezeket mutatja a böngészőben, és kiszolgálja az élőképet is.

## Lejátszó (`player.py`)
```bash
python3 player.py /srv/cameras                           # a rögzítő -o könyvtára
python3 player.py /srv/cameras --live-dir /run/rtspcam   # + élőkép
```

| Cím | Mit ad |
|---|---|
| `/` | `index.html`, a menü/tájékoztató oldal |
| `/favicon.ico` | a `favicon.ico` a szkript mellől |
| `/player` | a lejátszó, az összes kamerával (alapból az utolsó 1 óra) |
| `/player/<kamera>` vagy `/player#<kamera>` | a lejátszó úgy nyílik, hogy a kamera-szűrő az adott kamerán áll (alapból az utolsó 24 óra); a szűrőben más kamera vagy „Mind" is választható |
| `/player#<felvétel-azonosító>` | közvetlen link egy felvételre (`<kamera>/<dátum>/<név>`) |
| `/live` | az élőkép rácsa (csak `--live-dir`-rel; nélküle „Hiba: nem fut a rögzítő") |
| `/live/<kamera>`, `/status` | az élőkép nyers fMP4 streamje, illetve a kamerák riasztás/rögzítés állapota (JSON) |
| `/video?id=…`, `/api/list`, `/api/map`, `/api/vec`, `/api/vecinfo`, `/api/tuneconfig` | a lejátszó adatai (a lista: `?since=<epoch>`, `?camera=` szűréssel) |

Kapcsolók:

| Kapcsoló | Jelentés |
|---|---|
| `root` | a felvételek gyökere (a rögzítő `-o` könyvtára) |
| `--port` | alapból 8780 |
| `--host` | alapból `127.0.0.1`; `0.0.0.0` csak megbízható hálón |
| `--config-dir` | a hangoló `<kamera>.json` konfigjainak mappája (alapból `configs/`) |
| `--live-dir` | a rögzítők `--live` könyvtára: az élőkép (`/live`, `/status`) is a lejátszóból szolgálódik ki |
| `--cameras a,b,c` | `--live-dir`-rel: a kamerák sorrendje az élőkép rácsában (alapból a socketek ábécésorrendje) |
| `--rtspcam` | a rögzítő binárisa (alapból `src/rtspcam`): a hangolás ezzel generálja a hiányzó `.mvvec`-et |

A `player.py` mellett kell lennie a `player.html`, `index.html`, `liveview.html`, `liveview.py`, `mvmap.py` és `favicon.ico` fájloknak. Az oldalakat
minden kérésnél újraolvassa (módosítás után nem kell újraindítani), és `no-cache` fejlécet kapnak. A `.mvvec`-et a lejátszó csak akkor kéri, ha vektor-overlayt vagy hangolást használsz. Ha a felvételhez nincs, a **szerver** az első kérésnél legenerálja: lefuttatja a `src/rtspcam --vectors FILE.mp4`-et (csak a hiányzó `.mvvec`-et írja, a `.mvmap`-et nem bántja; kb. 0,3 s egy 20 s-os 2K-s felvételre), a kamera `configs/<kamera>.json` fájljával (a `max_ref_dist` miatt). A felvételek könyvtárának írhatónak kell lennie. Egy fájlra egyszerre egy, összesen legfeljebb két generálás fut. A `.mvmap` nélkül a felvétel overlay nélkül is lejátszható.

Hitelesítés nincs: alapból csak `127.0.0.1`-en figyel; `--host 0.0.0.0` csak megbízható hálón. Javasolt VPN vagy reverse proxy (nginx stb) használata.
A `/player/<kamera>` csak a listát szűri, nem korlátozza a hozzáférést.

Az összes kamera felvételeit listázza (szűrés: kamera, dátum-tartomány, napszak, „csak térképpel"; a lista 30 mp-enként magától frissül,
kézzel a „↻ Frissítés" gombbal), a teljes felbontású H.264 videót streameli a böngészőbe, és rárajzolja a `.mvmap` mozgástérképét
(a „mozgástérkép" kapcsolóval, alapból kikapcsolva; piros/narancs blokkok, a „kockák + zaj" módban a sárgák is). Alatta idővonal a mérőszámmal és a riasztással
(kattintással/húzással lehet tekerni; amíg a böngésző a felvételt még tölti – hosszú felvétel, lassú vonal –, az idővonal alján egy vékony világos sáv mutatja, mennyi van már letöltve). Lejátszás/szünet (szóköz), sebesség (0,5–8×), „autoplay": a felvétel végén ugyanannak a kamerának a
következő felvétele indul. A kép és az idővonal elfér az ablak magasságában. A vezérlősor: `▶ Lejátszás`, sebesség, `◀ ▶` kockaléptetés, hangos felvételnél a hang-választó (alapból `🔇 Néma`, utána `🔊 1×`–`8×`, a 2× fölötti erősítés limiterrel; `M`: néma / az utolsó hangerő), végül a `⚙ Beállítások` kapcsoló. **Hangolás mód** (a `⚙ Beállítások` kapcsoló benyomva; ha a felvételhez nincs `.mvvec`, a szerver legenerálja): a videó alatt megjelenik a hangoló panel és a kockaméret-grafikon (csúszkák a konfigfájlban és a parancssorban használt nevekkel: `mv_min`, `min_cluster`, `global_limit`, `window`, `trigger_frames`, `pre_roll`, `post_roll`, a magyar magyarázat a tooltipben; zónarajzolás a képen húzással; ha a „Zóna rajzolása” nincs bekapcsolva, a képen egy zónára kattintva az kijelölődik – sárga keret a képen, kiemelve a zónák listájában –, újabb kattintás az alatta levő következő zónára lép, mellé kattintás megszünteti a kijelölést, a `Delete` törli a kijelölt zónát; a listában a zónára kattintva is kijelölhető). A panel közvetlenül az idővonal és a lejátszásvezérlők alatt van, a többi beállítás (mozgástérkép, overlay-mód, autozoom, autoplay) alatta. Ilyenkor a **felvétel `.mvmap`-ját egyáltalán nem használja**: az idővonal, a kockák (piros = a küszöböt elérő összefüggő csoportok, narancs = a legnagyobb a küszöb alatt, sárga = a többi) és a riasztás is csak a `.mvvec`-ből és a csúszkákból számolódik, a rögzítő állapotgépével azonos logikával (cellánként a leghosszabb vektor ≥ `mv_min`, 8-szomszédos csoportok, ablak + trigger, pre/post-roll). A `global_limit` hatása látszik: az idővonalon a limitet elérő kockák oszlopa **lila** (kis jelmagyarázattal), a kijelző mutatja, hogy a kép hány %-a mozog a limithez képest („mozog 48% / limit 30% · global_limit: nem számít"), az összegzés pedig kiírja, hány kockát utasított el a limit. A skála felső határa 500 (a `min_cluster` csúszka 400-ig megy), az ennél nagyobb értékű oszlop teteje fehér sapkát kap. A képen egy jelző („HANGOLÁS · .mvvec + csúszkák" / „rögzítő · .mvmap") és az idővonal sárga kerete mutatja, melyik adat látszik. Három beállításkészleten ellenőrizve a C-s rögzítő `.mvmap`-jával kockánként azonos (klaszter, mozgásos kocka, riasztás; zónával és globális limittel is). Különbségek: csak klaszter módban számol (nincs `min_blocks`), nincs kulcskocka-igazítás (a felvétel hossza egy GOP-nyit eltérhet), a zónát cellaközéppel teszteli. A Mentés a `configs/<kamera>.json`-t írja (a nem ismert kulcsokat, pl. `max_ref_dist`, megtartja; mappa: `--config-dir`), a Betöltés beolvassa; ugyanezt olvassák a rögzítők a `--config` kapcsolóval: a fájl erősebb a parancssornál, és a futó rögzítő percenként ránéz, így a mentett értékek legfeljebb egy percen belül, újraindítás nélkül élesben is érvényesek (a következő képkockától; lásd `src/README.md`).

**Overlay-mód** (a „mozgástérkép" mellett): *kockák* (a piros és a narancs blokkok), *kockák + zaj* (a sárgák is), *vektorok*, vagy *összesített*: az egész felvétel riasztó (piros) cellái egyetlen, a lejátszás alatt álló képen – cellánként összeszámolva, hány kockán volt piros; ahol gyakran, ott piros és erős, a ritka helyek sárgák és halványak (a skála a nem nulla cellák 95. percentilise, így egy-egy kiugró cella nem halványítja el a többit). Indításkor rögtön látszik, hol lesz mozgás a képen; hangolás módban a csúszkák szerint számol (a `global_limit` miatt kieső kockák nélkül), a zónákkal együtt pedig megmutatja, mit érdemes még kitakarni. A vektorokat a C-s rögzítő `--vectors` kapcsolóval írt `.mvvec` fájlja adja (cellánként 1 bájt: a cella **leghosszabb vektora**, alsó 4 bit a hossz pixelben lefelé kerekítve, felső 4 bit az irány 22,5°-onként; így a küszöbös döntés és a klaszterek a `.mvvec`-ből pontosan visszaszámolhatók); ha a felvételhez nincs `.mvvec`, a mód le van tiltva, és a kockák látszanak. Egy vektor egy cella közepén kezdődő, ponttal jelölt vonal: a **hossza** a vektor hossza (képpontonként 2 képpontnyi vonal), a **színe** az irány (piros = jobbra, 90° = le, 180° = balra, 270° = fel). A fájl kicsomagolva nagy (kb. 3 MB / 10 mp, a videónál is több), ezért a szerver az eredeti zlib-folyamot küldi `Content-Encoding: deflate` fejléccel, amit a böngésző magától kibont (a hálózaton a videó ~1–2%-a). Csak akkor tölti be, ha vektor módot választasz. **Léptetés:** a „◀ ▶" gombokkal vagy a ←/→ billentyűkkel kockánként (Shift+nyíl: 10 kocka; lejátszás közben megállítja a videót; a kockaidőket a `.mvmap` adja, térkép nélkül 25 fps-sel számol). **Nagyítás:** görgővel a kép fölött (az egérkurzor alatti pont helyben marad, max. 12×), húzással mozgatható, dupla kattintásra visszaáll; a mozgástérkép együtt nagyítódik a képpel.

**Kockaméret-grafikon** (kísérleti, alapból rejtve: a hangoló panel „kockaméret-grafikon” kapcsolójával jelenik meg, a böngésző megjegyzi; kikapcsolva a méretarány-küszöb sem számít; `.mvvec` 2-es formátum, az idővonal alatt): kockánként a `frame_bytes` vagy a `vcl_bytes`, a medián (alapból az egész klipé, az I-kockák/kiugrók — > 10× medián — nélkül; az „ablak” mezőbe írt N-nel az előző N kocka mozgómediánja), skála 3×/5×/10× medián. A **méretarány-küszöb** csúszka (0 = ki) a hangolásban VAGY-kapcsolatban második mozgásjelzés: az a P-kocka is „mozgásos”, amelyik a medián küszöbszorosánál nagyobb (a `global_limit` vétó erre is él); az idővonalon kék, a méretgrafikonon piros. Ez még csak a hangolóban létezik és **nem mentődik a konfigba** (a C rögzítő ismeretlen konfigkulcsra hibával áll le), a rögzítő nem ismeri.

**Autozoom** (alul, az autoplay előtt, alapból ki): lejátszás közben magától belenagyít a riasztó (piros) képrészletbe és követi. Kockánként a piros cellák befoglaló téglalapjából (ha nincs piros, de a legnagyobb mozgó csoport – a narancs cellák – eléri a küszöb 40%-át és legalább 3 cella, akkor abból: így már a riasztás előtt rááll a közeledő mozgásra; `FOLLOW.pre`, `preMin`). Csak a riasztások (zöld sávok) piros kockái számítanak biztosan; a sávokon kívüli és a küszöb alatti mozgás csak akkor, ha egy ilyen piros kockához időben (5 s, `FOLLOW.lead`) és a képen is közel van (a kép 30%-a, `FOLLOW.near`) – így a szórványos zaj és az óra számjegyei nem rángatják a nézetet, két riasztás között a nézet egyikből lassan átúszik a másikba (rögzítő módban a `.mvmap`-ből, hangolásnál a `.mvvec`-ből és a csúszkákból) a kb. kétszeres méretű képkivágat lesz (legalább a kép szélességének 25%-a), a kivágatok sorozata – a mozgás előtt és után a teljes képre kitávolítással, két esemény között viszont nem távolít ki, hanem lassan halad a következő felé – 40 ms-os mintákra bontva Gauss-szűrővel (σ = 0,5 s) simítva, idő szerint játssza vissza (a teljes felvétel ismert, ezért „előre néz”). Kézi nagyítás vagy húzás kikapcsolja. A hangoló a `FOLLOW` konstansokkal (`margin`, `minFrac`, `sigma`) a `player.html`-ben állítható.

**Megjelölés és törlés:** a lejátszás gomb melletti **☆** megjelöli a felvételt (★): a felvétel mellé egy `<név>.keep` fájl kerül,
a megjelölt felvételt sem kézzel, sem az automatikus takarítás nem törli. Jelölés után a vezérlősor alatt megjelenik egy
megjegyzés-mező (nem kötelező; Enterre / kikattintáskor menti, ez a `.keep` fájl szövege; bármikor átírható). A listában a
kamera neve mellett ★, a megjegyzés a felvétel fölé víve látszik; a Szűrők között „csak ★ jelöltek”. A ★-ra kattintva lekerül a
jelölés (a megjegyzés a mezőben marad, amíg másik felvételt nem választasz, így a ☆ visszaállítja). A sor végén a **🗑** törli
az épp lejátszott felvételt, rákérdezés nélkül (megjelöltet nem lehet): a fájljai a `<gyökér>/.deleted/<kamera>/<dátum>/`
alá kerülnek, a felvétel eltűnik a listából, a lejátszó a lista következő felvételére lép, és alul 8 másodpercig egy
„Visszavonás” gomb visszarakja. A lomtárat a `rotate.py` üríti.

**Tekerés lassú vonalon:** a rögzítő töredékes MP4-et ír (összeomlásbiztos), amiben a fájl elején nincs index; a Firefox
ilyenkor tekeréskor nem kéri le a fájl közepét, hanem sorban tölti odáig. Ezért a lejátszó a felvételt hagyományos MP4-ként
adja ki (`flatmp4.py`): az első kéréskor a töredékek fejléceiből felépíti a teljes indexet (`moov`; 6 perc ≈ 75 KB, ~20 ms),
és ezt az eredeti, változatlan fájl elé teszi egy `mdat` fejléccel (egyetlen fix eltolás; az utolsó 16 felvétel indexe
memóriában marad). A fájlok nem változnak; a letöltött fájl is hagyományos MP4. `--no-flat`: a régi, változatlan kiszolgálás.

**Link előnézet (iMessage stb.):** a kimásolt `/video?id=…` link előnézete a felvétel méretével arányosan késik: az Apple
LinkPresentation (iMessage, Mac) egy `bytes=0-1` próbakérés után **a teljes fájlt letölti**, és csak utána mutat képet
(Macen mérve, a fájl formátumától – töredékes vagy hagyományos MP4 – és a hangsávtól függetlenül). A telephely ~10 Mbit-es
feltöltésén (~1 MB/s) egy 40 s-os, 8,4 MB-os felvétel ~8–10 s, egy 2,5 MB-os ~5 s; a régi ZoneMinder-linkek azért voltak
gyorsak (~1 s), mert egy másik, gyors kapcsolatú gépről (~30 Mbit) jöttek, és fele akkora bitrátával. Gyorsítani csak egy előnézeti
képes HTML oldallal lehetne (`og:image`), amit a lejátszó most nem készít. A szerver a `HEAD` kérésre is válaszol (a
linkelőnézetek és letöltők gyakran ezzel kezdenek).

**Nagy könyvtár:** a felvétel-index csak memóriában él (indulásnál a háttérben épül fel, lemezre nem ír). A lista az „Időszak” szűrő szerint (a `/player` alapból az utolsó 1 óra, a `/player/<kamera>` 24 óra; a kamera- és az időszak-szűrő nem öröklődik az előző látogatásból, a többi szűrő igen) csak a szükséges részt kéri le (`/api/list?since=<epoch>`, gzip-pel), az automatikus frissítés csak az utolsó óra utáni részt kérdezi újra (minden 20.-nál és kézi frissítésnél a teljes betöltött tartományt), a napfejlécre kattintva a nap összecsukható (hosszú időszaknál a legújabb nap kivételével alapból összecsukva).

**Függőségek:** csak a Python standard könyvtára (a lejátszó és az élőkép is). Az `av` (PyAV) opcionális: csak akkor kell, ha egy felvételhez nincs `.mvmap`
(a hosszát ilyenkor a konténerből olvassa). A `numpy` a lejátszóhoz nem kell.

## Riasztás (`--on-alarm`)
A rögzítő `--on-alarm PARANCS` kapcsolóval (vagy a kamera konfigjában `"on_alarm": "..."`) a riasztással induló felvétel
elején a háttérben lefuttat egy parancsot, nem vár rá: `$1` = a kamera neve, `$2` = a felvétel útvonala (`.mp4`; amíg tart,
`.part`-ként íródik). A minta, `alarm-example.sh`: állóképet kér a kamerától, közvetlenül, ONVIF nélkül (a címe a
`snapshots.url` fájlban, soronként `<kamera> <URL> [kicsinyítés]`, a felhasználóval és jelszóval az URL-ben; `curl --anyauth`; a címet az
`onvif_encoder.py <kamera> url` kiírja), a sorban megadott mértékben kicsinyíti (`1/2`, `1/4`, `1/8`; `djpeg -scale` | `cjpeg`: a JPEG DCT-jéből, olcsó; 1920×1080 →
480×270, ~40 KB; csomag: `libjpeg-turbo-progs`; mező nélkül a kép marad, pl. a 640×480-as), a felvétel mellé menti `<név>.jpg`-ként (a lejátszó törlése és a
`rotate.py` a felvétellel együtt kezeli), és `mailx`-szel elküldi a lejátszó linkjével (`/player/<kamera>#<id>`);
minden riasztásnál lefut (minden felvétel kap képet), de levelet kameránként legfeljebb 10 percenként küld (`COOLDOWN` a szkriptben). Állókép nélküli kameráról (kínai HS-Camera) kép nélküli levél megy.

## Régi felvételek törlése (`rotate.py`)
Cronból naponta futtatandó (pl. `15 3 * * * cd /home/rtspcam && python3 rotate.py rec >> log/rotate.log 2>&1`); a
`--dry-run` csak kiírja, mit törölne. Minden futáskor: (1) a lomtárat (`.deleted/`) teljesen üríti; (2) kameránként törli a
megőrzési időnél régebbi napok felvételeit (`keep_days`: 3 = a mai és az előző 2 nap), egy futásban kameránként legfeljebb 2 napot
(`max_days_per_run`; leállás után a lemaradás pár nap alatt behozódik, egy elrontott óra pedig nem tud egyszerre mindent
törölni; `--force`: korlát nélkül); (3) ha a lemezen kevesebb a szabad hely, mint `min_free_gb`, a legrégebbi felvételektől
kezdve töröl (itt nincs napi korlát). Soha nem törli a megjelölt (`.keep`) felvételeket, és kameránként a 3 legfrissebb
**létező** dátummappát (`min_days`; nem naptári nap: leállás után az utolsó 3 felvételes nap marad). Az üres dátummappákat
törli. Beállítás: `configs/rotate.conf` (JSON, de nem `.json`, hogy egy „rotate” nevű kamera konfigjával se ütközzön; minden futáskor beolvassa; ha hibás, nem töröl semmit; ha egy kulcs hiányzik belőle,
az engedékeny alapértékek: 30 nap, 1 GB szabad hely; ha nincs, az első futás létrehozza ezekkel, az összes kamerát felsorolva
30 nappal – csak át kell írni), pl.:

```json
{"keep_days": 14, "keep_days_camera": {"Utca": 3, "Utca3": 3, "Szeru2": 30}, "min_free_gb": 10}
```

## Élőkép (`/live`)
A lejátszó fejlécében az `● Élő` gomb ide visz (mindig az összes kamerához). A rács a kamerákat egymás mellett mutatja (9 kameránál 3×3), a böngésző maga
dekódolja a H.264-et (Media Source Extensions), a szerver nem kódol át. A kamerák **piros kerete** riasztást, a **narancs** a riasztás utáni (post-roll)
rögzítést jelzi; a **szürkített kép** „kamera nem elérhető” felirattal azt, hogy a rögzítő nem éri el a kamerát, vagy a kamera nem küld képet (az utolsó képek
maradnak a csempén), „nem fut a rögzítő” felirattal pedig azt, hogy annak a kamerának a rögzítője nem fut (a socketje nem érhető el). A csempe fölé víve megjelenik egy sáv (a képen alapból nincs felirat): balra a kamera neve, jobbra a **▶ Felvételek** gomb, ami a kamera lejátszó-oldalára (`/player/<kamera>`) visz.
**Részletek** (a felhasználóknak alapból rejtve): az `i` billentyű ki-be kapcsolja, a `/live?info` bekapcsolja, a `/live?info=0` kikapcsolja (a böngésző megjegyzi).
Ilyenkor a sávban a név mellett az állapot is látszik (felbontás; „kamera”: amit a kamera ténylegesen küld, fps és kbit/s; „itt”: ami a böngészőbe ér,
fps és kbit/s – szűk vonalon kevesebb; a valódi késés a kamerától a képernyőig; újracsatlakozások), a kép nélküli csempén pedig a kapcsolódási üzenetek. A képre kattintva egy kamera nagyban látszik
(újabb kattintás: vissza a rácsba); ilyenkor **görgővel** az egérkurzornál nagyítható (max. 12×), húzással mozgatható, nagyítva egy kattintás 1×-re állít vissza.
Ha nem fut a rögzítő (nincs socket, vagy nem jelentkezik), az oldal „Hiba: nem fut a rögzítő" üzenetet ír.
**Egyszerre egy lapon:** ha ugyanabban a böngészőben egy második lapon is megnyitják a rácsot, az nem indít streamet (két lap együtt
nem tudná az összes kamerát betölteni a böngésző kapcsolatlimitje miatt, és a gépnek is sok), hanem kiírja, hogy az élőkép már nyitva van
egy másik lapon; a „Nézés ezen a lapon” gombbal átveszi, ilyenkor a régi lap állítja le a streamjeit („Vissza ide” gombbal). A lapok egy
`BroadcastChannel`-en beszélnek egymással (sima http-n is megy); más böngészőt vagy másik gépet nem érint.

**Telefonos nézet (`/m`, `mobile.html`):** a kamerák nevének listája (színes pont: zöld/narancs/piros = fut/rögzít/riasztás, szürke = nem
elérhető vagy nem fut a rögzítő, üres karika = az állapot csak nézés közben ismert); egy névre koppintva csak az a kamera indul el, a teljes
képernyőn (kamera beállításához, tisztításhoz). Felül a `←` (vissza a listához, a telefon vissza-gesztusa is) és a **▶ Felvételek** gomb; nagyítani két ujjal
lehet. A képre koppintva vagy a `⛶` gombbal teljes képernyőre vált (iPhone-on a videót a rendszer lejátszójába, a stream fut tovább).
Egyszerre csak egy stream fut; ha a telefon a háttérbe kerül, a stream leáll, előtérben újraindul.
iPhone-on iOS 17.1 vagy újabb kell (ott csak a ManagedMediaSource van, a sima MediaSource nincs).

**Ajánlott: főképernyőhöz adva, saját appként.** iPhone-on a Safariban nyisd meg a `/m` oldalt, Megosztás gomb (négyzet felfelé nyíllal) →
„Főképernyőhöz adás” → Hozzáadás; Androidon a Chrome ⋮ menü → „Hozzáadás a kezdőképernyőhöz”. A „Kamerák” ikonról indítva az oldal saját
appként fut, URL- és állapotsáv nélkül: fekvő helyzetben is a teljes képernyőt kapja a kép (a böngészőben a sávok elveszik a kép felét).
Ilyenkor nincs böngésző-vissza gesztus: a listához a `←` gomb visz vissza. A felvételek (▶ Felvételek) is innen játszhatók le.

A rögzítőt `--live DIR`-rel kell indítani (kameránként egy `DIR/<kamera>.sock`). Ugyanez önálló szerverként is megy a lejátszó nélkül:
`python3 liveview.py --live-dir DIR [--host 0.0.0.0] [--port 8781] [--cameras a,b,c]` (közös rész: `liveview.Live`).

## Kamerabeállítás ONVIF-en
Az `onvif_encoder.py` önálló segédprogram (csak standard könyvtár): a kamera kódolóbeállításai (felbontás, fps, bitráta, minőség) és órája,
időzónája ONVIF-en, webes felület nélkül is. Leírás: [ONVIF.md](ONVIF.md).
