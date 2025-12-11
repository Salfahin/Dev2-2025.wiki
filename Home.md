# Page principale du projet

*Pour chacun des points, expliquer ce que vous avez réalisé et compléter de manière adéquate.*

---

## Infos

### Membres du groupe
- *Étudiant 1 — Quentin Henrard*  
- *Étudiant 2 — Daniel Guimaraes*  
- *Étudiant 3 — Augustin Dubois*  
- *Étudiant 4 — Sébastien Carlier*

### Sujet du groupe
*L’application s’ouvre sur une interface permettant de créer une nouvelle affaire : on y encode la date et l’heure, le lieu, le type d’affaire, le premier agent, les photos, l’état et un résumé. En dessous, s’affichent les affaires en cours, à surveiller et gelées, différenciées par un code couleur, une icône de type et la date du dernier mouvement. En cliquant sur une affaire, on accède à toutes les informations, avec la possibilité d’ajouter des éléments ou de la clôturer (avec note, suite à donner, résumé automatique et confirmation).*

*Une seconde interface regroupe les affaires classées, triées par date de clôture, type ou zone géographique. En ouvrant une affaire classée, on voit le rapport et on peut la rouvrir. Une barre de recherche permet également de retrouver une affaire via des mots-clés.*

---

## Validations individuelles

- *[Validation Étudiant 1 – Quentin Henrard](./Validation-Etudiant-1.md)*
- *[Validation Étudiant 2 – Daniel Guimaraes](./Validation-Etudiant-2.md)*
- *[Validation Étudiant 3 – Augustin Dubois](./Validation-Etudiant-3.md)*
- *[Validation Étudiant 4 – Sébastien Carlier](./Validation-Etudiant-4.md)*

---

## Projet

### 1. Rédiger un cahier des charges fonctionnel

#### 1.1 Cahier des Charges
*Exprime un besoin client de manière claire et précise.*

[Lien vers le cahier des charges](./Cahier_des_charges.md)

#### Fournir le texte de la conversation réalisée avec le chatbot !
*Intégrer la conversation utilisée pour élaborer le cahier des charges. Il y  un bouton "partager en haut à gauche de la page de chat qui permet de télécharger la conversation.*  
→ *Échanges avec le bot*

[Quentin](https://chatgpt.com/share/6915ed44-6228-8011-b4ae-4f9bf548447f)
<br>[Daniel](https://chatgpt.com/share/6915ea94-938c-800d-8840-b7325b93557a)
<br>[Augustin](https://chatgpt.com/share/691c8e2d-5244-8008-aed3-6a36fd545367)
---

### 2. Concevoir et modéliser une solution sur base d’un cahier des charges

#### 2.1 Diagrammes de classes
*(++) Les diagrammes UML sont corrects et répondent au besoin.*
<br>[Diagramme UML](./Diagramme-UML)

#### 2.2 EPIC / User stories
*(+) L’application est découpée en EPIC et User Stories.*

### **EPIC 1 – Création d’une affaire**
- **User Story 1.1** : En tant qu’agent, je veux créer une affaire en encodant la date, l’heure, le lieu, le type, l’agent, l’état, les photos et un résumé afin qu’elle soit enregistrée.  
- **User Story 1.2** : En tant qu’agent, je veux que les champs obligatoires soient clairement visibles afin d’éviter les erreurs.

### **EPIC 2 – Gestion des affaires en cours**
- **User Story 2.1** : En tant qu’agent, je veux visualiser les affaires en cours, à surveiller et gelées grâce à un code couleur distinct.  
- **User Story 2.2** : En tant qu’agent, je veux consulter la date du dernier mouvement pour évaluer la priorité.

### **EPIC 3 – Consultation d’une affaire**
- **User Story 3.1** : En tant qu’agent, je veux accéder au détail complet d’une affaire.  
- **User Story 3.2** : En tant qu’agent, je veux ajouter des éléments supplémentaires à une affaire existante.

### **EPIC 4 – Clôture d’une affaire**
- **User Story 4.1** : En tant qu’agent, je veux clôturer une affaire avec une note et une suite à donner.  
- **User Story 4.2** : En tant qu’agent, je veux qu’un résumé automatique soit généré lors de la clôture.

### **EPIC 5 – Affaires classées**
- **User Story 5.1** : En tant qu’agent, je veux consulter les affaires classées triées par date, type ou zone géographique.  
- **User Story 5.2** : En tant qu’agent, je veux pouvoir rouvrir une affaire classée.

### **EPIC 6 – Recherche**
- **User Story 6.1** : En tant qu’utilisateur, je veux rechercher une affaire via des mots-clés.

#### 2.3 Application obtenue
*(+++) Le résultat répond au besoin (bonus : les dépasse, agréable à utiliser, joli).*

---

### 3. Écrire une application Python en suivant les bonnes pratiques de programmation

#### 3.1 Bonnes pratiques
*(+) Respect des bonnes pratiques : choix des variables, style PEP8, structures de contrôle claires, mise en page…*

- Utilisation de Python  
- Interface développée en Tkinter  
- Stockage des données en JSON  
  

#### 3.2 IDE et Linter
*(+) Utilisation d’un IDE avec un linter adéquatement configuré.*

- IDE utilisé : PyCharm  

#### 3.3 MVP
*(+) Un MVP a été réalisé.*
  

#### 3.4 Interface console
*(+++) Programme Python interactif avec interface en ligne de commande claire et documentée.*
  

#### 3.5 Cohérence
*(+) Le code correspond aux diagrammes de classes.*


#### 3.6 Interface GUI
*(+++) Programme Python interactif avec interface graphique claire et ergonomique.*

- Interface construite en Tkinter  
  

#### 3.7 Fichiers
*(++) Manipulation de fichiers.*

- Lecture et écriture en JSON  
  

#### 3.8 Qualité
*(+++) Application de qualité : technique, stable, sans bug.*
  

---

### 4. Valider le code produit

#### 4.1 Testing
*(++) Tests réalisés, politique de tests et code coverage.*

- Aucun test automatisé pour l’instant  
---

### 5. Comprendre et participer à l’organisation d’un projet informatique

#### 5.1 Projet
*(++) Lister ce que vous avez réalisé ou non pour chacune des étapes d’un projet informatique :*  

1. *Analyse*  
   
2. *Planning*  
   
3. *Design*  
   
4. *Développement*  
- Python  
- Tkinter  
- JSON  
   
5. *Testing*  
Aucun test pour l’instant.  
   
6. *Déploiement*  
   
7. *Maintenance*  
   
8. *Évaluation*  
   

---

*Dernière mise à jour : 11 décembre 2025*
