# 03 · Configuration initiale de Microsoft Entra ID

> Lab réalisé dans le cadre de ma préparation à la certification **Microsoft SC-300** (Identity and Access Administrator).
> Tenant de lab : **YDTrust Lab**, une entreprise fictive avec des services RH, IT et Direction.

## Objectif

Mettre en place les fondations d'un tenant Entra ID selon le principe du **moindre privilège** :
chaque administrateur reçoit le plus petit rôle possible, sur le plus petit périmètre possible.

## Ce qui a été mis en place

| Domaine | Réalisation |
|---|---|
| Image de marque | Page de connexion personnalisée (arrière-plan, logos, texte de support) |
| Tenant | Contacts techniques et de confidentialité, paramètres de sécurité par défaut |
| Délégation | Unités administratives AU-RH et AU-Direction (gestion restreinte) |
| Rôles | Rôles intégrés à portée limitée et rôle personnalisé limité à une application |
| Applications | Délégation de la création d'applications (Développeur d'applications) |
| Groupes | Création restreinte, stratégie de noms, expiration des groupes Microsoft 365 |
| Appareils | Limite d'appareils par utilisateur |
| Domaines | Ajout d'un domaine personnalisé et procédure de vérification DNS |
| Automatisation | Création d'utilisateurs, d'AU et d'attributions de rôles avec Microsoft Graph PowerShell |

## Organisation du tenant

| Service | Utilisateurs | Rôle délégué |
|---|---|---|
| RH | Responsable RH + 2 employés | Helpdesk Administrator, limité à **AU-RH** |
| IT | Administratrice + technicien support | User Administrator, Application Developer, rôle personnalisé |
| Direction | Directeur | Protégé dans **AU-Direction** (gestion restreinte) |
| Urgence | 2 comptes break-glass | Global Administrator, exclus de l'usage quotidien |

---

## 1. Image de marque (Company branding)

Personnalisation de la page de connexion pour que les utilisateurs reconnaissent leur entreprise et repèrent plus facilement une fausse page (hameçonnage).

![Page de connexion personnalisée](captures/01-branding.png)

**À retenir** : l'arrière-plan est limité à 300 Ko, et le déploiement peut prendre jusqu'à une heure.

## 2. Délégation avec une unité administrative (AU-RH)

**Besoin** : la responsable RH doit pouvoir réinitialiser les mots de passe des employés RH, et de personne d'autre.

**Mise en place** : création de l'unité administrative `AU-RH`, puis attribution du rôle **Helpdesk Administrator** à la responsable RH **sur cette AU uniquement**.

| Test | Résultat |
|---|---|
| Réinitialiser le mot de passe d'un employé RH (membre d'AU-RH) | ✅ Accepté |
| Réinitialiser le mot de passe d'une administratrice IT | ❌ Refusé |

![Réinitialisation acceptée dans le périmètre de l'AU](captures/02-au-rh-ok.png)

**À retenir** : un rôle limité à une AU se gère depuis le centre d'administration Entra, pas depuis le centre Microsoft 365. Et un Helpdesk ne peut jamais réinitialiser le mot de passe d'un administrateur plus privilégié que lui.

## 3. Délégation des applications

**Développeur d'applications** : l'administratrice IT peut créer des inscriptions d'applications, mais ne gère que celles dont elle est propriétaire.

**Rôle personnalisé** `YDTrust – Gestion des inscriptions d'applications`, avec seulement deux permissions :

```
microsoft.directory/applications/basic/update
microsoft.directory/applications/credentials/update
```

Il est attribué **sur une seule application** : l'administratrice peut gérer les secrets de cette application, et d'aucune autre.

![Rôle personnalisé attribué sur une seule application](captures/03-role-personnalise.png)

**À retenir** : une inscription d'application est le modèle de l'application ; une application d'entreprise est son instance dans le tenant.

## 4. Le piège « restreindre le portail »

Le paramètre *Restreindre l'accès au centre d'administration Microsoft Entra* bloque l'interface du portail pour les utilisateurs standards. Mais un test avec **Graph Explorer** montre qu'un utilisateur standard peut toujours lister tous les comptes :

```http
GET https://graph.microsoft.com/v1.0/users
```

**À retenir** : cacher l'interface ne protège pas les données. Pour limiter la lecture de l'annuaire, il faut restreindre les autorisations par défaut des utilisateurs et/ou utiliser l'accès conditionnel.

## 5. Automatisation avec Microsoft Graph PowerShell

Les actions sont réalisées depuis un **poste d'administration** (CLIENT01) et non depuis le contrôleur de domaine.

```powershell
# Connexion avec uniquement les permissions nécessaires (moindre privilège)
Connect-MgGraph -Scopes "User.ReadWrite.All","AdministrativeUnit.ReadWrite.All","RoleManagement.ReadWrite.Directory"

# Création d'un utilisateur : le mot de passe est saisi au clavier, jamais écrit dans le script
$mdp = Read-Host "Mot de passe initial"
$profil = New-Object hashtable
$profil.Password = $mdp
$profil.ForceChangePasswordNextSignIn = $true
New-MgUser -DisplayName "Nadia Roux" -UserPrincipalName "nadia.roux@<tenant>.onmicrosoft.com" `
  -MailNickname "nadia.roux" -AccountEnabled -Department "RH" -UsageLocation "FR" -PasswordProfile $profil

# Ajout de l'utilisateur à l'unité administrative AU-RH
$au    = Get-MgDirectoryAdministrativeUnit -Filter "displayName eq 'AU-RH'"
$nadia = Get-MgUser -UserId "nadia.roux@<tenant>.onmicrosoft.com"
New-MgDirectoryAdministrativeUnitMemberByRef -AdministrativeUnitId $au.Id `
  -OdataId "https://graph.microsoft.com/v1.0/users/$($nadia.Id)"
```

**À retenir** : avec Graph, il faut à la fois le **rôle** du compte et le **scope** demandé à la connexion. Sans le bon scope, on obtient une erreur `403 Forbidden`, même en Global Administrator.

## 6. Unité administrative à gestion restreinte (AU-Direction)

**Besoin** : protéger le compte du directeur, y compris contre les administrateurs du tenant.

```powershell
# L'option de gestion restreinte ne peut être définie qu'à la création
$auDir = New-MgDirectoryAdministrativeUnit -DisplayName "AU-Direction" -IsMemberManagementRestricted:$true

# Attribution du rôle Helpdesk Administrator au technicien, limitée à cette AU
$roleId = "729827e3-9c14-49f7-bb1b-9608f156bbb8"   # ID fixe du rôle Helpdesk Administrator
$scope  = "/administrativeUnits/$($auDir.Id)"
New-MgRoleManagementDirectoryRoleAssignment -PrincipalId $technicien.Id -RoleDefinitionId $roleId -DirectoryScopeId $scope
```

| Qui tente de réinitialiser le mot de passe du directeur | Résultat |
|---|---|
| Global Administrator | ❌ Refusé |
| User Administrator (tout le tenant) | ❌ Refusé |
| Helpdesk Administrator (tout le tenant) | ❌ Refusé |
| Helpdesk Administrator **sur AU-Direction** | ✅ Accepté |

![AU à gestion restreinte](captures/04-au-direction.png)

## 7. Élévation d'accès Azure

Un Global Administrator n'a aucun droit sur Azure par défaut. L'option *Gestion de l'accès pour les ressources Azure* lui donne le rôle **User Access Administrator** à la racine d'Azure.

![Attribution à la racine après élévation](captures/05-elevation-azure.png)

**Bonne pratique** : cette attribution est permanente. On l'active uniquement en cas d'urgence, puis on la désactive aussitôt. Pour les accès privilégiés au quotidien, on utilise PIM (accès juste-à-temps).

## 8. Groupes, appareils et domaines

| Paramètre | Configuration | Remarque |
|---|---|---|
| Création de groupes de sécurité | Réservée aux administrateurs | Les rôles d'admin conservent ce droit |
| Stratégie d'attribution de noms | Préfixe automatique | Groupes Microsoft 365 uniquement ; les admins y échappent |
| Expiration des groupes | 180 jours, testée sur un groupe pilote | Restauration possible pendant 30 jours |
| Appareils par utilisateur | 20 au lieu de 50 | Le MFA à l'inscription se gère plutôt avec l'accès conditionnel |
| Domaine personnalisé | Ajouté, en attente de l'enregistrement TXT | Inutilisable tant qu'il n'est pas vérifié |

![Stratégie de noms appliquée](captures/06-groupes-nommage.png)

## 9. Dépannage : méthode utilisée

Pour tout problème de droits, trois questions :

1. **Qui ?** Celui qui agit a-t-il le bon rôle, et ce rôle est-il actif (et non seulement éligible dans PIM) ?
2. **Où ?** Le rôle couvre-t-il le bon périmètre (tenant, AU, application) ?
3. **Sur qui ?** La cible est-elle dans ce périmètre, et moins privilégiée que lui ?

| Symptôme | Cause identifiée |
|---|---|
| L'utilisateur n'apparaît pas dans la liste de l'AU | Il n'est pas membre de l'AU |
| L'utilisateur est visible, mais l'action est refusée | La cible détient un rôle d'administrateur |
| Erreur `403 Forbidden` dans PowerShell | Scope manquant dans `Connect-MgGraph` |
| Un réglage ne s'applique pas | Modification non enregistrée, ou délai de propagation |

## Compétences mises en œuvre

Microsoft Entra ID · Rôles intégrés et personnalisés · Unités administratives · Moindre privilège · Délégation d'administration · Inscriptions d'applications · Microsoft Graph PowerShell · Gestion des groupes et des appareils · Domaines personnalisés (DNS) · Dépannage des autorisations
