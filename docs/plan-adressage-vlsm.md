# Plan d'Adressage IP VLSM, Référentiel VLAN & Services DHCP

## 1. Découpage Sous-Réseaux (VLSM) et Passerelles

| Zone / VLAN                        | Sous-réseau       | Masque            | Plage utilisable            | Affectations statiques / DHCP                                           | Passerelle (VIP)                            |
|:---------------------------------- |:----------------- |:----------------- |:--------------------------- |:----------------------------------------------------------------------- |:------------------------------------------- |
| **VLAN 10 — Servers**              | `10.8.10.0/26`    | `255.255.255.192` | `.1` – `.62`                | `.1` HQDCSRV · `.2` HQINFRASRV · `.3` HQMAILSRV · `.4` HQFWSRV          | `10.8.10.62` (HSRP SW1 `.60`, SW2 `.61`)    |
| **VLAN 20 — Clients**              | `10.8.20.0/23`    | `255.255.254.0`   | `10.8.20.1` – `10.8.21.254` | `.1` HQINFRASRV · DHCP failover `10.8.20.10` – `10.8.21.250`            | `10.8.21.254` (HSRP SW1 `.252`, SW2 `.253`) |
| **VLAN 30 — DMZ Publique**         | `217.8.160.0/29`  | `255.255.255.248` | `.1` – `.6`                 | `.1` HQFWSRV (DNAT vers HQWEBSRV)                                       | `217.8.160.6` (HSRP EDGE1 `.4`, EDGE2 `.5`) |
| **DMZ Interne**                    | `10.8.30.0/30`    | `255.255.255.252` | `.1` – `.2`                 | `.1` HQWEBSRV                                                           | `10.8.30.2` (HQFWSRV)                       |
| **VLAN 40 — Guest**                | `10.8.40.0/24`    | `255.255.255.0`   | `.1` – `.253`               | DHCP WLC `.10` – `.240` (Internet seul, blocage RFC1918)                | `10.8.40.254` (HSRP SW1 `.252`, SW2 `.253`) |
| **VLAN 50 — IoT**                  | `10.8.50.0/24`    | `255.255.255.0`   | `.1` – `.253`               | DHCP WLC `.10` – `.240` (isolé, sans routage)                           | `10.8.50.254` (passerelle locale isolée)    |
| **VLAN 99 — Management**           | `10.8.99.0/26`    | `255.255.255.192` | `.1` – `.62`                | `.1` SUPSRV · `.2` HQWLC · `.3` ACCSW1 · `.4` ACCSW2 · DHCP `.20`–`.55` | `10.8.99.62` (HSRP SW1 `.60`, SW2 `.61`)    |
| **VLAN 100 — CORESW1-EDGE1**       | `10.8.254.0/30`   | `255.255.255.252` | `.1` – `.2`                 | `.1` CORESW1                                                            | `10.8.254.2` (EDGE1)                        |
| **VLAN 200 — CORESW2-EDGE2**       | `10.8.254.4/30`   | `255.255.255.252` | `.5` – `.6`                 | `.5` CORESW2                                                            | `10.8.254.6` (EDGE2)                        |
| **VLAN 300 — iBGP Peering**        | `10.8.254.8/30`   | `255.255.255.252` | `.9` – `.10`                | `.9` EDGE1 · `.10` EDGE2 (transit L2 via CORESW1/2)                     | —                                           |
| **MAN EDGE1-WANRTR (`dot1q 13`)**  | `10.8.254.12/30`  | `255.255.255.252` | `.13` – `.14`               | `.13` EDGE1 (OSPF cost 10 — chemin nominal)                             | `10.8.254.14` (WANRTR VRF MAN)              |
| **MAN EDGE2-WANRTR (`dot1q 15`)**  | `10.8.254.16/30`  | `255.255.255.252` | `.17` – `.18`               | `.17` EDGE2 (OSPF cost 100 — chemin de secours)                         | `10.8.254.18` (WANRTR VRF MAN)              |
| **MAN WANRTR-REMFW**               | `10.116.8.0/30`   | `255.255.255.252` | `.1` – `.2`                 | `.1` REMFW                                                              | `10.116.8.2` (WANRTR VRF MAN)               |
| **Site Remote LAN**                | `10.8.100.0/25`   | `255.255.255.128` | `.1` – `.126`               | `.1` REMDCSRV · `.2` REMINFRASRV · DHCP failover `.20`–`.120`           | `10.8.100.126` (REMFW)                      |
| **INET EDGE1-WANRTR (`dot1q 14`)** | `91.8.222.96/30`  | `255.255.255.252` | `.97` – `.98`               | `.97` EDGE1 (eBGP AS 65816 ↔ AS 65830)                                  | `91.8.222.98` (WANRTR VRF INET)             |
| **INET EDGE2-WANRTR (`dot1q 16`)** | `31.8.126.12/30`  | `255.255.255.252` | `.13` – `.14`               | `.13` EDGE2 (AS-Path prepend `65816 65816`)                             | `31.8.126.14` (WANRTR VRF INET)             |
| **Bloc Public PI (VPN & Mail)**    | `191.8.157.32/28` | `255.255.255.240` | `.33` – `.46`               | `.33` NAT/PAT vers `10.8.10.2:4443` (VPN) & `10.8.10.3:80,443`          | Annoncé en BGP (AS 65816)                   |
| **Internet Simulé (`vmbr0`)**      | `8.8.8.0/29`      | `255.255.255.248` | `.1` – `.6`                 | `.1` DNSSRV · `.2` INETSRV · `.4` VPNCLT · `.5` INETCLT                 | `8.8.8.6` (WANRTR VRF INET)                 |

---

## 2. Référentiel des VLAN (Domaine VTPv2 `sae501.org`)

| VLAN ID            | Nom                          | Rôle                                        | SVI / Passerelle                    | Mode VTP / Portée                                   |
|:------------------ |:---------------------------- |:------------------------------------------- |:----------------------------------- |:--------------------------------------------------- |
| **10**             | `Servers`                    | Serveurs HQ et authentification AD pare-feu | `10.8.10.62` (HSRP `CORESW1/2`)     | Créé sur `CORESW1/2` (Server) → `ACCSW1/2` (Client) |
| **20**             | `Clients`                    | Postes HQ + SSID `Worldskills-8`            | `10.8.21.254` (HSRP `CORESW1/2`)    | Propagé VTPv2                                       |
| **30**             | `DMZ`                        | DMZ publique (`217.8.160.0/29`)             | `217.8.160.6` (HSRP `EDGE1/2`)      | L2 sur switches, routage sur `EDGE1/2`              |
| **40**             | `Guest`                      | Wi-Fi invités (SSID `Guest-8`)              | `10.8.40.254` (HSRP `CORESW1/2`)    | Propagé VTPv2                                       |
| **50**             | `IoT`                        | Wi-Fi IoT isolé (SSID `IOT-8`)              | `10.8.50.254` (isolé, sans routage) | Propagé VTPv2 ; ACL anti-rebond                     |
| **99**             | `Management`                 | Administration réseau, WLC, AP, supervision | `10.8.99.62` (HSRP `CORESW1/2`)     | Propagé VTPv2 ; ACL SSH VTY                         |
| **100**            | `CORESW1-EDGE1`              | Liaison L3 `CORESW1` ↔ `EDGE1`              | `10.8.254.1` ↔ `.2`                 | Propagé VTPv2                                       |
| **200**            | `CORESW2-EDGE2`              | Liaison L3 `CORESW2` ↔ `EDGE2`              | `10.8.254.5` ↔ `.6`                 | Propagé VTPv2                                       |
| **300**            | `IBGP_peering`               | Peering iBGP `EDGE1` ↔ `EDGE2`              | `10.8.254.9` ↔ `.10`                | Transit L2 via `CORESW1/2`                          |
| **666**            | `Blackhole`                  | VLAN natif des trunks + ports inutilisés    | Aucune SVI                          | Ports libres : `access vlan 666` + `shutdown`       |
| **13, 14, 15, 16** | *Sous-interfaces WAN 802.1Q* | `EDGE1/2` ↔ `WANRTR` (`VRF MAN` / `INET`)   | Encapsulation L3 directe            | Hors base VLAN VTP                                  |

---

## 3. Paramètres DHCP Failover, Wi-Fi et Multi-NIC

| Étendue / Équipement            | Serveur primaire / secondaire                                                            | Plage et options                                                                                             | Relais / Routage                                              |
|:------------------------------- |:---------------------------------------------------------------------------------------- |:------------------------------------------------------------------------------------------------------------ |:------------------------------------------------------------- |
| **VLAN 20 — Clients**           | `HQINFRASRV` (`10.8.10.2`) / `HQMAILSRV` (`10.8.10.3`), failover 50/50                   | `10.8.20.10` – `10.8.21.250` (`/23`), GW `10.8.21.254`, DNS `10.8.10.1`, domaine `hq.sae501.org`, bail 2h    | `ip helper-address 10.8.10.2` et `10.8.10.3` sur SVI `Vlan20` |
| **VLAN 99 — Management**        | `HQINFRASRV` (`10.8.10.2`) / `HQMAILSRV` (`10.8.10.3`), failover 50/50                   | `10.8.99.20` – `10.8.99.55` (`/26`), GW `10.8.99.62`, DNS `10.8.10.1`, domaine `sae501.org`, bail 2h         | `ip helper-address 10.8.10.2` et `10.8.10.3` sur SVI `Vlan99` |
| **Site Remote LAN**             | `REMDCSRV` (`10.8.100.1`) / `REMINFRASRV` (`10.8.100.2`), failover 50/50                 | `10.8.100.20` – `10.8.100.120` (`/25`), GW `10.8.100.126`, DNS `10.8.100.1` / `.2`, domaine `rem.sae501.org` | DDNS activé sur `rem.sae501.org` (segment L2 local)           |
| **VLAN 40 — Guest (`Guest-8`)** | `HQWLC` (`10.8.99.2`)                                                                    | `10.8.40.10` – `10.8.40.240` (`/24`), GW `10.8.40.254`                                                       | Portail captif local ; accès Internet seul, blocage RFC1918   |
| **VLAN 50 — IoT (`IOT-8`)**     | `HQWLC` (`10.8.99.2`)                                                                    | `10.8.50.10` – `10.8.50.240` (`/24`), GW `10.8.50.254`                                                       | Auth MAC, débit max 1 Mbit/s, aucun routage inter-VLAN ni WAN |
| **HQINFRASRV (Multi-NIC)**      | 2 vNIC : VLAN 10 (`10.8.10.2/26`) et VLAN 20 (`10.8.20.1/23`)                            | Passerelle par défaut unique sur VLAN 10 (`10.8.10.62`)                                                      | Aucune passerelle sur VLAN 20 (évite le routage asymétrique)  |
| **HQFWSRV (Multi-NIC)**         | 3 vNIC : VLAN 30 (`217.8.160.1/29`), VLAN 10 (`10.8.10.4/26`), DMZ int. (`10.8.30.2/30`) | Passerelle par défaut unique sur VLAN 30 (`217.8.160.6`)                                                     | VLAN 10 réservé à l'authentification AD                       |
