# Brief du cahier des charges

## Contexte et présentation du projet 

### Contexte : 
L'école IMIE a sollicité l'entreprise DEVaction pour la réalisation d'une application web dans le cadre de son activité de centre de formation. IMIE a évoqué un besoin de gestion de ses salles, personnels et étudiants, mais aussi de planification.

### Objectif :
L'application comportera plusieurs types d'utilisateurs avec des droits et action différentes, tel que : le responsable de gestion, Professeur/intervenant, Responsable de maintenance, responsable global et étudiant, responsables pédagogiques

## Besoins et contraintes liés au projet

### L’analyse et l’expression de ses besoins fonctionnels 

#### Améliorer la gestion de réservation de salles dans l’établissement
1. Une salle est caractérisée par son no, son nom, le nombre de places, son
type (ordinaire, munie d’ordi, multimédia, langue, amphi)
2. Uns salle doit pouvoir être ajoutée, modifiée, supprimée, du système de
gestion
3. Un type de salle doit pouvoir être ajouté, modifié, supprimé, du système de
gestion
4. La planification est possible pour la semaine courante et la semaine suivante
5. certaines réservations sont récurrentes (ex : une salle, tjrs le jeudi pm, cours
précis)
6. Un cours ou formation est caractérisé par un nom, des dates de début et de
fin, un formateur, une classe (ex MS2D2023)
7. Les classes (ex MS2D2023) sont connues dans l’appli par leur nom, pour
leur nombre de personnes
8. Le/les responsables de la gestion (RG) ont accès à l’outil en
création/modification/enlèvement des informations ci-dessus. Elles réalisent
le planning pour la semaine à venir, peuvent encore modifier la semaine
courante si la date n’est pas écoulée.
9. Le décalage semaine suivante vers semaine courante se fait
automatiquement le lundi à 0 heure.
10. Les responsables pédagogiques de formation (RF) informent les RG par un
moyen externe à l’outil. Ils ont accès à l’outil en consultation.
11. Les profs/intervenants ont accès à l’outil en consultation. Ils peuvent faire
une remarque (sous forme de texte) sur un problème rencontré dans la salle
(pb rétro, fenêtre abîmée ...). L’appli fournit les salles et dates le concernant
pour la semaine courante
12. Les étudiants consultent l’appli pour connaître les salles et dates pour la
semaine courante.
13. Le responsable de maintenance peut avec l’appli consulter la liste les pb
annoncés, ainsi que les moments où les salles ne sont pas occupées. Il peut
modifier l’état du pb : initial, en cours, terminé.
14. Le responsable global de l’application peut ajouter des utilisateurs
(étudiants, RG, RF, formateur, resp maintenance) en utilisant une vue de
l’application. Il peut aussi envoyer un fichier de format à choisir (xls, xml)
pour un traitement massif (ex : ajout d’une promo)



#### Graphique Web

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

#### Maquette


### Ses contraintes techniques et son architecture

La réalisation du projet comporte deux applications réalisées avec java spring. Une application sera un serveur API REST qui gère la base de données et qui fournit un résultat en format JSON à la deuxième application qui aura pour rôle d'interface graphique pour l'utilisateur final.








### La réalisation

* Use Case
![TP_java_IMIE_use_case](https://user-images.githubusercontent.com/40481879/196456781-23752894-0698-49c6-9c51-27fcd3741fc6.svg)


* Schéma complet de la base de données (il sera généré par Jmerise)
* réaliser l’API en Spring. L’implémentation de token JWT est souhaitable
mais non exigée.
* Test des différentes routes en utilisant le module de test et Postman
