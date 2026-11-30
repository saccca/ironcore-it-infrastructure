# A rendszer tesztelése

A rendszer kialakítása után ellenőriztem a szolgáltatások működését és a felhasználói jogosultságokat.

## 1. Tesztesetek

| Tesztelt funkció | Elvárt eredmény | Tényleges eredmény |
|---|---|---|
| Postafiók létrehozása üzemeltetőként | Sikeres | Sikeres |
| Postafiók létrehozása dolgozóként | Tiltott | Tiltott |
| E-mail küldése | Sikeres | Sikeres |
| Saját e-mailek olvasása | Sikeres | Sikeres |
| Más felhasználó e-mailjeinek olvasása | Tiltott | Tiltott |
| Bejelentkezés a Rocket.Chat rendszerébe | Sikeres | Sikeres |
| Bejelentkezés nem létező felhasználóval | Sikertelen | Sikertelen |
| Vállalati weboldal elérése | Sikeres | Sikeres |
| Távoli szerverelérés SSH segítségével | Sikeres | Sikeres |

## 2. Jogosultságok ellenőrzése

A tesztelés során nemcsak a szolgáltatások működését, hanem a jogosulatlan hozzáférések korlátozását is ellenőriztem.

## 3. Tesztelési eredmények

A táblázatban szereplő tesztek tényleges eredményei megfeleltek az elvárt eredményeknek.
