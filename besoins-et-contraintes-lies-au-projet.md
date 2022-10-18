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

#### La Formation
La formation possède, une salle avec des élèves et un formateur. La date de la formation peut-être ponctuelle avec une date d'entrée et de fin ou bien récurrente.
Le planning des formations personnalisé pourront être consultables par tous les utilisateurs ayant le statut de professeur/intervenant ou d'étudiant.
Les professeurs/intervenant pourrons laisser des remarques sur les salles afin que la maintenance soit informé.

#### La maintenance
La liste des problèmes rencontré par professeurs/intervenant pourrons être consulté et déclaré comme ticket avec un flag: initial, en cours, terminé.
Les personnes de la maintenance pourront vérifier sur le planning les salles non occupé.

#### La gestion de salles et personnel
Les salles peuvent être : crées, modifié, supprimé alors que les utilisateurs peuvent seulement être ajouté.


### Ses contraintes techniques et son architecture

La réalisation du projet comporte deux applications réalisées avec java spring. Une application sera un serveur API REST qui gère la base de données et qui fournit un résultat en format JSON à la deuxième application qui aura pour rôle d'interface graphique à l'utilisateur final.
