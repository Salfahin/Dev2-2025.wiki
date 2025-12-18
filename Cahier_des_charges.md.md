# Cahier des charges – Projet Python
*Voici une proposition de template à compléter pour le cahier des charges. Vous pouvez l'adapter.*

## 1. Contexte et définition du problème
*Le projet concerne la création d'une application destinée à des professionnels chargés de gérer, suivre et traiter des affaires (enquêtes) internes. Ces utilisateurs peuvent être des enquêteurs, des agents de terrain, des analystes ou des responsables d’un service dédié au suivi des dossiers.*

<br>***Problème actuel** : Absence de centralisation des informations, difficulté à retrouver rapidement une affaire particulière, erreurs manuelles fréquentes, absence d’automatisation et aucun système clair de classification, d’archivage et de réouverture.*

## 2. Objectifs du projet
**2.1 Objectifs principaux**

*Centraliser toutes les affaires dans une plateforme unique.
Permettre la création structurée d’une affaire.
Offrir une visualisation claire des affaires en cours, à surveiller, gelées ou classées.
Garantir la traçabilité des actions et des statuts.
Faciliter l’ajout d’éléments (notes, photos, mouvements).*

**2.2 Objectifs secondaires**

*Améliorer la productivité et réduire les erreurs.
Offrir des tableaux de suivi visuellement intuitifs.
Simplifier l’archivage et la réouverture.*

**2.3 Bénéfices attendus**

*Gain de temps dans la création et le traitement des dossiers.
Meilleure organisation des données.
Fiabilité renforcée des informations stockées.
Traçabilité complète pour faciliter les audits.
Réduction des doublons ou dossiers perdus.*

## 3. Périmètre et limites

### 3.1. Fonctionnalités incluses

- Interface graphique **simple** (widgets de base).
- Interface en ligne de commande 
- Gestion des données en **local** via fichiers (JSON).
- Actions de base :
  - Ajouter
  - Afficher
  - Modifier
  - Supprimer

---

### 3.2. Fonctionnalités non incluses

- Interface graphique avancée (thèmes, animations, styles complexes).
- Aucune base de données.
- Application **non disponible sur mobile**.
- Pas de fonctionnalités réseau (pas d’API, pas d’accès internet).
- Pas d’images (pas d’icônes, logos, etc.).

### 3.3. Utilisateurs cibles

- **Utilisateurs principaux :**
  - Enquêteurs  
  - Techniciens  
  - Analystes  

- **Utilisateurs secondaires :**
  - Agents de terrain
  - Chefs de service  

- **Utilisateurs potentiels :**
  - Détectives privés

---
## 4. Fonctionnalités attendues
**4.1 Création d’une nouvelle affaire**

*Utilisateur : agent/enquêteur
Objectif : ajouter une nouvelle affaire de manière structurée.
Champs nécessaires :*

*Titre
Date et heure de création
Lieu
Type d’affaire (menu déroulant configurable)
Premier agent en charge
Description / résumé initial
Statut initial (en cours / à surveiller / gelée)
Possibilité d’ajouter des photos et documents
Zone géographique (préconfigurée ou libre)
Résultat attendu : une affaire est enregistrée, horodatée et accessible immédiatement par l’équipe.*

**4.2 Tableau des affaires actives**

*L’interface doit présenter une liste claire et hiérarchisée des affaires :*

*Affaires en cours
Affaires à surveiller
Affaires gelées*

*Avec :*

*Codes couleurs distinctifs
Icônes associées
Date du dernier mouvement affichée
Filtrage : type, date, agent, statut
Tri personnalisable*

**4.3 Consultation détaillée d’une affaire**

*Contenu attendu :*

*Informations générales (type, date, agent…)
Chronologie complète des mouvements (historique des actions)
Personnes impliquées (rôle, lien, suivi)
Notes et commentaires ajoutés
Pièces jointes (photos, vidéos, documents)
Bouton Ajouter un élément : note, média, changement de statut
Bouton Clôture de l'affaire*

**4.4 Clôture d’une affaire**

*L’utilisateur doit pouvoir :*

*Ajouter une note de clôture
Déclencher la génération d’un résumé automatique basé sur l’historique
Confirmer la clôture (double confirmation)
L’affaire bascule dans les affaires classées
/!\ Affaires classées non-modifiable*

**4.5 Interface des affaires classées**

*Fonctionnalités :*

*Tri par date de clôture, type d’affaire, zone géographique
Accès à l’historique complet et au résumé
Bouton “Rouvrir” permettant de réactiver une affaire*

**4.6 Moteur de recherche horizontal**

*Caractéristiques :* 

*Barre de recherche visible en permanence
Recherche par mots-clés
Recherche sur : titres, résumés, notes, lieux, agents, types
Suggestions automatiques*

**4.7 Réouverture d’une affaire classée**

*Permet :*

*Modification du statut (revient en “en cours”)
Ajout d’un commentaire obligatoire expliquant la réouverture
Horodatage automatique*

## 5. Contraintes techniques et autres

Cette section présente les contraintes techniques imposées au projet. Ces contraintes conditionnent les choix d’architecture, les outils utilisés et les modalités de développement de l’application.

---

### 5.1 Langage et environnement d’exécution

- **Langage imposé :** Python  
- **Version requise :** Python ≥ 3.7 (version ≥ 3.10 recommandée)

L’utilisation de l’instruction `from __future__ import annotations` impose une version minimale de Python 3.7 afin de garantir la compatibilité du typage différé et d’éviter les incohérences liées aux annotations de types.

---

### 5.2 Interface graphique

- L’interface utilisateur est développée **exclusivement à l’aide de la bibliothèque Tkinter**.
- Aucun autre framework graphique (PyQt, wxPython, etc.) n’est utilisé.

Cette contrainte garantit l’utilisation d’une bibliothèque standard, intégrée à Python, et favorise la portabilité de l’application.

---

### 5.3 Gestion du défilement (scroll)

Le défilement global de l’interface est implémenté à l’aide des composants suivants :
- `Canvas`
- `Frame`
- Bindings globaux des événements souris (`<MouseWheel>`, `<Button-4>`, `<Button-5>`)

**Contraintes associées :**
- La gestion du défilement dépend du système d’exploitation :
  - **Windows / macOS :** événement `<MouseWheel>`
  - **Linux :** événements `<Button-4>` et `<Button-5>`
- Une adaptation spécifique est nécessaire afin d’assurer un comportement cohérent sur l’ensemble des plateformes ciblées.

---

## 6. Données, stockage et intégration

Cette section décrit la nature des données manipulées par l’application ainsi que les formats et mécanismes de stockage utilisés.

---

### 6.1 Structure des données

- Utilisation de structures de données Python telles que :
  - classes
  - constantes
  - listes et collections
- Les données métier sont encapsulées dans des objets afin de faciliter la manipulation, la maintenance et l’évolution du code.

---

### 6.2 Formats de données et intégration

- **Formats de fichiers utilisés :**
  - JSON
  - CSV
- Ces formats sont utilisés pour :
  - la persistance des données
  - l’import et l’export d’informations
- La bibliothèque **Tkinter** est utilisée pour l’intégration et l’affichage des données au sein de l’interface graphique.

---



## 7. Livrables et échéances
*Lister les livrables attendus (code, documentation, rapport, démo) et les jalons du projet.*

## 8. Critères de validation / acceptation
*Préciser les critères permettant de juger le projet terminé et conforme.  
Exemples : rapidité, clarté, exactitude des résultats, conformité aux besoins.*

## 9. Ressources et responsabilités

Cette section décrit les ressources nécessaires à la réalisation du projet ainsi que les responsabilités associées à chacune d’elles. Ces éléments garantissent le bon déroulement du développement, la qualité du produit final et la maintenabilité de l’application.

---

### 9.1 Ressources logicielles

#### Langage de programmation
- **Python** (version ≥ 3.x)

**Responsabilités :**
- Supporter la logique métier de l’application
- Assurer la portabilité et la compatibilité multi-plateformes
- Permettre une maintenance et une évolution facilitées du code

---

#### Bibliothèques et frameworks
- **Bibliothèque standard Python** (ex. : Tkinter, os)
- **Bibliothèques tierces** selon les besoins du projet

**Responsabilités :**
- Fournir les composants nécessaires à l’interface utilisateur
- Simplifier l’accès aux fonctionnalités système
- Accélérer le développement et réduire les risques d’erreurs

---

### 9.2 Ressources matérielles et techniques

#### Dépôt GitHub

**Responsabilités :**
- Centraliser le code source du projet
- Gérer l’historique des versions et les contributions
- Faciliter la collaboration entre les intervenants
- Assurer la traçabilité des modifications apportées au code

---


## 10. Annexes
*Diagramme [UML](https://github.com/Salfahin/Dev2-2025/wiki/Diagramme-UML) du projet.*
