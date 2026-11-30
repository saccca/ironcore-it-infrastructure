# Rocket.Chat telepítése és konfigurálása

## Felhasznált technológiák

- Ubuntu Server
- Docker
- Docker Compose
- Rocket.Chat
- MongoDB
- LVM

## 1. Rocket.Chat konfigurálása

A vállalaton belüli kommunikáció biztosításához Rocket.Chat szolgáltatást használtam.

A Rocket.Chat és a hozzá tartozó MongoDB adatbázis Docker-konténerekben fut.

A Docker Compose verziójának ellenőrzése:

```bash
docker-compose -v
```

Átlépés a Rocket.Chat könyvtárába:

```bash
cd rocket-chat
```

A konfigurációs fájl szerkesztése:

```bash
sudo nano docker-compose.yml
```

A felhasznált konténerképek:

- registry.rocket.chat/rocketchat/rocket.chat:latest
- mongo:5.0

A konténerek indítása:

```bash
sudo docker-compose up -d
```

## 2. Tárhelyprobléma és hibakeresés

A Rocket.Chat telepítése során tárhelyproblémába ütköztem.

A probléma megoldásához internetes útmutatók segítségével utánanéztem a háttértár bővítési lehetőségeinek.

A háttértárak és partíciók ellenőrzése:

```bash
lsblk
```

## 3. Tárhely bővítése LVM segítségével

A fizikai kötet átméretezése:

```bash
sudo pvresize /dev/sda3
```

A logikai kötet bővítése a rendelkezésre álló szabad területtel:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
```

A fájlrendszer átméretezése:

```bash
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
```

A tárhely méretének és kihasználtságának ellenőrzése:

```bash
df -h
```

A logikai kötet méretét sikeresen megnöveltem 10 GiB-ról 18,22 GiB-ra.

![Logikai kötet bővítése](../screenshots/rocketchat/rocketchat-storage.png)

## 4. Konténerek indítása

A tárhelyprobléma megoldása után ismét elindítottam a konténereket:

```bash
sudo docker-compose up -d
```

A Rocket.Chat és a MongoDB konténerek létrehozása sikeres volt.

![Konténerek létrehozása](../screenshots/rocketchat/rocketchat-containers.png)

## 5. Rocket.Chat webes felület

A konténerek elindítása után böngészőből megnyitottam a Rocket.Chat webes felületét, és elvégeztem a munkaterület kezdeti konfigurálását.

![Rocket.Chat konfigurálása](../screenshots/rocketchat/rocketchat-setup.png)
