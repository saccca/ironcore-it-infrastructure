# Felhasználó- és jogosultságkezelés

## Felhasznált technológiák

- Mailcow
- SOGo
- Rocket.Chat

## 1. Levelezési fiókok létrehozása

A vállalat munkatársai számára a Mailcow adminisztrációs felületén postafiókokat hoztam létre.

A postafiókokhoz az ironcore.lan domaint használtam.

| Beállítás | Érték |
|---|---|
| Domain | ironcore.lan |
| Postafiókkvóta | 50 MiB |
| Levelezési protokollok | IMAP, POP3, SMTP |

A létrehozott fiókokkal a felhasználók a SOGo webes felületén keresztül érhették el levelezésüket.

![Létrehozott postafiókok](../screenshots/users/mailcow-users.png)

## 2. Levelezőlista létrehozása

A SOGo felületén a csoportos levelezés biztosításához létrehoztam egy Dolgozók nevű levelezőlistát.

A személyes címjegyzékben létrehozott listához hozzáadtam a kiválasztott felhasználókat.

A levelezőlista segítségével egyszerre több munkatársnak küldhető üzenet.

![Dolgozók levelezőlista](../screenshots/users/mailing-list.png)

## 3. Rocket.Chat felhasználók létrehozása

A Rocket.Chat adminisztrációs felületén felhasználói fiókokat hoztam létre a vállalat munkatársai számára.

## 4. Korlátozott hozzáférésű chatszoba

Az üzemeltetéssel kapcsolatos belső kommunikáció biztosításához létrehoztam egy Uzemeltetok nevű chatszobát.

A csatornát korlátozott hozzáférésűre állítottam be, így a felhasználók csak meghívással csatlakozhattak.

A csatorna létrehozásakor megadtam a hozzáféréssel rendelkező tagokat.

![Korlátozott hozzáférésű chatszoba konfigurálása](../screenshots/users/private-channel.png)
