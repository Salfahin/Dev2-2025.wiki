# Validation individuelle

---

## Nom de l’étudiant
*Dubois Augustin*

---

## Rédiger un cahier des charges fonctionnel

### 1. Séance 1 — Cahier des charges

Les sections sur lesquelles j'ai travaillé sont les points **5 – Contraintes techniques**, **6 – Données, stockage et intégration**, **9 – Ressources et responsabilités**.

---

## Point 5 – Contraintes techniques et autres

J’ai défini les contraintes techniques du projet afin de cadrer les choix de développement et d’assurer la cohérence globale de l’application.

Le langage de programmation **Python** a été imposé comme technologie principale, avec une version minimale requise (Python ≥ 3.7) afin de garantir la compatibilité avec les fonctionnalités de typage avancées, notamment l’utilisation de `from __future__ import annotations`.

L’interface graphique est développée exclusivement à l’aide de la bibliothèque **Tkinter**, choisie pour sa disponibilité native dans Python et sa portabilité multi-plateformes. Ce choix implique également des contraintes spécifiques liées à la gestion de l’interface et des événements utilisateurs.

On a eu des différences entre plusieurs os au niveau de la gestion du défilement global (scroll). Celui-ci repose sur l’utilisation combinée des composants `Canvas` et `Frame`, ainsi que sur des bindings spécifiques aux événements souris. J’ai pris en compte les différences de comportement entre les systèmes d’exploitation (Windows, macOS et Linux) afin d’assurer une expérience utilisateur cohérente.

---

## Point 6 – Données, stockage et intégration

J’ai également formalisé la manière dont les données sont structurées et manipulées au sein de l’application.

Les données métier sont organisées à l’aide de **classes Python**, complétées par des constantes et des collections adaptées. Cette approche orientée objet permet une meilleure lisibilité du code, une maintenance facilitée et une évolution plus simple des fonctionnalités.

Pour le stockage et l’échange des données, j’ai retenu l’utilisation de formats standards tels que **JSON** et **CSV**. Ces formats ont été choisis pour leur simplicité, leur lisibilité et leur compatibilité avec l’écosystème Python.

L’intégration des données dans l’application est assurée via l’interface graphique Tkinter, permettant leur affichage, leur modification et leur gestion directe par l’utilisateur.

---

## Point 9 – Ressources et responsabilités

Enfin, j’ai identifié et décrit les ressources nécessaires à la réalisation du projet, ainsi que les responsabilités associées à chacune d’elles.

Sur le plan logiciel, le projet repose sur le langage Python et sur sa bibliothèque standard, notamment Tkinter et les modules système. Ces ressources assurent la mise en œuvre de la logique métier et de l’interface utilisateur.

Sur le plan technique et organisationnel, l’utilisation d’un **dépôt GitHub** constitue un élément central du projet. Celui-ci permet de centraliser le code source, de gérer les versions, de suivre les évolutions et de faciliter la collaboration entre les différents intervenants.

---

### 2. Séance 1 — Diagramme UML

Le diagramme permet d’identifier les principales classes, leurs attributs, leurs méthodes ainsi que les relations entre elles.
Cette étape a servi de base pour structurer le code Python et assurer une organisation claire de l’application.

---

## Écrire une application Python, en suivant les bonnes pratiques de programmation

### 3. Séance 1 — Base OO
-Fonctionnalité des [affaires classées](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil.py) (ligne 33) - Permet d'accéder à l'interface des affaires classées

-[Système de tri](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) non utilisé des affaires. Suite à un problème de connexion via les PCs de l'ephec, je n'ai pas pu implémenter mon filtre. Le filtre utilisé actuellement a été réalisée par un autre membre du groupe.

-Mise en couleur des boutons et des titres  ainsi que les polices d'écriture depuis un fichier [thème](https://github.com/Salfahin/Dev2-2025/blob/main/gui/theme.py). Ces ajouts ont été implémenté dans les pages d'[accueil](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil_view.py) (lignes 50-83/109/165-244/282-297), de [nouvelle affaire](https://github.com/Salfahin/Dev2-2025/blob/main/gui/nouvelle_affaire_view.py) (lignes 108/156/215/251-252), des affaires classées, du [filtre](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtrage.py) (lignes 94-117), d'[ouverture](https://github.com/Salfahin/Dev2-2025/blob/main/gui/ouvrir_affaire_view.py) (lignes 44-51/85-93/153) et de [modification](https://github.com/Salfahin/Dev2-2025/blob/main/gui/modifier_affaire_view.py) (lignes 207-235/347-352).

-Fonctionnalité pour récupérer les [logs](https://github.com/Salfahin/Dev2-2025/blob/main/core/logging_config.py) de l'application (actuellement non fonctionnels).

### 4. Séance 2 — @property

Cette approche permet de contrôler l’accès aux attributs des classes, d’assurer la cohérence des données et de respecter les principes de l’encapsulation.

[lien](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (lignes 9-27)

### 5. Séance 2 — Containers

Les containers Python tels que les listes et les dictionnaires sont utilisés pour stocker et manipuler les données du projet.
Des structures d’itération permettent de parcourir ces collections afin d’afficher, filtrer ou modifier les informations.

[lien](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (lignes 30-55)

### 6. Séance 2 — Exception

j’ai intégré la gestion des exceptions afin de rendre l’application plus fiable.
Les erreurs potentielles, comme les saisies incorrectes ou les problèmes de fichiers, sont gérées à l’aide de blocs try/except.

[lien](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (lignes 35-55/63-72)

### 7. Séance 2 — Avancé
*Utilisation d’au moins trois fonctionnalités parmi :*  
 
-[*filtres*](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (lignes 34-55)

-[*fonctions lambda*](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (lignes 62-72)
 
-[*décorateurs*](https://github.com/Salfahin/Dev2-2025/blob/main/gui/filtre_v2.py) (de type property)(lignes 5-23)

---

## Valider le code produit

### 8. Séance 3 — Spécifications et tests unitaires
*Deux spécifications bien rédigées.*  
*Deux tests unitaires pertinents.*  
*→ Ajouter le lien GitHub correspondant.*

---

## Comprendre et participer à l’organisation d’un projet informatique

### 9. Séance 3 — Participation
*Expliquer votre apport dans le projet :*  
- *Différentes parties de code*  
- *Choix collectif de l'application*

### 10. Séance 3 — Git
*Expliquer votre usage de Git :*  
- *format de noms de commits*  
- *nombre de commits*  
- *utilisation de branches*  
- *autres éléments pertinents*

---

## Bonus

*Lister et expliquer, avec liens github, les éléments valorisants, par exemple:*  
- *Quantité de travail exceptionnelle*  
- *Qualité du travail remarquable*  
- *Concepts avancés bien utilisés*  
- *Réalisation particulièrement intéressante* → *ajouter lien GitHub*  
- *Explications claires et structurées*  
- *Description sous forme de User Story*

### *Exemples supplémentaires possibles :*
- *Application communiquant via des sockets*  
- *Application exploitant une base de données*  
- *Architecture de type MVW (Model-View-Whatever) avec plusieurs interfaces synchrones*  
- *Programmation concurrente*  
- *Packaging complet d’une application (exécutable autonome)*  
- *Mise en place d’un système de logs adéquat*  
- *Workflow collaboratif Git (branches parallèles)*  
- *Automatisation d’étapes DevOps (CI/CD)*  
- *Pipeline avec GitHub Actions*  
- *Script automatisant des tâches système*
- *...*

---

*Dernière mise à jour : [date]*