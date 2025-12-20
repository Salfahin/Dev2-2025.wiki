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
https://github.com/Salfahin/Dev2-2025/commit/f913567c011a1cadd1cc42ab5d46bb5acaf6375a#diff-2f815ef8115ebb5442f594084af360fa3b214671b8ba037c6cbadffcd9409465  <br>
Class Arme qui contient tout ses attributs.<br>

on récupere les données fourni par l'utilisateur dans l'interface graphique pour creer une instance d'Arme
<img width="645" height="397" alt="image" src="https://github.com/user-attachments/assets/ee1618a0-20ad-4e0d-af0b-2cd026a55a2e" />


---

## 4. Séance 2 — @property
<img width="667" height="652" alt="image" src="https://github.com/user-attachments/assets/06618c51-970f-42fc-91db-64c8f7fe873a" />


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

Cette exception est définie dans le fichier core/models/arme.py (lignes 4-5).
<img width="372" height="58" alt="image" src="https://github.com/user-attachments/assets/c62edc5d-15c2-4b01-a0d0-e0511926d7ef" />
 Elle est levée (raise) dans les setters de la classe Arme lorsque les règles métier ne sont pas respectées, par exemple lorsqu’un type d’arme est renseigné sans nom ou sans numéro de série.
<img width="729" height="383" alt="image" src="https://github.com/user-attachments/assets/d2b9dea7-1b70-4f47-9532-4419853f94a3" />


L’exception est ensuite attrapée (try / except) dans les vues graphiques lors de l’ajout ou de la modification d’une arme, ce qui permet d’afficher un message d’erreur clair à l’utilisateur sans interrompre l’exécution du programme.<br>
<img width="681" height="639" alt="image" src="https://github.com/user-attachments/assets/cef853b8-8e32-462c-a0b6-a080d77ad447" />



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
<img width="759" height="713" alt="image" src="https://github.com/user-attachments/assets/79848e6f-45fc-4aaa-9ad0-fdc4d7149fa1" />


👉 Lien GitHub : *à compléter*

---

## 9. Séance 3 — Participation au projet

### Apport pratique
- Conspection du projet dans une interface en ligne de commande
- Ajout de la possibilité de **classer une affaire**
- Mise en place d’un **format de date unique et cohérent**
- Gestion des dates impossibles dans la GUI et la CLI
- Implémentation d’un **filtrage avancé**
- Ajout/suppression d'armes dans une affaire 
- Possibilité de **supprimer une affaire** depuis l’interface
- Gestion de la **suppression de personnes impliquées** lors de la modification d’une affaire
- Ajout du **scroll à la molette** dans les différentes fenêtres popup (filtrage, sélection des personnes, modification)
- Correction de comportements bloquants liés à l’affichage et à la navigation entre les fenêtres
- Modification du code de **création et modification des affaires**(exemple : les états des affaires, pour que sur toutes les différentes interfaces cela soit cohérents)

En complément des fonctionnalités principales, j’ai également travaillé sur plusieurs **améliorations de détail**, visant à améliorer l’ergonomie et l’expérience utilisateur de l’application :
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



👉 Liens GitHub : *à compléter*

---

*Dernière mise à jour : 18/12/2025*
