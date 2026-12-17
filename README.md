# SAE 501 — Conception et Sécurisation d'une Infrastructure Multi-Sites Haute Disponibilité

Déploiement complet d'une architecture réseau et système d'entreprise multi-sites (**Siège HQ** et **Site Distant Remote**) intégrant la redondance de niveau 2 et 3, le routage dynamique inter-sites, l'isolation de trafic opérateur (VRF), le filtrage périmétrique et une infrastructure PKI / Split-DNS sécurisée.

---

## Architecture Générale

L'infrastructure repose sur une segmentation stricte par zones fonctionnelles (domaine `sae501.org`, sous-domaines `hq.sae501.org` et `rem.sae501.org`) :

* **Cœur & Accès Siège (`CORESW1`, `CORESW2`, `ACCSW1`, `ACCSW2`) :** Commutation Rapid-PVST, agrégation de liens LACP (`Port-Channel1`), distribution VLAN via VTPv2 et redondance des passerelles par HSRP avec bascule automatique sur perte de lien montant.
* **Bordure & WAN (`EDGE1`, `EDGE2`, `WANRTR`) :** Double attachement vers le réseau privé d'entreprise (**MAN** — OSPF Area 8 authentifié MD5) et vers Internet (**INET** — peering eBGP AS 65816 ↔ AS 65830 et iBGP), avec ingénierie de trafic (chemin nominal via `EDGE1`, secours automatique via `EDGE2`) et isolation VRF-Lite côté opérateur.
* **Sécurité & DMZ (`HQFWSRV`, `REMFW`) :** Filtrage stateful et traduction d'adresses (NAT/PAT) pour les services exposés (Web/RDS en DMZ, OpenVPN et Webmail sur bloc public PI `191.8.157.32/28`), et contrôle strict des flux inter-sites Active Directory / DFS / DHCP Failover.
* **Identité, DNS & PKI (`HQDCSRV`, `REMDCSRV`, `DNSSRV`) :** Forêt Active Directory multi-sites, Split-DNS interne/externe signé DNSSEC et hiérarchie PKI à deux niveaux (AC Racine OpenSSL hors-ligne / AC Subordonnée ADCS).

---

## Schémas d'Architecture

* [Topologie Physique Simplifiée](docs/schemas/Physique_simplifiee.jpg)
* [Topologie Physique Détaillée](docs/schemas/Physique_détaillee.jpg)
* [Architecture Niveau 2 (VLAN, Trunks, STP, LACP)](docs/schemas/Couche_2.jpg)
* [Architecture Niveau 3 (Routage OSPF, BGP, VRF, HSRP)](docs/schemas/Routage.jpg)
* [Architecture DNS & PKI](docs/schemas/DNS.jpg)

---

## Structure du Dépôt

```text
sae501-architecture-reseau-securisee/
├── README.md
├── docs/
│   ├── plan-adressage-vlsm.md
│   ├── dns-pki-architecture.md
│   └── schemas/
└── configs/
    ├── switching/
    │   ├── CORESW1.cfg
    │   ├── CORESW2.cfg
    │   ├── ACCSW1.cfg
    │   └── ACCSW2.cfg
    ├── routing-wan/
    │   ├── EDGE1.cfg
    │   ├── EDGE2.cfg
    │   └── WANRTR.cfg
    └── security/
        ├── REMFW.cfg
```