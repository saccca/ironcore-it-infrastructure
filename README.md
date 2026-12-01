# ironcore-it-infrastructure
Linux-alapú vállalati informatikai infrastruktúra kiépítése, konfigurálása és tesztelése Docker használatával.

## A projekt bemutatása
Operációs rendszerek tárgy keretében készült a 2024/2025-ös tanév tavaszi félévében.

A GitHubon található dokumentációt utólag készítettem el a projekt során általam rögzített videófelvételek és az eredeti egyetemi dokumentáció alapján.

A feladatunk egy fiktív fitneszvállalat informatikai infrastruktúrájának megtervezése, kiépítése, konfigurálása és tesztelése volt.

## Saját feladataim
A projekt háromfős csapatmunkában készült, amely során a teljes technikai megvalósításért én feleltem. Csapattársaim a weboldal elkészítésével, dokumentációval és tervezéssel foglalkoztak.

Általam végzett feladatok:
- Virtuális környezet kialakítása VMware segítségével
- Ubuntu Server telepítése és konfigurálása
- Hálózati beállítások elvégzése
- Docker-környezet kialakítása
- Mailcow és SOGo telepítése és konfigurálása
- Rocket.Chat telepítése és konfigurálása
- Apache webszerver konfigurálása
- DNS- és DHCP-szolgáltatások beállítása
- Felhasználók és jogosultságok kezelése
- Levelezőlisták és korlátozott chatszobák létrehozása
- Távoli szerverelérés beállítása
- Windows kliensgépek telepítése és konfigurálása
- Szkriptalapú biztonsági mentés megvalósítása
- Szolgáltatások tesztelése és hibakeresés

## Felhasznált technológiák:
| Technológia | Feladata |
| --- | --- |
| VMware | Virtualizáció |
| Ubuntu Server 24.04.2 LTS | Szerver operációs rendszer |
| Docker | Konténerizáció |
| Docker Compose | Konténerek konfigurálása és futtatása |
| Mailcow | Levelezőszerver |
| SOGo | Levelezés, naptár- és feladatkezelés |
| Rocket.Chat | Valós idejű kommunikáció |
| Apache | Webszolgáltatás |
| BIND9 | DNS-szolgáltatás |
| ISC DHCP Server | Automatikus IP-cím kiosztás |
| SSH | Távoli szerverelérés |
| Putty | Távoli parancssori hozzáférés |
| WinSCP | Távoli fájlkezelés |
| Windows 11 Pro | Kliens operációs rendszer |
| Előre konfigurált tűzfal | Hálózati védelem |

## A rendszer főbb funkciói

- Elektronikus levelezés
- Egyéni és csoportos chatelés
- Naptár- és feladatkezelés
- Weboldalelérés
- Automatikus IP-cím kiosztás
- Belső névfeloldás (DNS)
- Felhasználó- és jogosultságkezelés
- Távoli szerveradminisztráció
- Szkriptalapú biztonsági mentés

## Hálózati konfiguráció

A hálózat védelmét egy előre konfigurált tűzfal biztosította, amely a feladathoz rendelkezésre állt.

A szerver statikus IP-címmel rendelkezik, a kliensgépek pedig DHCP segítségével kapják meg a hálózati beállításaikat.

| Hálózati elem | Cím/Tartomány |
|---|---|
| Belső hálózat | 192.168.40.0/24 |
| Alapértelmezett átjáró | 192.168.40.1 |
| Szerver IP-címe | 192.168.40.41 |
| DHCP-tartomány | 192.168.40.2 – 192.168.40.40 |
| DNS-szerver | 192.168.40.41 |
| Belső domain | ironcore.lan |

## Megvalósítás

A rendszer megvalósítása során az alábbi lépésekben haladtam:

1. Virtuális környezet kialakítása
2. Linux-szerver telepítése
3. Hálózati konfiguráció
4. Docker-környezet kialakítása
5. Levelezőszerver telepítése
6. Chatszerver telepítése
7. Webszerver konfigurálása
8. DNS és DHCP beállítása
9. Felhasználók és jogosultságok kezelése
10. Kliensgépek konfigurálása
11. Biztonsági mentés beállítása
12. A rendszer működésének tesztelése

## Tesztelés

A rendszer tesztelése során az alábbi funkciók lettek ellenőrizve:

- E-mailek küldése és fogadása
- Chatüzenetek küldése és fogadása
- Naptár- és feladatkezelés
- Weboldal elérhetősége
- Felhasználói jogosultságok
- Kliensgépek hálózati kapcsolata
- Távoli szerverelérés
- Szkriptalapú biztonsági mentés.

## Részletes dokumentáció

- [Szerver telepítése](docs/server-setup.md)
- [Hálózati konfiguráció](docs/network-config.md)
- [Docker telepítése](docs/docker-setup.md)
- [Mailcow és SOGo telepítése](docs/mailcow-setup.md)
- [Rocket.Chat telepítése](docs/rocketchat-setup.md)
- [Apache webszerver konfigurálása](docs/apache-setup.md)
- [Felhasználó- és jogosultságkezelés](docs/user-management.md)
- [Windows kliensgépek konfigurálása](docs/client-setup.md)
- [Biztonsági mentés](docs/backup-setup.md)
- [A rendszer tesztelése](docs/testing.md)
