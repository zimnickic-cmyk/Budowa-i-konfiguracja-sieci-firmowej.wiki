

Przyjęto prywatną adresację z klasy C (`192.168.X.0/24`), gdzie trzeci oktet adresu IP odpowiada identyfikatorowi VLAN-u.

| ID VLAN | Nazwa sieci | Podsieć / Maska | Brama domyślna | Zakres DHCP | Serwery DNS (DHCP) | Przeznaczenie i polityka dostępu |
| :---- | :---- | :---- | :---- | :---- | :---- | :---- |
| **VLAN 10** | `PRACOWNICY` | `192.168.10.0/24` | `192.168.10.1` | `.100 – .200` | `192.168.30.10` | Stacje robocze LAN (10x PC) oraz firmowe Wi-Fi |
| **VLAN 20** | `GOSCIE` | `192.168.20.0/24` | `192.168.20.1` | `.50 – .250` | `1.1.1.1`, `8.8.8.8` | Odizolowana sieć Wi-Fi dla gości (wyłącznie dostęp do Internetu) |
| **VLAN 30** | `SERWERY` | `192.168.30.0/24` | `192.168.30.1` | *Wyłączone* | `192.168.30.10` | Kontroler domeny AD/DNS oraz udziały sieciowe |
| **VLAN 40** | `DRUKARKI` | `192.168.40.0/24` | `192.168.40.1` | *Wyłączone* | `192.168.30.10` | Urządzenia drukujące i wielofunkcyjne |
| **VLAN 50** | `BACKUP` | `192.168.50.0/24` | *Brak (izolacja L2)* | *Wyłączone* | *Brak* | Dedykowana sieć kopii zapasowych (Dell NIC2 ↔ QNAP Port 1\) |
| **VLAN 99** | `MANAGEMENT` | `192.168.99.0/24` | `192.168.99.1` | *Wyłączone* | `192.168.30.10` | Interfejsy zarządzające urządzeń sieciowych, iDRAC i NAS |
| **VLAN 999** | `PARKING` | *Brak (Blackhole)* | *Brak* | *Wyłączone* | *Brak* | Nieużywane porty switcha oraz Native VLAN na portach Trunk |
