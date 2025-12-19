# Validation individuelle

---

## Nom de l’étudiant
**Guimaraes Daniel**

---

## 1. Séance 1 — Cahier des charges

Le travail réalisé sur le cahier des charges fonctionnel s’est limité au **point 3**.  

---

## 2. Séance 1 — Diagramme UML

Un premier **diagramme UML (brouillon)** a été réalisé afin d’avoir une vision globale du projet.  
Ce diagramme avait pour but d’identifier les principales classes (Affaire, Personne, services, etc.) et leurs relations, afin de mieux structurer l’architecture orientée objet avant l’implémentation du code Python.

---

### 3. Séance 1 — Base OO
*Principes orienté-objet : définir, instancier et utiliser.*  
*→ Ajouter le lien GitHub correspondant.*

👉 Lien GitHub : *à compléter*

---

## 4. Séance 2 — @property
Je n'ai pas utlisé de décorateur @property

👉 Lien GitHub : *à compléter*

---

## 5. Séance 2 — Containers

Différentes structures de données Python sont utilisées dans le projet :
- **Listes** : stockage des affaires, personnes impliquées, photos
- **Dictionnaires** : gestion des choix utilisateur (états, urgences)
- **Ensembles (set)** : filtrage unique des personnes lors de la recherche avancée
- **Tuples** : manipulation temporaire de données structurées (ex. rôle + nom)

Ces containers permettent une gestion efficace et lisible des données.

👉 Lien GitHub : *à compléter*

---

## 6. Séance 2 — Exceptions

Dans le cadre du projet, une exception personnalisée nommée ArmeValidationError a été créée afin de gérer les erreurs liées à la validation des données d’une arme.

Cette exception est définie dans le fichier core/models/arme.py (lignes 4-5). Elle est levée (raise) dans les setters de la classe Arme lorsque les règles métier ne sont pas respectées, par exemple lorsqu’un type d’arme est renseigné sans nom ou sans numéro de série.

L’exception est ensuite attrapée (try / except) dans les vues graphiques lors de l’ajout ou de la modification d’une arme, ce qui permet d’afficher un message d’erreur clair à l’utilisateur sans interrompre l’exécution du programme.

L’utilisation d’une exception personnalisée permet de centraliser les règles métier, d’assurer la cohérence des données et d’améliorer la robustesse de l’application.

---

## 7. Séance 2 — Fonctionnalités avancées

Plusieurs fonctionnalités avancées ont été mises en œuvre :

- **Expressions régulières** : nettoyage et normalisation du texte pour le filtrage
- **Fonctions lambda** : tri et filtrage des collections
- **Filtres et maps** : application de critères multiples sur les affaires
- **Normalisation Unicode** : suppression des accents pour une recherche robuste

👉 Liens GitHub : *à compléter (3 liens)*

---

## 8. Séance 3 — Spécifications et tests unitaires

Des spécifications fonctionnelles ont été définies, notamment pour :
- La création et la modification d’une affaire
- Le filtrage multi-critères (mot-clé, lieu, date, personnes)

Des tests unitaires ont été réalisés afin de vérifier la validité des traitements critiques, en particulier la gestion des dates et des filtres.

👉 Lien GitHub : *à compléter*

---

## 9. Séance 3 — Participation au projet

### Apport pratique
- Modification du code de **création et modification des affaires**
- Ajout de la possibilité de **classer une affaire**
- Mise en place d’un **format de date unique et cohérent**
- Gestion des dates impossibles dans la GUI et la CLI
- Implémentation d’un **filtrage avancé cumulatif**

En complément des fonctionnalités principales, j’ai également travaillé sur plusieurs **améliorations de détail**, visant à améliorer l’ergonomie et l’expérience utilisateur de l’application :

- Possibilité de **supprimer une affaire** depuis l’interface
- Gestion de la **suppression de personnes impliquées** lors de la modification d’une affaire
- Ajout du **scroll à la molette** dans les différentes fenêtres popup (filtrage, sélection des personnes, modification)
- Correction de comportements bloquants liés à l’affichage et à la navigation entre les fenêtres

Ces ajustements, bien que discrets, contribuent à rendre l’application plus fluide, intuitive et robuste.


### Apport organisationnel
- Harmonisation des comportements entre interface graphique et CLI

---

## 10. Séance 3 — Utilisation de Git

Git a été utilisé pour :
- Versionner le projet de manière régulière
- Utiliser des messages de commit clairs et explicites
- Centraliser le travail sur GitHub
- Faciliter le suivi de l’évolution du projet

👉 Lien GitHub : *à compléter*

---

## Bonus

### Éléments valorisants

- Mise en place d’une **interface CLI complète** en parallèle de la GUI
- Filtrage multi-critères cumulatif avec bouton *Appliquer filtre*
- Composant graphique personnalisé pour la **saisie de date et heure**
- Architecture orientée objet cohérente et évolutive
- Travail approfondi sur les **détails ergonomiques** de l’application (suppression dynamique, scroll fluide, gestion des fenêtres popup)
- Amélioration de l’expérience utilisateur sans impacter la structure globale du projet
- Utilisation d'une branche en parallèle


👉 Liens GitHub : *à compléter*

---

*Dernière mise à jour : 18/12/2025*
