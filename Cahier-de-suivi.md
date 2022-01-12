# Document de suivi

_Musical Data Visualisation_

 _Victor Favre, Tom Montauriol, Jérémy Kritikos et Marion Vertessen_

L'objectif de ce document est dé présenter le travail effectué dans le cadre de notre projet de Data Visualisation à l'Université Lyon 1 pendant l'année 2021/2022.


## Du 16/11/2021 au 23/11/2021
Mise en place du groupe et choix du sujet. Nous avions dans un premier temps pensé à l'utilisation des données lié à nos déplacements TCL. Cependant, nous ne savions pas quelles données allaient être accessible et le temps de réponse de TCL à notre demande a été trop long pour que l'on continue sur cette idée. Nous avons donc décidé d'orienter notre réflexion sur le traitement de données musicales. En effet, en discutant entre nous, nous sommes arrivés à la conclusion que nous utilisions tous une application pour écouter de la musique. De fait, nous avons demandé aux différentes applications (Spotify et Deezer) de nous envoyer nos données personnelles liées à nos comptes. 

## Du 23/11/2021 au 30/11/2021
Nous avons commencé à préciser notre projet durant cette période. De plus, nous avons également reçu nos données sur la plateforme Spotify Les grandes étapes sont listées ci-dessous
### Situer le contexte 
Nous avons formulé 10 questions au format "How might we?":
1.  Comment pourrait-on visualiser la nationalité des artistes ?
2. Comment pourrait-on représenter l'écoute sur les différents appareils ?
3. Comment pourrait-on représenter la timeline de l'année de sortie des albums ?
4. Comment pourrait-on relier les membres du groupe à travers leurs musiques ?
5. Comment pourrait-on visualiser les genres de musiques les plus écoutées ?
6. Comment pourrait-on visualiser la durée de l'écoute de chaque saison ?
7. Comment pourrait-on visualiser la langue des chansons écoutées ?
8. Comment pourrait-on visualiser la durée d'écoute en fonction des années, mois et jours ?
9. Comment pourrait-on visualiser les playlists des différentes personnes ?
10. Comment pourrait-on visualiser la lecture des playlists auto-générées?

### Brainstorming 
Nous avons sélectionné les questions 4 et 5 suite à un vote des différents membres du groupe (3 votes par personne)
Nous retrouvons les différentes esquisses ci-dessous :
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut1.jpeg)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut2.jpeg)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut3.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut4.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut5.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut6.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut7.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/debut8.png)

### Esquisser les données
Dans le tableau ci-dessous, on retrouve le tableau des différentes données que Spotify nous a transmis :

| PlayLists  | Streaming History          | 
| :---------------: |:---------------:| 
| Nom |  endTime        |  
| Date de dernière modification  | Nom artiste et nom musique             |   
| Nom de la musique, artiste, album  | Temps d'écoute          |   

Les données que l'on souhaite avoir sont : 
* Nationalité de l'artiste
* Genre de la musique
* Temps d'écoute et nombres d'écoute
* Chanteur
* Nom de la musique

les données que l'on peut récupérer : 
* Requêter l'API de Spotify pour avoir les informations sur les musiques (pour la nationalité de l'artiste et le genre des musiques)
* Déduire le temps d'écoute et le nombre d'écoutes des données que l'on possède déjà 

### Crazy 8s

On retrouve à ces liens nos esquisses de crazy 8s : 

* [Crazy 8s Marion](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/Marion.jpg)
* [Crazy 8s Jeremy](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/Jeremy.jpeg)
* [Crazy 8s Tom](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/tom.jpg)
* [Crazy 8s Victor](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/Crazy_victor.pdf)


### Raffiner

On a donc pu réaliser les esquisses finales suivantes : 

![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/final.png)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/Final2.jpg)
![](https://github.com/La-team-croquette/Musical-Data-Visualization/blob/main/Esquisses/final3.jpeg)


Ces esquisses peuvent éventuellement être modifiées au cours du projet pour correspondre aux contraintes temporelles ou des données par exemple.

## Du 01/12/2021 au 09/12/2021

Durant cette phase, nous avons eu l'occasion de réaliser notre document de cadrage. Ce document a pour objectifs de finaliser le cadrage du projet (sujet, disponibilité des données, approche...), d'identifier les travaux important liés au projet, proposer les premières pistes de conception et de valider nos choix techniques. 

Ce document est accessible dans notre Wiki à la page : [Document de cadrage](https://github.com/La-team-croquette/Musical-Data-Visualization/wiki/Document-de-cadrage)

## Du 10/12/2021 au 14/12/2021

Cette phase est une phase de peer-review, nous avons donc évalué le document de cadrage d'un autre groupe et un autre groupe a évalué notre travail :
 
- [Notre document de peer-review ](https://docs.google.com/document/d/15YarWW1tKUtvV3KEgqP_9kv6s_jvm8Ky_Izq_KDIH3k/edit)
- [Le document de peer-review de notre travail](https://docs.google.com/document/d/1fzFJkyIIAHzbxHgis8UgeTybS7fqEeh3pPoLwle-txs/edit)

## Le 14/12/2021

Création du projet WebStorm pour la visualisation, prise en main des différents outils, exploration des données et recherche d'exemples déjà existants et réutilisation. 

De plus, nous nous sommes réparti des rôles afin que chacun puisse se concentrer sur une partie du projet:

- Tom : la visualisation avec les noeuds et les liens
- Marion : mise en place du curseur lié au temps
- Jérémy : mise en place du tri par genre
- Victor : tri des données

## Du 14/12/2021 au 05/01/2022

#### Résumé Tom:

Ce qui a été fait :
- Modèle du site internet à partir de BootStrap…
- Visualisation des musiques communes 
- graphe indiquant le nombre de musiques par personnes
- Créer les fichiers nœuds-liens

Ce qu'il reste à faire : 
- Faire d'autres graphiques informatifs ?
- Régler le problème d'une musique indiscipliné
- calculer les informations sur les données
- Ajouter les jours d'écoutes sur les liens

#### Résumé Victor:

Ce qui a été fait : 
- Requêter l'API pour récupérer le genre des musiques
- Réduction du nombre de genres

Ce qu'il reste à faire :
- Pie chart indiquant la répartition des genres 
- Ajouter la nationalité des artistes et pie chart de la répartition de la nationalité des artistes
- Temps d'écoute total de chaque artiste

#### Résumé Marion

Ce qui a été fait : 
- Slider temporel qui contient uniquement les dates où il y a eu des écoutes
- Graphique représentant le temps d'écoute au cours du temps 
- Dropdown qui permet de sélectionner la timeline souhaitée (mois, année, semaines…)

Ce qu'il reste à faire : 
- Trier les données par mois, semaines et année
- Faire du scale sur le diagramme et rajouter une échelle cohérente
- Faire une carte montrant la répartition des nationalités des artistes

#### Résumé Jérémy

Ce qui a été fait : 
- Checkboxs permettant de sélectionner un genre
- Filtrer dataset en fonction du genre musicale

Ce qu'il reste à faire : 
- Refaire le style, car problèmes avec bootstrap
- Mettre les vraies données
- Faire en sorte que quand on clique sur une checkbox ça remette à jour le graphique

## Du 05/12/2021 au 12/01/2022

Durant cette période nous avons fixé certains bogues tels que : 
- Musique indisciplinée remise à sa place
- Filtre sur le genre musical combiné avec les jours 
- Affichage dynamique du pie chart

De plus, nous avons également prit certaines décisions concernant : 
- L'affichage des genres : les genres sont caractérisés par différents types sur l'API spotify. Nous avons décidé de garder pour une musique donnée l'ensemble des genres qui lui sont reliés. De fait, dans la légende situé à gauche de l'écran, on peut voir ces différents genres. 
- Rajouter une sélection plus précise sur les musiques pour le graphe principal. 

## Le 12/01/2022 (soutenance)

Remarques du professeur : 
- Uniformiser les couleurs entre personnes et genres musicaux dans les diféfrents charts
- Uniformiser les styles.

Nous avons réalisé les modifications à la suite de la soutenance.