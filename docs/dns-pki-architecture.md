# Architecture Split-DNS, DNSSEC et PKI

## 1. Résolution Split-DNS (`sae501.org` / `ext-sae501.org`)

| Vue / Zone                | Serveur Autoritaire          | Type    | Enregistrement               | Cible                  | Rôle                                    |
|:------------------------- |:---------------------------- |:------- |:---------------------------- |:---------------------- |:--------------------------------------- |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `A`     | `hqinfrasrv.sae501.org`      | `10.8.10.2`            | Infrastructure HQ (DHCP, NTP, VPN, SMB) |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `A`     | `hqmailsrv.sae501.org`       | `10.8.10.3`            | Messagerie / Webmail Roundcube          |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `A`     | `hqfwsrv.sae501.org`         | `217.8.160.1`          | Interface DMZ publique pare-feu         |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `CNAME` | `www.sae501.org`             | `hqfwsrv.sae501.org`   | Portail web entreprise                  |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `CNAME` | `authentication.sae501.org`  | `hqfwsrv.sae501.org`   | Portail authentifié AD                  |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `CNAME` | `webmail.sae501.org`         | `hqmailsrv.sae501.org` | Accès direct Webmail en interne         |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `MX`    | `sae501.org`                 | `hqmailsrv.sae501.org` | Priorité 10                             |
| Interne `sae501.org`      | `HQDCSRV` (`10.8.10.1`)      | `A`     | `vpn.sae501.org`             | `191.8.157.33`         | Terminaison OpenVPN (TCP/UDP 4443)      |
| Interne `hq.sae501.org`   | `HQDCSRV` (`10.8.10.1`)      | `A`     | `hqdcsrv.hq.sae501.org`      | `10.8.10.1`            | Contrôleur de domaine racine & Sub-CA   |
| Interne `rem.sae501.org`  | `REMDCSRV` (`10.8.100.1`)    | `A`     | `remdcsrv.rem.sae501.org`    | `10.8.100.1`           | Contrôleur de domaine enfant Remote     |
| Interne `rem.sae501.org`  | `REMINFRASRV` (`10.8.100.2`) | `A`     | `reminfrasrv.rem.sae501.org` | `10.8.100.2`           | DNS secondaire, DHCP failover & DFS     |
| Publique `sae501.org`     | `DNSSRV` (`8.8.8.1`)         | `A`     | `hqfwsrv.sae501.org`         | `217.8.160.1`          | Entrée publique HTTP/HTTPS/RDS          |
| Publique `sae501.org`     | `DNSSRV` (`8.8.8.1`)         | `A`     | `vpn.sae501.org`             | `191.8.157.33`         | Point d'entrée OpenVPN externe          |
| Publique `sae501.org`     | `DNSSRV` (`8.8.8.1`)         | `A`     | `webmail.sae501.org`         | `191.8.157.33`         | Webmail publié via NAT/PAT              |
| Publique `ext-sae501.org` | `DNSSRV` (`8.8.8.1`)         | `A`     | `inetsrv.ext-sae501.org`     | `8.8.8.2`              | Serveur Web HA & FTPS externe           |

## 2. DNSSEC et Hiérarchie PKI

* **Chaîne de transfert DNS :** Redirecteurs conditionnels mutuels entre `rem.sae501.org`, `hq.sae501.org` et `sae501.org` (`REMDCSRV` ↔ `HQDCSRV`), puis transfert des requêtes externes vers `DNSSRV` (`8.8.8.1`).
* **Sécurisation DNSSEC :** Signatures KSK/ZSK actives sur les zones internes (`HQDCSRV`, `REMDCSRV`) et externes (`DNSSRV` sous BIND9).
* **Hiérarchie PKI :**
  1. **Autorité Racine (`WSFR-ROOT-CA`) :** Déployée sous OpenSSL (clé RSA 4096 bits, validité 10 ans) sur `DNSSRV` (`8.8.8.1`).