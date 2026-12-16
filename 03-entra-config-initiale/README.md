# 🔐 Lab IAM – ydtrust

Labo personnel consacré à la **gestion des identités et des accès** (IAM) dans l'écosystème Microsoft :
Active Directory, Microsoft Entra ID et Microsoft 365.

Il sert de support pratique à ma préparation de la certification **Microsoft SC-300** (Identity and Access Administrator).
Chaque lab est documenté avec son objectif, sa mise en place, les tests réalisés et les leçons retenues.

## 🏗️ Architecture

Hébergé sur un serveur **Proxmox VE 9**, dans un réseau de labo isolé (`10.0.0.0/24`), relié à un tenant **Microsoft Entra ID** de test.

```mermaid
flowchart LR
    Internet((Internet)) --- Box[Box FAI]
    Box --- FW01["FW01 - OPNsense<br/>10.0.0.254"]
    FW01 --- DC01["DC01 - Windows Server 2025<br/>AD DS + DNS<br/>10.0.0.10"]
    FW01 --- CLIENT01["CLIENT01 - Windows 11<br/>DHCP"]
    DC01 -.-|"domaine ad.ydtrust.fr"| CLIENT01
    Internet --- Entra["Tenant Microsoft Entra ID<br/>YDTrust Lab"]
```

| Machine | Système | Rôle | IP |
|---|---|---|---|
| FW01 | OPNsense 26.7 | Pare-feu, passerelle, DHCP | 10.0.0.254 |
| DC01 | Windows Server 2025 | Contrôleur de domaine, DNS | 10.0.0.10 |
| CLIENT01 | Windows 11 Entreprise | Poste joint au domaine, poste d'administration | DHCP |

**Domaine Active Directory** : `ad.ydtrust.fr` (NetBIOS : `YDTRUST`)
**Tenant cloud** : YDTrust Lab, avec licences Microsoft 365 E5 et Microsoft Entra ID P2 (essai)

## 📚 Labs

| N° | Lab | Contenu |
|---|---|---|
| 01 | Mise en place de l'infrastructure | Proxmox, réseau isolé, OPNsense, Active Directory, poste client (voir ci-dessous) |
| 03 | [Configuration initiale de Microsoft Entra ID](03-entra-config-initiale/) | Rôles intégrés et personnalisés, unités administratives, délégation, Graph PowerShell, groupes, appareils, domaines |

## ✅ Lab 01 – Mise en place de l'infrastructure

- Réseau de labo isolé sur un pont Proxmox dédié (`vmbr1`), séparé du réseau domestique
- Pare-feu OPNsense : WAN vers la box, LAN vers le labo, DHCP avec le contrôleur de domaine comme DNS
- Windows Server 2025 : pilotes VirtIO, IP fixe, promotion en contrôleur de domaine
- Windows 11 : jonction au domaine `ad.ydtrust.fr`

### Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Perte d'accès Internet sur tout le réseau domestique | Les deux interfaces d'OPNsense étaient sur le même pont : son LAN répondait à la place de la box | Interface LAN déplacée sur un pont isolé (`vmbr1`), interfaces réassignées |
| Interface web d'OPNsense inaccessible | Adresse bloquée par la protection anti-force brute | Vidage de la table `sshlockout` |
| Le client recevait un mauvais serveur DNS | Modifications DHCP d'OPNsense non appliquées | Application des changements, puis renouvellement du bail |

## 🛡️ Bonnes pratiques appliquées

- **Moindre privilège** : chaque compte reçoit le plus petit rôle possible, sur le plus petit périmètre possible
- **Comptes d'urgence** (break-glass) séparés des comptes d'administration quotidiens
- **Administration depuis un poste dédié**, jamais directement depuis le contrôleur de domaine
- **Aucun secret dans le code** : mots de passe saisis au clavier, jamais écrits dans les scripts
- **Données masquées** dans toutes les captures (identifiants de tenant, adresses, mots de passe)
