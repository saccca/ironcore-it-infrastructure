# Windows kliensgépek telepítése és konfigurálása

## Felhasznált technológiák

- VMware Workstation 17 Player
- Windows 11 Pro
- DHCP
- TCP/IP

## 1. Kliensgépek kialakítása

A vállalat munkatársai számára Windows 11 Pro operációs rendszerrel rendelkező virtuális kliensgépeket alakítottam ki.

A virtuális gép létrehozásakor az alábbi erőforrásokat állítottam be:

| Erőforrás | Konfiguráció |
|---|---|
| Memória | 4 GB |
| Háttértár | 64 GB |
| Processzor | 2 mag |

![Windows kliens virtuális gépének beállításai](../screenshots/clients/client-vmware-setup.png)

## 2. Hálózati konfiguráció

A kliensgépek hálózati beállításait a korábban konfigurált DHCP-szolgáltatás biztosította.

## 3. Szolgáltatások elérése

A kliensgépek segítségével a vállalat munkatársai elérhették a szerveren futó szolgáltatásokat:

- Mailcow és SOGo
- Rocket.Chat
- Vállalati weboldal

## 4. Felhasználói fiókok és jogosultságok

A Windows kliensgépeken külön rendszergazdai és normál felhasználói fiókokat hoztam létre.

A rendszer indítása után lehetőség volt kiválasztani, hogy melyik felhasználói fiókkal szeretnénk bejelentkezni.

A különálló fiókok célja az adminisztrációs és a mindennapi felhasználói feladatok elkülönítése volt.
