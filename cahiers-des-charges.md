# Brief du cahier des charges

## la spécification 

L'école IMIE a sollicité l'entreprise DEVaction pour la réalisation d'une application web dans le cadre de son activité de centre de formation. IMIE a évoqué un besoin de gestion de ses salles, personnel et étudiant, mais aussi de planification.

L'application comportera plusieurs types d'utilisateurs avec des droits et action différentes, tel que : le responsable de gestion, Professeur/intervenant, Responsable de maintenance, responsable global et étudiant.

Cette application devra être accessible sur un PC local ou depuis un téléphone mobile


## Attendue de l’application

### La conception

La réalisation du projet comporte deux applications réalisées avec java spring. Une application sera un serveur API REST qui gère la base de données et qui fournit un résultat en format JSON à la deuxième application qui aura pour rôle d'interface graphique pour l'utilisateur final.


### Graphique Web

Pour utiliser l'application, il sera obligatoire de se connecter via une page d'authentification qui utilise un système JWT.

Une fois l'utilisateur connecté, les responbles de gestion pourra accéder à une page dédié à la création, suppression et modification d'une formation ; cette page se composera d'un nom, des dates de début et de fin ainsi qu'une liste de classe et de formateur. Le formulaire sera enregistré dans une table formation.

Pour créer une formation les responsables de gestion devront pouvoir créer, modifier, supprimer des salles et avec leur type qui leur appartient (fonctionnalité de la salle), mais aussi planifier les salles et formations.

Ce qui comprend sept pages au total pour les responsables de gestion:

1. Liste des formations

2. Gestion des formations

3. Liste des type de salle

4. Gestion des type de salle

5. Liste des salles

6. Gestion des salles

7. Planifier les formations avec leur salle

Une page pour que les étudiants, les professeurs et intervenants afin qu'ils consultent leur planning.

Les profs et intervenant auront la possibilité de laisser des remarques.

Les responsables de maintenance pourront consulter une liste de problèmes ou en détail .

Les responsable global pourront consulter la liste des utilisateurs, manager l'identité des utilisateur et lui attribuer une catégorie.

## Maquette

## Expression des besoins

### La réalisation

* Use Case
![TP_java_IMIE_use_case](https://user-images.githubusercontent.com/40481879/196442283-f4cdc2b4-7bf2-4a60-8a4b-75a22af015d9.svg)


* Schéma complet de la base de données (il sera généré par Jmerise)
* réaliser l’API en Spring. L’implémentation de token JWT est souhaitable
mais non exigée.
* Test des différentes routes en utilisant le module de test et Postman
