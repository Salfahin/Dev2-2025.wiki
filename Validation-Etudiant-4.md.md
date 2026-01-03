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
- **[`Affaire`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py#L8)**  
  Représente une affaire et contient les informations principales (titre, date, lieu, type, état, urgence, personnes impliquées).  
  Cette classe intègre également :
  - la conversion JSON (`to_dict`, `from_dict`),
  - des méthodes métier de calcul (`nombre_victimes`, `nombre_suspects`, `nombre_temoins`).

- **[`Personne`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/personne.py#L7)**  
  Représente une personne impliquée dans une affaire (victime, suspect, témoin, etc.).  


---

## Séance 2 — `@property`

Utilisation des getters et setters ligne 39 : [`@property`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/personne.py#L39)

---

## Séance 2 — Containers

### Listes (`list`)

Voici deux exemples de listes : 

ligne 20 : [`listPhoto`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py#L20)<br>
ligne 21 : [`listPersonnes`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/affaire.py#L21)

### Dictionnaires (`dict`)

Voici un exemple de dictionnaire : 

le json.load(f) crée le dictionnaire mais n'a pas encore de nom car il retourne juste une valeur

ligne 54 : [`def load`](https://github.com/Salfahin/Dev2-2025/blob/main/core/services/storage_service.py#L54)

Ensuite le nom data apparait quand la valeur retournée est stockée dans la variable

ligne 35 : [`data`](https://github.com/Salfahin/Dev2-2025/blob/main/core/services/affaire_service.py#L35)

---

## Séance 2 — Exceptions

voici un exemple de try/except dans accueil.py : 

ligne 126 : [`def supprimer_affaire`](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil.py#L126)

---

## Séance 2 — Avancé  

### Décorateurs

ligne 39 : [`@property`](https://github.com/Salfahin/Dev2-2025/blob/main/core/models/personne.py#L39)

---

### Fonctions lambda

Le bouton sert a supprimer une affaire classée : 
ligne 485 : [`lambda`](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil.py#L485)

le command=lambda montre une fonction anonyme avec deux paramètres : 
- p est le chemin du fichier de l'affaire
- c est le widget graphique de la carte

Quand on clique, la fonction supprimer_affaire est appelée dont voici le lien : <br>
ligne 119 : [`def supprimer_affaire`](https://github.com/Salfahin/Dev2-2025/blob/main/gui/accueil.py#L119)

---

# 4. Valider le code produit

## Séance 3 — Tests unitaires

Lorsque l'on définit un test, on commence par la préconditions (les données nécessaires au test), puis on vérifie que la précondition est respectée.
Ensuite on teste
Pour finir, il y a la postcondition, on vérifie que les résultats correspondent a la classe

1) Test de création d'une affaire : 
- création d'un object affaire
- initialisation de ses attributs

--> Le test vérifie que les valeurs passées au constructeur sont bien stockées.

ligne 8 : [`def test_creation_affaire`](https://github.com/Salfahin/Dev2-2025/blob/main/tests/test_affaire.py#L8)

2) Test des compteurs de personnes : 
- la logique métier de l'affaire 
- le comptage des personnes selon leur rôle

--> Le test vérifie que :

- le nombre de victimes est correct
- le nombre de suspects est correct
- le nombre de témoins est correct

ligne 32 : [`def test_personnes_compteurs`](https://github.com/Salfahin/Dev2-2025/blob/main/tests/test_affaire.py#L32)

---

# 5. Comprendre et participer à l’organisation d’un projet informatique

## Séance 3 — Participation

### En pratique
Voici les parties que j'ai rédigée : 
- la création des classes métier (`Affaire`, `Personne`)
- le développement de la logique métier (`AffaireService`)
- l’implémentation du stockage des données en JSON
- la création de l’interface graphique
- l’écriture des tests unitaires sauf test_arme.py

Fonctionnalités non réalisées par moi :  
- le bouton **Modifier une affaire**,  
- le bouton **Affaire classée**,
- le bouton **filtrage**,
- le bouton **supprimer**,
- l'interface en **ligne de commande**

---

## Séance 3 — Git

### Utilisation de Git
- J'ai fais **19 commits**, reflétant une évolution progressive du développement.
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

J'ai réalisé l'ensemble des User Stories.<br>
Le stockage des affaires se fait au format JSON.<br>
J'ai travaillé dans la branche "Sébastien"

---

# Dernière mise à jour  
*18/12/2025*

