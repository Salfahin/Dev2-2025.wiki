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
-enum https://github.com/Salfahin/Dev2-2025/commit/27413beb2889a5f6140e4464fba70e434f1f27a3#diff-fe4c6e543bb224b046d34d6c9c3f9600162e576dc2512c670e91998dff2511a1 <br>ligne (cli.py 175-181)<br>
utilisation pour afficher en ligne de commande chaque arme dans l'affaire avec un indice commençant à 1
<img width="889" height="201" alt="image" src="https://github.com/user-attachments/assets/128c4b0c-c399-421d-8860-3a654af848f0" /> <br>
- sort() et fonction lambda: https://github.com/Salfahin/Dev2-2025/commit/150914ce127ac16df4364269d0be06b479f4345d#diff-6345f6419ba978e1175fa9ea6e33ea47b2efbad00bf90e3136717146c0347599 <br> ligne(filtrage.py 233-237) <br>
sort() permet de parcourir chaque élément de la liste "personnes" et de la trier, dans ce cas si on la trie via un paramètre grâce à la fonction lambda qui nous permet de trier sur le 1er indice <br>
<img width="869" height="151" alt="image" src="https://github.com/user-attachments/assets/c9b74dfa-5f77-4da0-b6fc-bab394bf420b" /> <br>

décorateur @staticmethod :  https://github.com/Salfahin/Dev2-2025/commit/f913567c011a1cadd1cc42ab5d46bb5acaf6375a#diff-2f815ef8115ebb5442f594084af360fa3b214671b8ba037c6cbadffcd9409465  <br> ligne (arme.py 78-87) <br>
La méthode from_dict est définie comme @staticmethod car elle permet de créer une instance de la classe à partir de données externes sans dépendre d’un objet déjà existant ni de l’état de la classe. Elle est donc logiquement liée à la classe mais indépendante des instances. 

<img width="631" height="284" alt="image" src="https://github.com/user-attachments/assets/c124a908-33a6-4f52-9828-74d4c19e2f7c" />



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
