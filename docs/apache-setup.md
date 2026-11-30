# Apache webszerver konfigurálása

## Felhasznált technológiák

- Ubuntu Server
- Apache2
- HTTP
- WinSCP

## 1. Apache webszerver és port konfigurálása

A vállalati weboldal elérhetőségének biztosításához Apache webszervert használtam.

Mivel a Mailcow a 80-as portot használta, az Apache számára a 8080-as portot állítottam be.

A konfigurációs fájl szerkesztése:

```bash
sudo nano /etc/apache2/ports.conf
```

Az Apache HTTP-portjának beállítása:

```conf
Listen 8080
```

A szolgáltatás újraindítása:

```bash
systemctl restart apache2
```

![Apache konfigurálása](../screenshots/apache/apache-config.png)

## 2. Szolgáltatások portjai

| Szolgáltatás | Port |
|---|---|
| Mailcow | 80 |
| Apache | 8080 |
| Rocket.Chat | 3000 |

## 3. Weboldal feltöltése

A csapattársaim által elkészített weboldal fájljait WinSCP segítségével töltöttem fel a szerverre.

A weboldal fájljainak elérési útvonala:

`/var/www/html/`

A weboldal kezdőlapját index.html néven helyeztem el a könyvtárban.

![Weboldal feltöltése WinSCP segítségével](../screenshots/apache/website-upload.png)

## 4. Tesztelés

A webszerver működését böngészőből ellenőriztem.

Először az Apache alapértelmezett oldalának elérhetőségét ellenőriztem, majd a feltöltött vállalati weboldal működését teszteltem.

A weboldal az alábbi címen sikeresen betöltődött:

`http://192.168.40.41:8080/index.html`

![A működő vállalati weboldal](../screenshots/apache/website.png)
