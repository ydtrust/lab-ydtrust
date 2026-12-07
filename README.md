# 🔐 Lab IAM – ydtrust

Labo personnel pour préparer les certifications **Microsoft SC-300** (Identity and Access Administrator) puis **SC-500** (Cloud and AI Security Engineer).

Objectif : reproduire un environnement d'entreprise hybride (Active Directory + Microsoft Entra ID) et le sécuriser, y compris pour les **identités des agents IA**.

## 🏗️ Architecture

Hébergé sur un serveur **Proxmox VE 9**, dans un réseau de labo isolé (`10.0.0.0/24`).

```mermaid
flowchart LR
    Internet((Internet)) --- Box[Box FAI]
    Box --- FW01[FW01 - OPNsense<br/>10.0.0.254]
    FW01 --- DC01[DC01 - Windows Server 2025<br/>AD DS + DNS<br/>10.0.0.10]
    FW01 --- CLIENT01[CLIENT01 - Windows 11<br/>DHCP]
      DC01 -.-|"domaine ad.ydtrust.fr"| CLIENT01
```

| Machine | Système | Rôle | IP |
|---|---|---|---|
| FW01 | OPNsense 26.7 | Pare-feu, passerelle, DHCP | 10.0.0.254 |
| DC01 | Windows Server 2025 | Contrôleur de domaine, DNS | 10.0.0.10 |
| CLIENT01 | Windows 11 Entreprise | Poste utilisateur joint au domaine | DHCP |

**Domaine Active Directory :** `ad.ydtrust.fr` (NetBIOS : `YDTRUST`)

## ✅ Étape 1 – Mise en place du labo

- Réseau de labo isolé sur un pont Proxmox dédié
- Pare-feu OPNsense : WAN vers la box, LAN vers le labo, DHCP
- Windows Server 2025 : pilotes VirtIO, IP fixe, promotion en contrôleur de domaine
- DHCP configuré pour distribuer le DNS du contrôleur de domaine
- Poste Windows 11 joint au domaine et connexion avec un compte du domaine

## 🛠️ Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| Perte d'Internet sur tout le réseau maison | Les deux cartes réseau d'OPNsense étaient sur le réseau maison : le LAN d'OPNsense prenait l'IP de la box (192.168.1.1) | Carte LAN déplacée sur le pont du labo, carte WAN déconnectée pendant l'installation |
| Interfaces WAN/LAN inversées après l'installation | La configuration du mode « live » a été reprise | Réattribution des interfaces depuis la console |
| Interface web d'OPNsense injoignable | Protection anti-brute-force après plusieurs mauvais mots de passe | Déblocage de l'IP (`pfctl -t sshlockout -T flush`) |
| Le client recevait le mauvais DNS | Les modifications DHCP n'avaient pas été appliquées | Bouton « Appliquer » + renouvellement du bail |
| Promotion du contrôleur de domaine échouée | Commande mal saisie, opération interrompue | Commande relancée et vérifiée avec `whoami` / `Get-ADDomain` |
| Impossible de taper `\` dans la console | Clavier AZERTY (Mac) vers Windows via noVNC | Jonction au domaine via `sysdm.cpl` sans préfixe de domaine |

## 🗺️ Prochaines étapes

- [ ] Structure AD : unités d'organisation et utilisateurs créés en PowerShell
- [ ] Tenant Microsoft 365 et synchronisation AD → Entra ID
- [ ] MFA, accès conditionnel, PIM
- [ ] Gouvernance des accès et revues d'accès
- [ ] Sécurisation de l'identité d'un agent IA
