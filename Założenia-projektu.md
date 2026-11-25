# Projekt i wdrożenie sieci firmowej z segmentacją VLAN, infrastrukturą Wi-Fi (MikroTik) oraz usługą Active Directory

---

## 1\. Założenia i architektura projektu

Celem projektu jest zaprojektowanie, wdrożenie oraz przetestowanie bezpiecznej i skalowalnej infrastruktury sieciowej dla małego przedsiębiorstwa. Środowisko obejmuje:

* **10 stanowisk roboczych** (komputery stacjonarne z systemem Windows 11 Pro),  
* **2 punkty dostępowe Wi-Fi 6** (rozmieszczone na parterze i piętrze, zasilane przez PoE+),  
* **2 drukarki sieciowe** (wydzielone do osobnej podsieci),  
* **Serwerownię** opartą o szafę RACK wyposażoną w router brzegowy, zarządzalny przełącznik PoE, serwer główny z kontrolerem domeny Active Directory / DNS oraz serwer kopii zapasowych NAS.

### Kluczowe mechanizmy bezpieczeństwa i architektury:

1. **Segmentacja ruchu (IEEE 802.1Q VLAN):** rozdzielenie ruchu pracowników, gości, serwerów produkcyjnych, drukarek, dedykowanego ruchu kopii zapasowych (`VLAN 50`), interfejsów zarządzających (`VLAN 99`) oraz nieużywanych portów (`VLAN 999`).  
2. **Dedykowana sieć Backup (`VLAN 50`):** fizyczne i logiczne odseparowanie ruchu kopii zapasowych (Dell R730 ↔ QNAP) w warstwie L2 na przełączniku `CRS328`, bez dostępu ze stacji roboczych (ochrona przed atakami typu ransomware).  
3. **Hardening portów (`VLAN 999` – Parking):** przypisanie wszystkich wolnych portów przełącznika oraz wartości *Native VLAN (PVID)* na portach *Trunk* do odizolowanego `VLAN 999` bez routingu L3 oraz wyłączenie nieużywanych interfejsów fizycznych.  
4. **Łącze szkieletowe 10 Gbps (SFP+):** połączenie routera `RB4011iGS` ze switchem `CRS328-24P-4S+RM` w celu zapewnienia wysokiej przepustowości przy routingu między VLAN-ami (*Inter-VLAN Routing*).  
5. **Centralne zarządzanie siecią bezprzewodową (CAPsMAN):** kontroler Wi-Fi na routerze głównym zarządzający obydwoma punktami dostępowymi `cAP ax` wraz z obsługą szybkiego roamingu (802.11r/k/v).  
6. **Centralne uwierzytelnianie (Active Directory):** zarządzanie tożsamościami użytkowników, komputerami oraz politykami bezpieczeństwa (GPO) z poziomu serwera Windows Server.

