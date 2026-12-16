<div align="center">

# 🔄 Migration d'un domaine Active Directory
### Windows Server 2019 ➜ Windows Server 2025

![Windows Server](https://img.shields.io/badge/Windows%20Server-2019%20→%202025-0078D4?logo=windows&logoColor=white)
![Active Directory](https://img.shields.io/badge/Active%20Directory-supdeco.test-5E5E5E)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)
![Statut](https://img.shields.io/badge/statut-quasi%20termin%C3%A9-orange)

*Faire évoluer une infrastructure existante **sans interruption de service**.*

</div>

---

## 📑 Sommaire

1. [Contexte et objectif](#-contexte-et-objectif)
2. [Architecture du laboratoire](#-architecture-du-laboratoire)
3. [Démarche](#-démarche)
4. [Réalisation pas à pas](#-réalisation-pas-à-pas)
5. [Les 5 rôles FSMO](#-les-5-rôles-fsmo)
6. [Commandes utilisées](#-commandes-utilisées)
7. [Résultats et validation](#-résultats-et-validation)
8. [Difficultés rencontrées](#-difficultés-rencontrées)
9. [Structure du dépôt](#-structure-du-dépôt)
10. [Compétences visées](#-compétences-visées)

---

## 🎯 Contexte et objectif

Ce projet consiste à migrer le domaine **`supdeco.test`**, hébergé sur un contrôleur de domaine **Windows Server 2019**, vers un nouveau contrôleur **Windows Server 2025**, sans couper le service aux utilisateurs.

**Tâches à réaliser :**

- [x] Ajouter un contrôleur Windows Server 2025 au domaine existant
- [x] Transférer les rôles FSMO
- [x] Rétrograder l'ancien contrôleur
- [ ] Élever le niveau fonctionnel du domaine et de la forêt *(deja fait dans le rapport officiel)*

---

## 🖥️ Architecture du laboratoire

Deux serveurs et un client virtualisés (QEMU/KVM), dans le même réseau `192.168.10.0/24`.

| Machine | Nom | Système | Adresse IP | Rôle |
|---|---|---|---|---|
| **DC1** (ancien) | `SRV-DC01` | Windows Server 2019 Standard | `192.168.10.10` | Contrôleur de domaine initial, DNS, catalogue global |
| **DC2** (nouveau) | `SRV-DC02` | Windows Server 2025 Standard | `192.168.10.20` | Contrôleur de domaine cible |
| **Client** | `CLIENT01` | Windows 10/11 | réseau `192.168.10.0/24` | Poste de test, membre du domaine |

- **Domaine :** `supdeco.test` (NetBIOS : `SUPDECO`)
- **Masque :** `255.255.255.0` · **Passerelle :** `192.168.10.1`
- **Niveaux fonctionnels au départ :** domaine et forêt en *Windows Server 2016*

```mermaid
flowchart LR
    subgraph AVANT["Avant"]
        A1["SRV-DC01<br/>Server 2019<br/>5 rôles FSMO"]
    end
    subgraph PENDANT["Pendant"]
        B1["SRV-DC01<br/>Server 2019"] <-->|réplication| B2["SRV-DC02<br/>Server 2025"]
    end
    subgraph APRES["Après"]
        C2["SRV-DC02<br/>Server 2025<br/>5 rôles FSMO"]
    end
    AVANT --> PENDANT --> APRES
    CL["CLIENT01"] -.-> C2
```

---

## 🧭 Démarche

L'ordre des étapes garantit la continuité de service : DC1 reste en service jusqu'à ce que DC2 soit validé.

```mermaid
flowchart TD
    A["1. État initial<br/>niveaux + FSMO"] --> B["2. Réseau de DC2<br/>IP fixe, DNS = DC1"]
    B --> C["3. Jonction au domaine"]
    C --> D["4. Rôle AD DS<br/>+ promotion de DC2"]
    D --> E["5. Contrôle de la réplication"]
    E --> F["6. Transfert des 5 rôles FSMO"]
    F --> G["7. Catalogue global + bascule DNS"]
    G --> H["8. Rétrogradation de DC1"]
    H --> I["9. Test final côté client"]
    I --> J["10. Élévation des niveaux fonctionnels"]
```

---

## 🛠️ Réalisation pas à pas

### 1️⃣ État initial (DC1)

Connexion avec `SUPDECO\Administrateur`, IP fixe `192.168.10.10`, domaine créé avec une nouvelle forêt `supdeco.test`. Niveaux fonctionnels relevés avant la migration : **Windows Server 2016** (domaine et forêt).

<table>
<tr>
<td><img src="captures/01_connexion-DC1.png" alt="Connexion DC1" width="100%"><br><sub>Connexion sur DC1</sub></td>
<td><img src="captures/02_reseau-DC1.png" alt="Réseau DC1" width="100%"><br><sub>Réseau de DC1</sub></td>
</tr>
<tr>
<td><img src="captures/04_niveaux-fonctionnels-avant.png" alt="Niveaux fonctionnels" width="100%"><br><sub>Niveaux fonctionnels avant</sub></td>
<td><img src="captures/06_FSMO-sur-DC1.png" alt="FSMO sur DC1" width="100%"><br><sub>Les 5 rôles FSMO sur DC1</sub></td>
</tr>
</table>

### 2️⃣ Réseau de DC2 et tests

IP fixe `192.168.10.20/24`. Le **DNS préféré pointe vers DC1** (`192.168.10.10`), indispensable pour retrouver le domaine.

<table>
<tr>
<td><img src="captures/07_reseau-DC2.png" alt="Réseau DC2" width="100%"><br><sub>Réseau de DC2</sub></td>
<td><img src="captures/08_ping-DC1-depuis-DC2.png" alt="Ping" width="100%"><br><sub>Ping DC1 : 0 % de perte</sub></td>
</tr>
</table>

![Test DNS](captures/09_test-DNS-depuis-DC2.png)

### 3️⃣ Jonction au domaine

<table>
<tr>
<td><img src="captures/10_jonction-domaine-DC2.png" alt="Jonction" width="100%"></td>
<td><img src="captures/11_jonction-reussie.png" alt="Jonction réussie" width="100%"></td>
</tr>
</table>

### 4️⃣ Installation d'AD DS et promotion

Installation du rôle *Services de domaine Active Directory* sur `SRV-DC02`, puis promotion en contrôleur de domaine supplémentaire du domaine existant.

![Installation AD DS](captures/12_installation-AD-DS-DC2.png)

### 5️⃣ Contrôle de la réplication

`Get-ADDomainController -Filter *` liste maintenant **SRV-DC01** et **SRV-DC02**.

![Liste des contrôleurs](captures/13_liste-controleurs-de-domaine.png)

### 6️⃣ Transfert des rôles FSMO

![Transfert FSMO](captures/14_transfert-FSMO-vers-DC2.png)

### 7️⃣ Catalogue global

DC2 est bien **catalogue global** (*Sites et services Active Directory › NTDS Settings*).

![Catalogue global](captures/15_DC2-catalogue-global.png)

### 8️⃣ Intégration du client

Le client résout `supdeco.test`, rejoint le domaine (**CLIENT01**) et l'utilisateur de test **etudiant1** s'y connecte.

<table>
<tr>
<td><img src="captures/16_client-ping-nslookup.png" alt="Client ping" width="100%"><br><sub>Ping et nslookup</sub></td>
<td><img src="captures/17_CLIENT01-dans-Computers.png" alt="CLIENT01" width="100%"><br><sub>CLIENT01 dans Computers</sub></td>
</tr>
<tr>
<td><img src="captures/18_connexion-etudiant1.png" alt="Connexion etudiant1" width="100%"><br><sub>Connexion SUPDECO\etudiant1</sub></td>
<td><img src="captures/19_nslookup-etudiant1.png" alt="nslookup etudiant1" width="100%"><br><sub>nslookup depuis etudiant1</sub></td>
</tr>
</table>

### 9️⃣ Rétrogradation de DC1

Assistant lancé **sans** cocher « Forcer la suppression de ce contrôleur de domaine ».

<table>
<tr>
<td><img src="captures/20_assistant-retrogradation-DC1.png" alt="Assistant" width="100%"><br><sub>Assistant de rétrogradation</sub></td>
<td><img src="captures/21_resultat-retrogradation.png" alt="Résultat" width="100%"><br><sub>Rétrogradation effectuée</sub></td>
</tr>
</table>

![DC2 seul](captures/22_DC2-seul-controleur.png)

### 🔟 Test final côté client

Après la rétrogradation de DC1, `ping supdeco.test` répond depuis `192.168.10.20` : **le domaine fonctionne sans l'ancien contrôleur**.

![Test final](captures/23_test-final-client.png)

---

## 👑 Les 5 rôles FSMO

Ces tâches sensibles ne sont tenues que par **un seul contrôleur à la fois**, pour éviter les conflits. Le premier contrôleur d'un domaine les détient tous.

| Rôle | Portée | Fonction |
|---|---|---|
| **Maître de schéma** | Forêt | Modifie la structure de l'annuaire |
| **Maître de nommage de domaine** | Forêt | Ajoute ou supprime des domaines |
| **Maître RID** | Domaine | Distribue les identifiants uniques aux contrôleurs |
| **Émulateur PDC** | Domaine | Heure, mots de passe, verrouillages |
| **Maître d'infrastructure** | Domaine | Références entre domaines |

> ⚠️ Avant de rétrograder DC1, ces cinq rôles **doivent** être déplacés vers DC2, sinon le domaine perd ces fonctions.

---

## 💻 Commandes utilisées

```powershell
# État du domaine et de la forêt
Get-ADDomain | Select-Object DomainMode
Get-ADForest | Select-Object ForestMode

# Liste des contrôleurs de domaine
Get-ADDomainController -Filter * | Select-Object Name, OperatingSystem

# Rôles FSMO : consulter puis transférer vers DC2
netdom query fsmo
Move-ADDirectoryServerOperationMasterRole -Identity "SRV-DC02" -OperationMasterRole 0,1,2,3,4

# Santé de la réplication et du DNS
repadmin /replsummary
dcdiag /test:dns

# Tests réseau depuis le client
ping 192.168.10.20
nslookup supdeco.test
```

Étape finale (après retrait de DC1) :

```powershell
Set-ADDomainMode -Identity supdeco.test -DomainMode Windows2025Domain
Set-ADForestMode -Forest supdeco.test -ForestMode Windows2025Forest
```

---

## ✅ Résultats et validation

| Contrôle | Résultat |
|---|---|
| Ping DC2 → DC1 | ✅ 4/4, 0 % de perte |
| Jonction au domaine | ✅ « Bienvenue dans le domaine supdeco.test » |
| Réplication (`repadmin /replsummary`) | ✅ 0 échec sur 5, dans les deux sens |
| Catalogue global sur DC2 | ✅ coché |
| Transfert FSMO | ✅ les 5 rôles sur `SRV-DC02` |
| Rétrogradation de DC1 | ✅ effectuée, DC2 est le seul contrôleur |
| Connexion du client avec un compte du domaine | ✅ `SUPDECO\etudiant1` |
| Test final `ping supdeco.test` sans DC1 | ✅ réponse de `192.168.10.20` |
| Niveaux fonctionnels vers Windows Server 2025 | ⏳ à documenter |

---

## 🧩 Difficultés rencontrées

- **`nslookup` : « DNS request timed out » / « UnKnown ».** Le message vient de l'absence de zone de recherche inverse. Le domaine est bien résolu (réponses `192.168.10.10` et `192.168.10.20`), donc sans effet sur la migration.
- **`dcdiag /test:dns` : échec « Forw ».** Aucun redirecteur DNS externe n'est joignable, le laboratoire n'ayant pas d'accès Internet. Tous les autres tests passent et le domaine n'est pas affecté.

---

## 📁 Structure du dépôt

```
.
├── README.md
├── captures/        # 23 captures numérotées dans l'ordre du rapport
├── rapport/         # Rapport du projet (Word)
└── presentation/    # Support de présentation
```

---

## 🎓 Compétences visées

`Migration` · `Rôles FSMO` · `Planification` · `Active Directory` · `DNS` · `PowerShell`

---

<div align="center">

**Auteur :** Aliou Barry · Projet Windows Server · Décembre 2026

</div>
