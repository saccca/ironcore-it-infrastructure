## Felhasznált technológiák

- VMware Workstation 17 Player
- Ubuntu Server 24.04.2 LTS
- SSH
- PuTTY

## 1. Virtuális gép létrehozása

VMware segítségével létrehoztam egy virtuális gépet.

Az Ubuntu Server telepítéséhez a hivatalos Ubuntu weboldalról letöltött ISO-fájlt használtam.

![VMware beállításai](../screenshots/server/vmware-setup.png)

## 2. Ubuntu Server telepítése

A virtuális gép elindítása után elkezdtem telepíteni az operációs rendszert.

A telepítés során az alábbi beállításokat végeztem: 
- Alapvető rendszerbeállítások
- Háttértár konfigurálása
- Szerver nevének megadása
- Felhasználói fiók létrehozása

## 3. Első bejelentkezés és távoli elérés

A telepítés befejezése után újraindítottam a virtuális gépet, majd bejelentkeztem a korábban létrehozott felhasználói fiókkal.

A szerver távoli kezeléséhez SSH-t használtam.

PuTTY segítségével csatlakoztam a szerverhez annak IP-címét és felhasználói fiók adatait használva.

A távoli hozzáféréssel a VMware felületének használta nélkül konfigurálhattam a szervert.

![Távoli szerverelérés](../screenshots/server/ssh.png)

