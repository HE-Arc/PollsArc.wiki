* [Maquettes](maquettes)

# Cahier des charges
Le but de projet est de développer une application web permettant de créer des petits sondages et d'inviter ses amis à y répondre. Un sondage pourrait être considéré comme privé ou publique. Les sondages publiques sont en accès direct sur le site. Pour les sondages privé, lors de la création il faudra préciser le nom des amis y ayant accès. 

Un sondage est composé : 
* d'un titre
* d'une question principale
* d'une liste de proposition

Les utilisateurs ont la possibilité de répondre à une des propositions et peuvent voir les résultats du sondage.

Il sera possible de rechercher les questionnaires via une barre de recherche sur le site.

Différentes statistiques seront proposées sur les différents questionnaires, tels que des graphes (camembert, histogramme).

**Objectifs supplémentaires :**

* Possibilité de préciser la durée de vie d'un questionnaire (il n'est pas supprimé, mais l'on ne plus y participer)
* Possibilité d'ajouter des tags aux sondages publics
* Utilisation des web socket pour avoir les résultats en direct

## Schéma base de données
![image](https://user-images.githubusercontent.com/15814181/72531126-23b8e080-3871-11ea-8bec-f9c602f1aee8.png)
[bdd.zip](https://github.com/HE-Arc/PollsArc/files/4071664/bdd.zip)