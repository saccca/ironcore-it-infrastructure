# Docker telepítése és konfigurálása

## Felhasznált technológiák

- Ubuntu Server 24.04.2 LTS
- Docker
- Docker Compose

## 1. Docker telepítése

A Mailcow és a Rocket.Chat konténerizált futtatásához Docker-környezetet alakítottam ki.

A Docker telepítéséhez a hivatalos telepítőszkriptet használtam:

```bash
sudo curl -sSL https://get.docker.com/ | CHANNEL=stable sh
```

Automatikusan települtek a Docker működéséhez szükséges csomagok.

## 2. Docker Compose

A csomaglista frissítése:

```bash
sudo apt update
```

A Docker Compose plugin telepítése:

```bash
sudo apt install docker-compose-plugin
```

A parancs futtatásakor a Docker Compose plugin már telepítve volt.

A Docker Compose segítségével több konténerből álló szolgáltatások konfigurálhatók és futtathatók.

## 3. Jogosultsági probléma kezelése

A Docker beállításainak ellenőrzése során az alábbi parancsot használtam:

```bash
sudo docker info | grep selinux
```

## Eredmény

A telepített Docker-környezet biztosította az alapot a Mailcow és a Rocket.Chat konténerizált futtatásához.
