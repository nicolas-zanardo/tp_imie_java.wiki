# Brief du cahier des charges

## Contexte et présentation du projet 

### Contexte : 

L'IMIE est une école de la filiale IFCV qui est organisme spécialisé depuis 30 ans sur la formation en alternance. Le groupe forme environ 1600 étudiants chaque année.

Suite à un besoin d'amélioration sur la gestion des réservations de salles dans l'établissement, l'IMIE nous a sollicité pour la création d'une application web.

### Objectif :

Cette application permettra de facilité :

- la gestion et planification des salles

- la gestion du personnel et étudiant

- la consultation d'un calendrier et la remontée des problèmes rencontrés dans une salle.

L'application comportera également plusieurs types d'utilisateurs avec des droits et action différentes, tel que : le responsable de gestion, Professeur/intervenant, Responsable de maintenance, responsable global et étudiant, responsables pédagogiques.


## Besoins et contraintes liés au projet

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

### L’analyse et l’expression de ses besoins fonctionnels 

#### La Formation
La formation possède, une salle avec des élèves et un formateur. La date de la formation peut-être ponctuelle avec une date d'entrée et de fin ou bien récurrente.
Le planning des formations personnalisé pourront être consultables par tous les utilisateurs ayant le statut de professeur/intervenant ou d'étudiants.
Les professeurs/intervenant pourrons laisser des remarques sur les salles afin que la maintenance soit informé.

#### La maintenance
La liste des problèmes rencontré par professeurs/intervenant pourrons être consulté et déclaré comme ticket avec un flag: initial, en cours, terminé.
Les personnes de la maintenance pourront vérifier sur le planning les salles non occupé.

#### La gestion de salles et personnel
Les salles peuvent être : crées, modifié, supprimé alors que les utilisateurs peuvent seulement être ajouté.


### Ses contraintes techniques et son architecture

La réalisation du projet comporte deux applications réalisées avec java spring. Une application sera un serveur API REST qui gère la base de données et qui fournit un résultat en format JSON à la deuxième application qui aura pour rôle d'interface graphique pour l'utilisateur final.


## La réalisation

### Use Case
![TP_java_IMIE_use_case](https://user-images.githubusercontent.com/40481879/196456781-23752894-0698-49c6-9c51-27fcd3741fc6.svg)

### Maquette

![TP imie](https://user-images.githubusercontent.com/40481879/196541860-f208b1c2-6d81-40b9-9ed4-4eb96501f26f.svg)
![TP imie(1)](https://user-images.githubusercontent.com/40481879/196542034-5bece794-de78-4ab1-904f-d9ce95ec5faf.svg)

### Tableau des listes des routes

**// TODO**

* Schéma complet de la base de données (il sera généré par Jmerise)
* réaliser l’API en Spring. L’implémentation de token JWT est souhaitable
mais non exigée.
* Test des différentes routes en utilisant le module de test et Postman
