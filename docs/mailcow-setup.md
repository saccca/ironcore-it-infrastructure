# Mailcow és SOGo telepítése

## Felhasznált technológiák

- Ubuntu Server
- Docker
- Docker Compose
- Git
- Mailcow
- SOGo

## 1. Mailcow telepítése

A vállalaton belüli elektronikus levelezés biztosításához Mailcow levelezőrendszert használtam.

A Mailcow komponensei Docker-konténerekben futnak.

Rendszergazdai jogosultság megszerzése:

```bash
sudo -i
```

Átlépés az opt könyvtárba:

```bash
cd /opt
```

A Mailcow letöltése GitHubról:

```bash
git clone https://github.com/mailcow/mailcow-dockerized
```

Átlépés a letöltött könyvtárba:

```bash
cd mailcow-dockerized
```

## 2. Mailcow konfigurálása

A konfigurációs fájl létrehozásához a Mailcow saját konfigurációs szkriptjét használtam:

```bash
./generate_config.sh
```

A szkript segítségével megadhatók a levelezőszerver működéséhez szükséges alapvető beállítások.

A létrehozott konfigurációs fájl:

`/opt/mailcow-dockerized/mailcow.conf`

## 3. Docker-konténerek indítása

A működéshez szükséges konténerképek letöltése:

```bash
docker compose pull
```

A konténerek létrehozása és háttérben történő indítása:

```bash
docker compose up -d
```

![Mailcow konténerek indítása](../screenshots/mailcow/mailcow-containers.png)

## 4. Mailcow adminisztrációs felület

A konténerek elindítása után böngészőből megnyitottam a Mailcow adminisztrációs felületét.

Az adminisztrációs felületen ellenőriztem a rendszer állapotát és az erőforrás-kihasználtságot.

![Mailcow adminisztrációs felület](../screenshots/mailcow/mailcow-dashboard.png)

## 5. SOGo

A Mailcow részeként működő SOGo webes felületet biztosít a felhasználók számára.

Főbb funkciói:

- E-mailek küldése és fogadása
- Naptárkezelés
- Feladatkezelés
- Névjegyek kezelése
