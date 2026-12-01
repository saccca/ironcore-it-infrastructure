# Biztonsági mentés

## 1. A biztonsági mentés célja

A projekt során biztonsági mentést valósítottam meg a szerveren tárolt adatok védelme érdekében.

A mentés célja az adatvesztés kockázatának csökkentése és az adatok későbbi visszaállításának biztosítása.

## 2. Mappaszerkezet

| Elérési út | Szerepe |
|---|---|
| /backup | Biztonsági mentések tárolása |
| /scripts | Mentési szkriptek helye |
| /var/www/html | Weboldal fájljai |
| /opt/mailcow-dockerized | Levelezőrendszer könyvtára |

## 3. Mentési folyamat

A biztonsági mentést szkript segítségével valósítottam meg.

A projekt dokumentációjában meghatározott mentési követelmények:

- A weboldal havi mentése.
- A szerveren tárolt adatok napi mentése.
- A mentések tárolása a /backup könyvtárban.
