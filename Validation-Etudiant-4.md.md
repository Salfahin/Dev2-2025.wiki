# Validation individuelle

---

## Nom de l’étudiant  
**Carlier, Sébastien**

---

# 1. Rédiger un cahier des charges fonctionnel

## Séance 1 — Cahier des charges

### 1. Contexte et définition du problème  
Dans le cahier des charges, j’ai rédigé la partie expliquant le **contexte du projet**, notamment :  
- la nécessité de créer une application permettant de gérer des affaires,  
- l’idée de simplifier la gestion manuelle via une interface logique,  
- la définition du problème à résoudre.

### 2. Objectifs du projet  
J’ai rédigé la section présentant les **objectifs principaux** du projet :  
- identifier les besoins fonctionnels,  
- définir les fonctionnalités minimales de gestion des affaires,  
- structurer clairement les attentes avant le développement.

### 4. Fonctionnalités attendues  
Dans le cahier des charges, j’ai listé les fonctionnalités prévues, telles que :  
- ajouter une affaire,  
- afficher la liste des affaires,  
- prévoir la suppression et la modification d’une affaire,  
- organiser la gestion des données dans l’interface.

### EPIC / User stories
J'ai réaliser l'ensemble des EPIC et User stories

---

# 2. Concevoir et modéliser une solution sur base d’un cahier des charges

## Séance 1 — Diagramme UML  
J'ai réalisé un diagramme reprennant l'ensemble des classes que j'ai crée, voici le commit [11c5ce2](https://github.com/Salfahin/Dev2-2025/wiki/Diagramme-UML/11c5ce2b0ad0f78bed63a5a6025f051515ff8d80)

---

# 3. Écrire une application Python, en suivant les bonnes pratiques de programmation

## Séance 1 — Base OO

### Classes métier
- **[`Affaire`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py)**  
  Représente une affaire et contient les informations principales (titre, date, lieu, type, état, urgence, personnes impliquées).  
  Cette classe intègre également :
  - la conversion JSON (`to_dict`, `from_dict`),
  - des méthodes métier de calcul (`nombre_victimes`, `nombre_suspects`, `nombre_temoins`).

- **[`Personne`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/personne.py)**  
  Représente une personne impliquée dans une affaire (victime, suspect, témoin, etc.).  
  Elle facilite la conversion des données pour la persistance.

### Logique métier
- **[`AffaireService`](https://github.com/Salfahin/Dev2-2025/blob/main/core/services/affaire_service.py)**  
  Centralise la logique métier :
  - chargement,
  - sauvegarde,
  - suppression,
  - tri et filtrage des affaires.

  Cette classe implémente l’interface  
  **[`AffaireRepositoryInterface`](https://github.com/Salfahin/Dev2-2025/blob/main/core/interfaces/affaire_repository_interface.py)**,  
  ce qui permet de séparer la logique métier du stockage.

### Persistance des données
- **[`StorageService`](https://github.com/Salfahin/Dev2-2025/blob/main/core/services/storage_service.py)**  
  Gère la sauvegarde, le chargement et la suppression des affaires au format JSON.

- **[`StorageInterface`](https://github.com/Salfahin/Dev2-2025/blob/main/core/interfaces/storage_interface.py)**  
  Définit les opérations minimales attendues pour un système de stockage.

### Interface graphique
Les classes de vue, telles que :
- **[`AccueilView`](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil_view.py)**  
- **[`NouvelleAffaireView`](https://github.com/Salfahin/Dev2-2025/blob/main/gui/nouvelle_affaire_view.py)**  

sont responsables uniquement de l’affichage et des interactions utilisateur, sans contenir la logique métier.

Cette architecture améliore la lisibilité du code, sa maintenabilité et facilite les évolutions futures.

---

## Séance 2 — `@dataclass`, `@property`, `@staticmethod`

### Utilisation de `@dataclass`

La classe métier `Affaire` est définie comme une **dataclass**.  
Le décorateur `@dataclass` permet de :

- générer automatiquement le constructeur (`__init__`) à partir des attributs,
- gérer simplement les valeurs par défaut et les listes via `default_factory`,
- améliorer la lisibilité et réduire le code répétitif.

Ce choix est particulièrement pertinent pour représenter une entité métier contenant principalement des données structurées, tout en restant compatible avec une logique métier plus avancée (validation, conversion, calculs).

Le hook `__post_init__` est utilisé afin de garantir que certaines valeurs initiales passent par les **setters**, même lors de l’instanciation automatique générée par la dataclass.

---

### Utilisation de `@property`

Les attributs `etat` et `urgence` sont implémentés à l’aide du décorateur `@property`.  
Ils reposent sur des attributs internes protégés (`_etat`, `_urgence`) afin de :

- contrôler l’accès et la modification des valeurs,
- centraliser la validation des états possibles,
- empêcher l’affectation de valeurs incohérentes.

Les setters associés vérifient que les valeurs assignées font partie d’un ensemble autorisé et lèvent une exception en cas d’erreur.  
Cette approche renforce l’encapsulation et garantit l’intégrité des données métier tout au long du cycle de vie de l’objet.

---

### Utilisation de `@staticmethod`

La méthode `from_dict` est définie comme **méthode statique**, car :

- elle est liée à la classe `Affaire` mais ne dépend pas d’une instance existante,
- elle sert à construire un objet métier à partir de données brutes (JSON / dictionnaire),
- elle encapsule la logique de transformation des données externes vers le modèle interne.

L’utilisation de `@staticmethod` permet de :

- clarifier le rôle de la méthode comme fabrique d’objets,
- éviter toute dépendance inutile à l’état de l’instance,
- structurer proprement la conversion dictionnaire → objet métier, y compris pour les objets imbriqués (`Personne`).


**[`voici les setters et getters`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py)**  
---

## Séance 2 — Containers

### Listes (`list`)
Les listes sont largement utilisées pour :
- stocker les affaires chargées depuis le stockage,
- gérer les personnes impliquées dans une affaire,
- conserver les photos associées à une affaire,
- manipuler les résultats de tri et de filtrage.

Ces listes permettent une gestion dynamique des données métier tout au long de l’application.

### Dictionnaires (`dict`)
Les dictionnaires sont utilisés principalement pour :
- la conversion des objets métier vers le format JSON (`to_dict`),
- la reconstruction des objets à partir des données chargées (`from_dict`),
- la gestion des données provenant du système de stockage.

---

## Séance 2 — Exceptions

Le projet met en œuvre la gestion des erreurs à l’aide d’exceptions Python, y compris une **exception personnalisée** afin de gérer les erreurs métier.

### Exception personnalisée
Une exception spécifique a été définie afin de représenter une erreur métier liée aux affaires, par exemple lorsqu’une affaire est introuvable ou qu’une opération ne peut pas être réalisée.

Cette exception permet de :
- distinguer les erreurs métier des erreurs techniques,
- rendre le code plus explicite,
- centraliser la gestion des erreurs.

### Lancer une exception
L’exception est levée (`raise`) dans la couche métier, notamment dans le service responsable de la manipulation des affaires, lorsque la situation ne permet pas de poursuivre l’opération normalement.

Cela permet de garder la logique métier indépendante de l’interface graphique.

### Attraper une exception
L’exception est attrapée (`try / except`) dans la couche interface afin :
- d’empêcher l’arrêt brutal de l’application,
- d’afficher un message d’erreur clair à l’utilisateur,
- de garantir une meilleure expérience utilisateur.

Cette approche respecte la séparation des responsabilités entre la logique métier et l’interface.

---

## Séance 2 — Avancé  

### Décorateurs

Le projet utilise des décorateurs Python, notamment :
- `@dataclass` pour les classes métier (`Affaire`, `Personne`),
- `@staticmethod` pour les méthodes utilitaires indépendantes de l’instance.

Ces décorateurs permettent :
- de réduire le code répétitif,
- de clarifier les responsabilités des méthodes,
- d’améliorer la maintenabilité du projet.

voici deux exemples de décorateurs **[`@dataclass et @staticmethod`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py)** 
---

### Fonctions lambda

Des fonctions lambda sont utilisées principalement dans l’interface graphique pour :
- associer des actions aux boutons,
- transmettre des paramètres aux méthodes sans créer de fonctions intermédiaires.

Cela permet un code plus concis et mieux lisible dans le cadre de la gestion des événements.

---

### Filtres et maps
Le projet utilise des mécanismes de filtrage et de transformation des données à l’aide de **compréhensions de listes**, notamment pour :
- trier les affaires selon leur état,
- filtrer les affaires classées,
- compter les personnes selon leur rôle.

Ces constructions remplissent le même rôle que les fonctions `filter` et `map`, tout en restant lisibles et adaptées au projet.

**[`Lien GitHub`](https://github.com/Salfahin/Dev2-2025/tree/main/gui/filtrage.py)** 

---

# 4. Valider le code produit

## Séance 3 — Tests unitaires

Des tests unitaires ont été implémentés pour valider le fonctionnement du projet.

Les tests couvrent :
- la classe `Affaire`,
- la classe `Personne`,
- la logique métier via `AffaireService`,
- le stockage des données via `StorageService`.

Les tests sont regroupés dans des classes dédiées (`TestAffaire`, `TestPersonne`, `TestAffaireService`, `TestStorageService`) 

**[`lien vers le dossier des tests`](https://github.com/Salfahin/Dev2-2025/tree/main/tests)** 

---

# 5. Comprendre et participer à l’organisation d’un projet informatique

## Séance 3 — Participation

### En pratique
J’ai réalisé l’ensemble du développement du projet, notamment :
- la mise en place de l’architecture orientée objet,
- la création des classes métier (`Affaire`, `Personne`),
- le développement de la logique métier (`AffaireService`),
- l’implémentation du stockage des données en JSON,
- la création de l’interface graphique,
- l’écriture des tests unitaires.

Fonctionnalités non réalisées par moi :  
- le bouton **Modifier une affaire**,  
- le bouton **Affaire classée**,
- le bouton **filtrage**,
- le bouton **supprimer**,
- l'interface en **ligne de commande**

---

## Séance 3 — Git

### Utilisation de Git
- Le projet contient **22 commits**, reflétant une évolution progressive du développement.
- Les commits ont été réalisés de manière régulière afin de suivre les différentes étapes du projet.
- Une branche dédiée nommée **`Sébastien`** a été utilisée pour le développement.

### Format des messages de commit
Les messages de commit sont courts et descriptifs, indiquant clairement l’action réalisée (ajout, modification, refactorisation).

### Branches
Le développement a été effectué principalement sur la branche **`Sébastien`**, avant intégration dans la branche principale.

### Autres
GitHub a été utilisé pour :
- le versionnement du code,
- l’historique des modifications,
- l’ajout de documentation via le wiki.

---

# Bonus  

### Quantité et qualité du travail

### Concepts avancés utilisés
Plusieurs concepts avancés ont été intégrés dans le projet, notamment :
- l’utilisation de décorateurs (`@dataclass`, `@staticmethod`),
- l’usage de fonctions lambda dans l’interface graphique,
- la mise en place de tests unitaires,
- l’utilisation d’interfaces (`Protocol`) pour découpler les composants,
- une architecture en couches (vue, logique métier, stockage).

### Apport personnel dans un projet de groupe
Dans le cadre de ce projet de groupe, j’ai principalement contribué à :
- la définition et la mise en place de l’architecture globale du projet,
- l’organisation orientée objet,
- la création d'une nouvelle affaire,
- l'interface d'accueil,
- le stockage en JSON,
- l’implémentation et la structuration des tests unitaires.

### Workflow Git et organisation
Un workflow Git avec branches a été utilisé, notamment via une branche "Sébastien"

### Script et application utilisable
Le projet aboutit à une application fonctionnelle et utilisable sous forme de script Python, permettant la gestion complète des affaires via une interface graphique.

---

# Dernière mise à jour  
*18/12/2025*

