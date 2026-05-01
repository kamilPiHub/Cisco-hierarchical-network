# Cisco-hierarchical-network

## 1. Opis Techniczny i Architektura

Projekt przedstawia nowoczesną infrastrukturę sieciową zaprojektowaną z myślą o wysokiej dostępności, skalowalności oraz bezpieczeństwie danych.

### Architektura i Topologia
* **Model Hierarchiczny:** Sieć została zaprojektowana w oparciu o trójwarstwowy model Cisco (**Core-Distribution-Access**). Takie podejście zapewnia uporządkowany przepływ ruchu, ułatwia diagnostykę oraz pozwala na łatwą rozbudowę sieci w przyszłości.
* **Topologia Double Diamond:** Zastosowanie pełnej redundancji fizycznej (podwójne okablowanie oraz nadmiarowe urządzenia) eliminuje pojedyncze punkty awarii (SPOF), gwarantując ciągłość pracy nawet w przypadku uszkodzenia pojedynczego elementu.

### Logiczna Segmentacja (VLAN)
W celu zwiększenia bezpieczeństwa i kontroli nad ruchem, sieć została podzielona na działy funkcjonalne:
* **VLAN 10 (Admin):** Obsługa zarządu oraz księgowości.
* **VLAN 20 (Developers):** Dedykowany dla działu IT (adresacja z maską /23).
* **VLAN 30 (Production):** Obsługa segmentu IoT oraz logistyki.
* **VLAN 99 (Native):** Zastosowany dla bezpieczeństwa magistral Trunk.
* **VLAN 100 (Management):** Wydzielony kanał dla ruchu zarządzającego urządzeniami.

### Mechanizmy Niezawodności
* **Wysoka Dostępność (HSRP):** W warstwie CORE wdrożono protokół HSRP zapewniający nadmiarowość bramy domyślnej. Mechanizm **Interface Tracking** monitoruje stan łączy uplink i automatycznie przełącza ruch na router zapasowy w razie awarii.
* **Agregacja Łączy (EtherChannel):** Porty między przełącznikami dystrybucyjnymi są zagregowane, co zwiększa dostępną przepustowość i zapewnia redundancję na poziomie warstwy 2.
* **Standard 802.1Q:** Wykorzystany do trunkingu, co zapewnia spójną transmisję tagowanych ramek VLAN w całej strukturze.

### Bezpieczeństwo i Administracja
* **Brzegowa Ochrona:** Firewall **Cisco ASA 5506-X** realizuje zaawansowaną inspekcję ruchu (Stateful Inspection) oraz dynamiczny NAT, zabezpieczając wyjście do Internetu i chmury Corporate WAN.
* **Kopie Zapasowe:** Administracja odbywa się w bezpiecznym VLAN 100. Centralny serwer **TFTP (10.0.100.250)** odpowiada za przechowywanie aktualnych kopii konfiguracji wszystkich urządzeń sieciowych.

---

## 2. Zestawienie Adresacji IP

### Bramy Domyślne (Default Gateways)

| Jednostka | Adres IP | Maska Sieci |
| :--- | :--- | :--- |
| **VLAN 10** | 10.0.10.1 | 255.255.255.0 |
| **VLAN 20** | 10.0.20.1 | 255.255.254.0 |
| **VLAN 30** | 10.0.30.1 | 255.255.255.0 |
| **VLAN 100** | 10.0.100.1 | 255.255.255.0 |

### Infrastruktura (Adresy Zarządzające - VLAN 100)

| Urządzenie | Adres IP | Uwagi |
| :--- | :--- | :--- |
| **CORE1** | 10.0.100.2 | Routing Warstwy 3 |
| **CORE2** | 10.0.100.3 | Routing Warstwy 3 |
| **DIST1 - DIST4** | 10.0.100.11 - 10.0.100.14 | Warstwa Dystrybucji |
| **ACC1 - ACC7** | 10.0.100.21 - 10.0.100.27 | Warstwa Dostępu |
| **Serwer TFTP** | 10.0.100.250 | Backup konfiguracji |

### Urządzenia Końcowe (Przykładowe PC)

| Host | Rola / Dział | Adres IP |
| :--- | :--- | :--- |
| **PC1** | Management | 10.0.100.10 |
| **PC2 / PC3** | Admin | 10.0.10.10 / 10.0.10.11 |
| **PC4 / PC5** | Developers | 10.0.20.10 / 10.0.20.11 |
| **PC6 / PC7** | Production | 10.0.30.10 / 10.0.30.11 |

### Interfejsy Brzegowe i Serwery Zewnętrzne

| Komponent | Adres IP |
| :--- | :--- |
| **ASA Firewall (Inside)** | 10.2.1.2 (WAN1), 10.2.2.2 (WAN2) |
| **ASA Firewall (Outside)** | 8.8.8.2 |
| **Internet Server** | 8.8.8.1 |
| **Corporate WAN Server** | 9.9.9.10 |
