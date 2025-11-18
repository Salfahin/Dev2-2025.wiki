```mermaid
classDiagram
    direction LR

    %% =========================
    %%        CLASSE AFFAIRE
    %% =========================
    class Affaire {
        +int id
        +string titre
        +string description
        +string typeAffaire
        +string zoneGeographique
        +datetime dateCreation
        +Statut statut
        +List~PersonneImpliquee~ personnes
        +List~Preuve~ preuves
        +List~Mouvement~ mouvements

        +ajouterPersonne(p: PersonneImpliquee)
        +supprimerPersonne(idPersonne: int)
        +ajouterPreuve(pr: Preuve)
        +supprimerPreuve(idPreuve: int)
        +ajouterMouvement(m: Mouvement)
        +supprimerMouvement(idMouvement: int)
        +changerStatut(nouveauStatut: Statut)
        +modifierTitre(nouveauTitre: string)
        +modifierDescription(nouvelleDescription: string)
    }

    %% =========================
    %%   PERSONNES / ROLES
    %% =========================
    class PersonneImpliquee {
        +int id
        +string nom
        +RolePersonne roleAffaire
        +string contact
        +string notes
    }

    class RolePersonne {
        <<enumeration>>
        SUSPECT
        TEMOIN
        VICTIME
        AUTRE
    }

    %% =========================
    %%         PREUVES
    %% =========================
    class Preuve {
        +int id
        +string typeMedia      // photo, vidéo, doc, audio...
        +string cheminFichier
        +string description
    }

    %% =========================
    %%        MOUVEMENTS
    %% =========================
    class Mouvement {
        +int id
        +datetime dateHeure
        +string typeMouvement   // NOTE, STATUT, AJOUT_PREUVE, ...
        +string commentaire
        +List~Preuve~ preuvesLiees
    }

    %% =========================
    %%          NOTES
    %% =========================
    class Note {
        +int id
        +datetime dateHeure
        +string contenu
    }

    %% =========================
    %%       UTILISATEURS
    %% =========================
    class Utilisateur {
        +int id
        +string nom
        +RoleUtilisateur role
    }

    class RoleUtilisateur {
        <<enumeration>>
        ENQUETEUR
        TECHNICIEN
        ANALYSTE
        PATROUILLEUR
        CHEF_SERVICE
        DETECTIVE_PRIVE
    }

    %% =========================
    %%        STATUT AFFAIRE
    %% =========================
    class Statut {
        <<enumeration>>
        EN_COURS
        A_SURVEILLER
        GELEE
        CLASSEE
    }

    %% =========================
    %%   GESTIONNAIRE DONNÉES
    %%  (JSON / FICHIERS)
    %% =========================
    class GestionnaireDonnees {
        +chargerAffairesDepuisFichier(chemin: string) List~Affaire~
        +sauvegarderAffairesDansFichier(chemin: string, affaires: List~Affaire~)
        +chargerAffaireParId(chemin: string, idAffaire: int) Affaire
    }

    %% =========================
    %%      SERVICE RECHERCHE
    %% =========================
    class ServiceRecherche {
        +rechercherAffaires(terme: string) List~Affaire~
        +filtrerParStatut(statut: Statut) List~Affaire~
        +filtrerParType(typeAffaire: string) List~Affaire~
        +filtrerParTexte(terme: string) List~Affaire~
    }

    %% =========================
    %%        RELATIONS
    %% =========================

    Affaire "1" --> "0..*" PersonneImpliquee : personnes
    Affaire "1" --> "0..*" Preuve : preuves
    Affaire "1" --> "0..*" Mouvement : mouvements
    Affaire "1" --> "1" Utilisateur : createur

    Mouvement "1" --> "0..*" Preuve : preuvesLiees
    Mouvement "1" --> "0..*" Note : notes
    Mouvement "1" --> "1" Utilisateur : auteur

    GestionnaireDonnees ..> Affaire : charge/sauvegarde
    GestionnaireDonnees ..> Preuve : utilise
    ServiceRecherche ..> Affaire : consulte
```