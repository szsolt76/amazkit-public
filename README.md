# AmazKit

**Számlapszerkesztő Amazfit (Zepp OS) órákhoz, Androidra, Windowsra és Linuxra.** Válassz a kész sablonok közül, vagy
tervezz saját számlapot, próbáld ki élőben, majd küldd az órádra.

**[⬇ Letöltés](https://github.com/szsolt76/amazkit-public/releases/latest)** · [Változások](CHANGELOG.md) ·
[Támogatás](https://revolut.me/szsolt76)

![Az AmazKit asztali szerkesztője](kepek/asztali.jpg)

## Mit tud?

- **77 szerkeszthető sablon**, köztük mozgó, mutatós, tájképes és műszeres számlapok. Ebből 30 ingyenes, 47
  támogatói kulccsal használható ([részletek](#ingyenes-és-támogatói-számlapok)).
- **Saját tervek:** időkijelzés, mutatók, képek, feliratok, animációk és az óra adatai, például pulzus, lépésszám,
  kalória, stressz, töltöttség, időjárás, napkelte és holdfázis.
- **Galéria élő kipróbálással:** megnézheted a számlapot más időpontban, időjárásban és Always-on nézetben is.
- **Külön Always-on színek:** az elemek más színt kaphatnak az Always-on kijelzőn.
- **Elemek átvétele:** bármelyik számlap elemeit vagy hátterét átviheted egy másikra.
- **Mozgó és változó hátterek:** egyes számlapok az időjárást és a napszakot is követik.
- **Testreszabás az órán:** a számlap színei és mezői az órán is cserélhetők, ha ezt a tervben engedélyezed.
- **Magyar és angol számlapok**, egy kapcsolóval váltva.
- **Számlapjaim:** minden terved külön mentődik, és WebDAV-tárhellyel (például Nextclouddal) a telefonod és a
  számítógéped között is szinkronizálható.
- **Exportálás és importálás:** egy vagy több számlapot ZIP-fájlba menthetsz, képpel együtt, és bármelyik eszközön
  visszatöltheted.
- **Önfrissítés:** az alkalmazás szól, ha új verzió jelent meg.

## Mintaszámlapok

![Válogatás a mintaszámlapokból](kepek/szamlapok.jpg)

Sok számlap mozog is:

| Lakóautó | Kézi játékgép | Viharos tenger |
|:---:|:---:|:---:|
| ![Úton lévő lakóautó a naplementében](kepek/mozgo-lakoauto.gif) | ![Ugráló figura a Kézi játékgép számlapon](kepek/mozgo-kezi-jatekgep.gif) | ![Villámlás a Viharos tenger számlapon](kepek/mozgo-viharos-tenger.gif) |

## Ingyenes és támogatói számlapok

A szerkesztő minden funkciója ingyenes. A 77 mintaszámlapból 30 kulcs nélkül is használható, a másik 47-et
támogatói kulcs nyitja meg.

**Ingyenes:** Neon lépsejt, Szivárványbuborék, Holdfényes sivatag, Versenykormány, Borostyánradar, Neonszámok,
Számológép, Kézi játékgép, Színes ceruzák, Áramkör, Lakóautó, Jégvirág, Rajtlámpák, Pattogtatós, Csillagászati
óra, Marsjáró, Fogaskoszorú, Letisztult, Krém, Két szín, Négy mező, Szintihullám, Tűzijáték, Akvárium,
Hegygerinc, Klasszikus, Műszerfal, Plakát, Hóesés, Űr.

A többi számlap a Galériában lakattal látszik. Ezeket kulcs nélkül is kipróbálhatod, de szerkeszteni, elemet
átvenni belőlük és az órára küldeni csak érvényes kulccsal lehet. A Galériában az **Ingyenes** és a **Támogatói**
szűrővel külön is megnézheted őket.

## Képernyőképek a telefonos felületről

| Szerkesztő | Galéria | Élő kipróbálás |
|:---:|:---:|:---:|
| ![Szerkesztő](kepek/szerkeszto.jpg) | ![Galéria](kepek/galeria.jpg) | ![Élő kipróbálás](kepek/kiprobalas.jpg) |

| Elemek hozzáadása | Rétegek | Testreszabás |
|:---:|:---:|:---:|
| ![Elemek hozzáadása](kepek/hozzaadas.jpg) | ![Rétegek](kepek/retegek.jpg) | ![Testreszabás](kepek/testreszabas.jpg) |

| Számlapjaim | Főmenü |
|:---:|:---:|
| ![Számlapjaim](kepek/szamlapjaim.jpg) | ![Főmenü](kepek/menu.jpg) |

## Telepítés

Töltsd le a rendszerednek megfelelő fájlt a
[legújabb kiadásból](https://github.com/szsolt76/amazkit-public/releases/latest).

| Rendszer | Fájl | Tudnivaló |
|---|---|---|
| Android 8 vagy újabb | `.apk` | Engedélyezd a böngésződnek vagy a fájlkezelődnek az ismeretlen alkalmazások telepítését. |
| Windows (64 bites) | `.exe` | A telepítő nincs aláírva. Ha a Windows figyelmeztet, válaszd a „További információ”, majd a „Futtatás mindenképpen” gombot. |
| Debian, Ubuntu | `.deb` | `sudo apt install ./AmazKit-…-linux-amd64.deb` |
| Más Linux | `.AppImage` | Tedd futtathatóvá, majd indítsd el. |

## Számlap küldése az órára

1. A Zepp alkalmazásban kapcsold be a fejlesztői módot: **Profil → Beállítások → Névjegy**, és koppints hétszer a
   Zepp logóra.
2. Az AmazKitben nyomd meg az **Az órára** gombot, és lépj be a Zepp-fiókodba. A belépés a Zepp saját oldalán
   történik, a jelszavadat az AmazKit nem látja.
3. A **Küldés az órára** gomb feltölti a számlapot, és QR-kódot készít.
4. A Zeppben: **Profil → az órád → Fejlesztői mód → Szkennelés**, és olvasd be a QR-kódot. Ha ugyanazon a telefonon
   vagy, a szkennelőben a képmegnyitással válaszd ki a galériából.

Az AmazKit nem a Zepp vagy az Amazfit hivatalos alkalmazása. A küldés a Zepp fejlesztői felületét használja, ezért
a Zepp változtatása átmenetileg megakaszthatja.

## Beépített óramodellek

- **Active:** Active 2 (kerek és szögletes), Active 3 Premium, Active Max
- **Balance:** Balance 2, Balance 2 XT, Balance 3 / 3 Ti, Balance Ultra
- **Bip:** Bip 6, Bip Max
- **Cheetah:** Cheetah 2 Pro, Cheetah 2 Ultra
- **T-Rex:** T-Rex 3, T-Rex 3 Pro (44 és 48 mm), T-Rex Dual Solar, T-Rex Ultra 2

Más modellhez egyedi kijelzőméret is megadható. Nem minden modellt próbáltunk ki valódi órán.

## Támogatás

Az AmazKit fejlesztését itt támogathatod: [revolut.me/szsolt76](https://revolut.me/szsolt76).

A támogatói kulcs a 47 támogatói számlapot nyitja meg. A kulcsot az alkalmazásban, a **Főmenü → Támogatás** ablakban
kell megadni, ott látod az eszközkódodat is. Az ellenőrzéshez nem kell internet.

Kiadó és fejlesztő: **FlowSoft**
