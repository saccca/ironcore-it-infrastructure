# Hálózati konfiguráció

## Felhasznált technológiák
- Ubuntu Server
- BIND9
- ISC DHCP Server
- TCP/IP

## 1. Hálózati beállítások

A szerver számára statikus IP-címet állítottam be, hogy a rajta futó szolgáltatások állandó IP-címen legyenek elérhetők.

A hálózat védelmét egy előre konfigurált tűzfal biztosította.

| Hálózati elem | Konfiguráció |
|---|---|
| Belső hálózat | 192.168.40.0/24 |
| Szerver IP-címe | 192.168.40.41 |
| Alapértelmezett átjáró | 192.168.40.1 |
| DNS-szerverek | 8.8.8.8, 1.1.1.1 |
| Hálózati interfész | ens33 |

A Netplan konfigurációs fájljainak ellenőrzése:

```bash
ls -l /etc/netplan
```

A konfigurációs fájl létrehozása és szerkesztése:

```bash
sudo nano /etc/netplan/01-netcfg.yaml
```

A konfiguráció tartalma:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.40.41/24]
      gateway4: 192.168.40.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]
```

A hálózati beállítások alkalmazása:

```bash
sudo netplan apply
```

## 2. Hálózati kapcsolat ellenőrzése

A hálózati beállítások alkalmazása után ellenőriztem az alapértelmezett átjáró és egy külső IP-cím elérhetőségét.

```bash
ping 192.168.40.1
ping 8.8.8.8
```

Mindkét ellenőrzés sikeres volt, csomagvesztés nélkül.

## 3. DHCP konfigurálása

Az `/etc/dhcp/dhcpd.conf` konfigurációs fájlban az alábbi alhálózati beállításokat adtam meg:

```conf
subnet 192.168.40.0 netmask 255.255.255.0 {
    range 192.168.40.2 192.168.40.40;
    option routers 192.168.40.1;
    option domain-name-servers 8.8.8.8, 1.1.1.1;
}
```

A DHCP-szolgáltatáshoz tartozó hálózati interfész beállítása:

```bash
sudo nano /etc/default/isc-dhcp-server
```

A szolgáltatáshoz az ens33 hálózati interfészt használtam.
## 4. DHCP-szolgáltatás indítása és ellenőrzése

A szolgáltatás újraindítása:

```bash
sudo systemctl restart isc-dhcp-server
```

A szolgáltatás automatikus indításának engedélyezése:

```bash
sudo systemctl enable isc-dhcp-server
```

A szolgáltatás állapotának ellenőrzése:

```bash
sudo systemctl status isc-dhcp-server
```

Az ellenőrzés során a szolgáltatás aktív, futó állapotban volt (active running).

![DHCP-szolgáltatás ellenőrzése](../screenshots/network/dhcp-status.png)

