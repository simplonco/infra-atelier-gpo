---
title: "Atelier : GPO"
description: "Crée des stratégies de groupe (GPO) dans un domaine Active Directory pour déployer des logiciels, personnaliser l'interface et restreindre les accès, puis vérifie leur application sur les clients"
show_toc: true
---

## Introduction

Les **GPO**, acronyme de _Group Policy Object_ (**Objet de Stratégie de Groupe** en français), sont des outils essentiels pour la gestion centralisée des configurations dans des environnements réseau basés sur Windows au sein d'un domaine Active Directory. Une fois mises en place, on peut définir des paramètres de configuration pour les utilisateurs et les ordinateurs. Il n'y a pas de limite pour ces paramètres qui peuvent inclure de la sécurité système, du déploiement et de la configuration de logiciel, de la modification d'interface, de la gestion d'accès aux ressources réseaux, etc.  
Dans cet atelier tu vas créer et mettre en place des GPO qui ont chacune un périmètre et un objectif précis, dans des scénarios d'utilisation réels.

![](images/logo-gpo.jpg)

## 🎯 Objectifs

- ✅ Créer des GPO et les appliquer sur des OU
- ✅ Modifier les GPO selon une configuration ordinateur ou utilisateur
- ✅ Savoir comment vérifier l'application sur des clients

## ✔️ Étape 1 - Prérequis

### Préparation des VM

Tu as besoin de 3 VM sous VirtualBox :

- 1 VM serveur Windows Server 2022
- 2 VM client Windows 10

Chacune des VM a une carte réseau en mode `Réseau interne` sur le même nom de réseau.

**VM client**  
Chaque machine :

- Est sur le domaine lab.lan
- A déjà eu une session d'ouverte avec les comptes du domaine `User1` et `User2`

**VM serveur**

- Les rôles AD-DS et DNS sont installés
- Un domaine `lab.lan` est installé et les OU suivantes sont créées sur la racine du domaine :
  - `LabSecurite`
  - `LabOrdinateurs`
  - `LabUtilisateurs`
- Les groupes suivants sont créés dans l'OU `LabSecurite` :
  - `GrpComputers7Zip`
  - `GrpComputersFirefox`
  - `GrpUsersChrome`
  - `GrpUsersWallpaper-Green`
  - `GrpUsersWindowsRestrictions`
- Les utilisateurs suivants sont créés dans l'OU `LabUtilisateurs` :
  - `User1` fait partie du groupe `GrpUsersChrome`
  - `User2` fait partie des groupes `GrpUsersWindowsRestrictions` et `GrpUsersWallpaper-Green`
- Les objets ordinateurs **CLIENT1** et **CLIENT2** des VM clients sont dans l'OU `LabOrdinateurs`, et :
  - `CLIENT1` fait partie du groupe `GrpComputers7Zip`
  - `CLIENT2` fait partie du groupe `GrpComputersFirefox`
- Un dossier partagé **Ressources** est créé sur la racine du système de fichiers
  - Ce dossier est partagé avec le même nom **Ressources** sur le réseau
  - Il est accessible par le groupe `Everyone` avec les permissions `Read`

Détails de la configuration :

| Fonction de la VM | Serveur | Client |
|-------------------|---------|--------|
| Nom | WINSERV1 | CLIENT1 / CLIENT2 |
| OS | Windows Server 2022 | Windows 10 |
| OS version | Standard Desktop Experience | Professionnel |
| RAM | 4/8 Go | 2/4 Go |
| Langue à installer | English (US) | French |
| Time and currency / keyboard | French | French |
| Carte réseau VirtualBox | Réseau privé | Réseau privé |
| Adresse IP | 10.10.5.10/24 | 10.10.5.100/24 et 10.10.5.200/24 |
| Passerelle | - | - |
| DNS | 10.10.5.10 ou 127.0.0.1 | 10.10.5.10 |
| Utilisateur local | Administrator | Wilder |
| Firewall | Désactivé | Désactivé |

Pour cet atelier, le serveur est sous OS Windows Server 2022, et les clients sont sous OS Windows 10. Ces machines sont virtualisées sous VirtualBox 7 tournant sur un système hôte Ubuntu 22.04 LTS.  
Les expérimentations pratiques peuvent être reproduites avec d'autres versions, sur d'autres distributions Linux, et sur d'autres environnements, mais des différences peuvent alors apparaître.
{:.alert-info}

### Sources à télécharger

**Installeur 7zip**  
Prendre le type de fichier **.msi** pour les systèmes **64-bit Windows x64**.  
[https://www.7-zip.org/download.html](https://www.7-zip.org/download.html)

**Installeur Mozilla Firefox ESR**  
Prendre le type de fichier **Firefox Extended Support Release (ESR) - Installeur MSI**.  
[https://www.mozilla.org/fr/firefox/enterprise/#download](https://www.mozilla.org/fr/firefox/enterprise/#download)

**Installeur Google Chrome**  
Choisir :

- Canal : `Stable`
- Type de fichier : `MSI`
- Architecture : `64 bits`

[https://chromeenterprise.google/intl/fr_fr/browser/download/#windows-tab](https://chromeenterprise.google/intl/fr_fr/browser/download/#windows-tab)

**Fichiers jpg de fond d'écran**  
Prendre les 2 fichiers **wallpaper_blue.jpg** et **wallpaper_green.jpg**.  
[https://github.com/WildCodeSchool/TSSR_Resources/tree/main/Ressources_ateliers](https://github.com/WildCodeSchool/TSSR_Resources/tree/main/Ressources_ateliers)

Mettre les 5 fichiers (3 fichiers .msi et 2 fichiers .jpg) dans le dossier partagé du serveur.

## ⚙️ Étape 2 - Déploiement de 7zip

- Ouvre une session `Administrator` sur le serveur
- À partir du Server Manager, ouvre la console **Group Policy Management**

### Création de l'objet GPO

- Déroule l'arborescence **Group Policy Management** → **Forest: lab.lan** → **Domains** → **lab.lan** → **Group Policy Objects**
- Créer une nouvelle GPO nommée **Computer-Dpl-7zip** :
  - Dans l'onglet **Scope**, dans **Security Filtering**, supprime le groupe **Authenticated Users** et ajoute les groupes **GrpComputers7Zip** et **Domain Computers**
  - Dans l'onglet **Details**, comme c'est une GPO qui cible les ordinateurs, pour **GPO Status** sélectionne **User configuration settings disabled**

### Mise en place des éléments de la GPO

- Édite la GPO (bouton droit de la souris sur la GPO puis **Edit**). C'est une GPO "ordinateur" donc tu vas configurer la partie "Computer"
- Va dans **Computer Configuration**, puis **Policies** → **Software Settings** → **Software installation**
- Dans la partie de droite clic avec le bouton droit de la souris et fais **New** → **Package**
- Déplace-toi dans le dossier partagé via le réseau, c'est-à-dire que tu ne vas pas dans `c:\Ressources` mais dans `\\winserv1\Ressources` !

Les cibles des GPO, que cela soit les utilisateurs et/ou les ordinateurs, doivent pouvoir atteindre le dossier dans lequel tu as mis tes ressources.  
Si tu mets `c:\Ressources` les cibles vont aller chercher les contenus sur leur propre système de fichiers, en local, sur lequel a priori le dossier **Ressources** n'existe pas !  
Pour éviter cela, on indique le nom du dossier partagé sur le serveur, qui est visible sur le réseau.
{:.alert-warning}

- Une fois dans le dossier partagé, sélectionne le fichier installeur de 7Zip
- Dans la fenêtre suivante, tu as le choix entre **Assigned** et **Advanced** :

  > **Assigned** valide directement le package  
  > **Advanced** te permet de configurer le package

- Choisis **Advanced** et modifie le package comme ceci :
  - Nom : `7Zip`
  - Support information : Supprime l'URL
- Valide par **Ok** et sors de la GPO

En cliquant sur la GPO, tu trouves dans l'onglet **Settings** le résumé de la configuration de ta GPO.

### Liaison de la GPO à une OU

- Clic avec le bouton droit de la souris sur l'OU **LabOrdinateurs**, et dans le menu sélectionne **Link an Existing GPO**, puis sélectionne la GPO **Computer-Dpl-7zip**
- Pour vérifier si la GPO est bien liée à l'OU, tu peux :
  - Cliquer sur l'OU, tu dois voir la GPO qui est liée
  - ou aller dans **Group Policy Objects**, sélectionner la GPO, et voir dans la partie **Links** l'OU avec laquelle elle est liée

Tu viens de créer ta première GPO de déploiement de logiciel et tu l'as liée à une OU en la filtrant avec un groupe !

## 🔬 Étape 3 - Déploiement de Firefox

De la même manière que la GPO d'installation de 7zip, créer une GPO pour l'installation de Firefox comme ceci :

- Elle se nomme **Computer-Dpl-Firefox**
- Fais en sorte qu'elle soit filtrée par le groupe **GrpComputersFirefox**
- Applique ce qui est nécessaire concernant le **GPO status**
- Fais en sorte qu'elle utilise le fichier d'installation de Firefox qui est dans le dossier partagé
- Lie cette GPO à l'OU **LabOrdinateurs** et vérifie que tous les paramètres sont bien présents

## 🔬 Étape 4 - Déploiement de Chrome

Comme tout à l'heure, créer une GPO pour l'installation de Chrome.  
Cette fois-ci tu vas faire en sorte que l'installation se fasse au niveau des utilisateurs.

Pour cela :

- Elle se nomme **User-Dpl-Chrome**
- Fais en sorte qu'elle soit filtrée par les groupes **GrpUsersChrome** et **Domain Computers**
- Applique ce qui est nécessaire concernant le **GPO status**
- Fais en sorte qu'elle utilise le fichier d'installation de Chrome qui est dans le dossier partagé
- Utilise la nouvelle possibilité de déploiement **Published**
- Lie cette GPO à l'OU **LabUtilisateurs** et vérifie que tous les paramètres sont bien présents

Attention à bien faire le paramétrage dans la partie **User Configuration** de la GPO.
{:.alert-warning}

## ⚙️ Étape 5 - Mise en place d'un fond d'écran

### Fond d'écran global

- Créer une GPO **User-Interface-Wallpaper**
- Garde le groupe **Authenticated Users** en filtrage et modifie le **GPO Status**
- Une fois la GPO éditée, va dans **User Configuration** → **Policies** → **Administrative Templates ...** → **Desktop** → **Desktop**
- Active (avec **Enabled**) le paramètre **Desktop Wallpaper** en prenant le fichier **wallpaper_blue.jpg** dans le dossier partagé **Ressources** du serveur
- Laisse le **Wallpaper Style**, valide par **Ok**, et sors de la GPO
- Lie cette GPO à l'OU **LabUtilisateurs**

### Fond d'écran spécifique

De la même manière :

- Crée une GPO **User-Interface-Wallpaper-Green**
- Filtre cette GPO avec les groupes **GrpUsersWallpaper-Green** et **Domain Computers**
- Utilise le fichier **wallpaper_green.jpg**
- Lie cette GPO à l'OU **LabUtilisateurs**

## ⚙️ Étape 6 - Mise en place de restrictions d'accès

### Restriction d'accès au panneau de configuration

- Créer une GPO **User-Security-ControlPanel-Deny**
- Filtre cette GPO avec les groupes **GrpUsersWindowsRestrictions** et **Domain Computers**
- Une fois la GPO éditée, va dans **User Configuration** → **Policies** → **Administrative Templates ...** → **Control Panel**
- Active (avec **Enabled**) le paramètre **Prohibit access to Control Panel and PC settings**
- Valide par **Ok**, et sors de la GPO
- Lie cette GPO à l'OU **LabUtilisateurs**

### Restriction d'accès à l'explorateur de fichiers

De la même manière :

- Créer une GPO **User-Security-FileExplorer-Deny**
- Filtre cette GPO avec les groupes **GrpUsersWindowsRestrictions** et **Domain Computers**
- Une fois la GPO éditée, va dans **User Configuration** → **Policies** → **Administrative Templates ...** → **Windows Components** → **File Explorer**
- Active (avec **Enabled**) le paramètre **Hide these specified drives in My Computer**
- Sélectionne **Restrict C drive only**, valide par **Ok**, et sors de la GPO
- Lie cette GPO à l'OU **LabUtilisateurs**

## ⚙️ Étape 7 - Vérification des GPO avec une configuration utilisateur

### Résumé des GPO

| Nom de la GPO | Groupe de filtrage | OU sur laquelle elle est liée | Cible (utilisateurs ou ordinateurs) |
| --- | --- | --- | --- |
| User-Dpl-Chrome | GrpUsersChrome et Domain Computers | LabUtilisateurs | User 1 |
| User-Interface-Wallpaper | Authenticated Users | LabUtilisateurs | |
| User-Interface-Wallpaper-Green | GrpUsersWallpaper-Green et Domain Computers | LabUtilisateurs | User2 |
| User-Security-ControlPanel-Deny | GrpUsersWindowsRestrictions et Domain Computers | LabUtilisateurs | User2 |
| User-Security-FileExplorer-Deny | GrpUsersWindowsRestrictions et Domain Computers | LabUtilisateurs | User2 |

### Vérification de l'application des GPO

Sur les clients, à partir d'un terminal **cmd.exe**, la commande `gpresult /R` vérifie que les GPO sont bien appliquées.  
Si ce n'est pas le cas, tu peux forcer leur application avec la commande `gpupdate /force`.  
Sur une session "normale", qui n'est pas administrateur local de la machine, tu ne vois pas les GPO ordinateurs. Pour ça tu dois te connecter avec le compte administrateur local.
{:.alert-info}

- Ouvre une session avec le compte `User1`

  Ici le client n'a pas d'importance, que cela soit **CLIENT1** ou **CLIENT2**, car les GPO sont sur la configuration utilisateur.

- Est-ce que toutes les GPO utilisateurs sont bien appliquées ?
- Pourquoi les 3 GPO **User-Interface-Wallpaper-Green**, **User-Security-ControlPanel-Deny**, et **User-Security-FileExplorer-Deny** sont refusées (et donc pas appliquées) ?
- Est-ce que Chrome est installé ?  
  C'est normal car rappelle-toi, tu l'as installé avec l'option `Published` (au lieu de **Assigned** ou **Advanced**), donc l'installation est publiée, elle est proposée à l'utilisateur.  
  Pour l'installer, va dans le panneau de configuration, puis dans **Programmes et fonctionnalités**, et clique dans la colonne de gauche sur **Installer un programme à partir du réseau**.  
  Là tu as une icône **Google Chrome**. En la sélectionnant, tu as une option **Installer** qui apparaît. En cliquant dessus, tu installes l'application. Après l'installation, l'icône de Chrome est sur le bureau de l'utilisateur.

- Maintenant, ouvre une session avec `User2`
- Vérifie l'application des GPO pour cet utilisateur
- As-tu accès au panneau de configuration ?
- De même, accèdes-tu via l'explorateur de fichiers au lecteur c: ?  
  Ici, tu n'as fait que _cacher_ l'accès au lecteur C. En effet, si tu mets `c:` dans la barre d'URL (en haut) dans l'explorateur de fichiers, tu accèdes de nouveau au lecteur C... 😕  
  Retourne sur le DC, dans la GPO **User-Security-FileExplorer-Deny** ajoute les paramètres suivants :
  - **User Configuration** → **Policies** → **Administrative Templates** → **Windows Components** → **File Explorer**
  - Trouve et double-clique sur **Prevent access to drives from My Computer**
  - Dans la fenêtre qui s'ouvre, sélectionne `Enabled` et dans le menu déroulant sélectionne `Restrict C drive only`
  - Valide et sors de la GPO
  - Modifie le nom de la GPO par **User-Security-C_Drive-Deny**
  - Vérifie sur ton client (après un `gpupdate /force`) que le nom de la GPO a bien changé et que le lecteur C n'est plus accessible.

- Toujours sur cette session `User2` est-ce que le fond d'écran a changé ?  
  Si ce n'est pas le cas, cela est probablement dû à l'ordre des GPO. En effet, si la GPO **User-Interface-Wallpaper** a un `Link Order` inférieur à la GPO **User-Interface-Wallpaper-Green**, elle s'appliquera toujours en dernier, et donc écrasera les modifications de la première.
  - Sur le DC, sur l'OU **LabUtilisateurs**, modifie l'ordre des GPO pour que la GPO **User-Interface-Wallpaper-Green** s'applique après la GPO **User-Interface-Wallpaper**
  - Vérifie sur le client que le fond d'écran a bien changé

## ⚙️ Étape 8 - Vérification des GPO avec une configuration ordinateur

### Résumé des GPO

| Nom de la GPO | Groupe de filtrage | OU sur laquelle elle est liée | Cible (utilisateurs ou ordinateurs) |
| --- | --- | --- | --- |
| Computer-Dpl-7Zip | GrpComputers7Zip et Domain Computers | LabOrdinateurs | CLIENT1 |
| Computer-Dpl-Firefox | GrpComputersFirefox et Domain Computers | LabOrdinateurs | CLIENT2 |

### Vérification de l'application des GPO

Vérifie que 7zip est installé sur **CLIENT1** et que Firefox est installé sur **CLIENT2**.

## 🏆 Conclusion

Tu as réussi cet atelier si toutes tes GPO sont bien appliquées selon tes clients et tes utilisateurs.
