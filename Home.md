Welcome to the OpenHabArtilectFutura16 wiki!

# Origine du projet de maison domotisée
Le fablab [artilect](http://open.artilect.fr/fab-tronic/) a commencé à domotiser une maquette de maison, à l'occasion de futurapolis 2016. Le projet doit être poursuivi pour les futurs expositions et enrichi au fur et à mesure. C'est pourquoi le code associé à la maison est deposé sous ce wiki.

## Vue globale de la maison domotisée
La maquette est une réplique d'une maison de l'architecte Jean Prouvé.  
L'architecture principale de la domotique est la suivante: une raspberry fait tourner le logiciel de domotique [OpenHab] (http://www.openhab.org/) et un broker (boîte aux lettres) MQTT, les équipements sont commandés par des arduino nano

## Contenu du dépot
La plupart des fichiers du dépot sont ceux qu'on trouve dans le repertoire *conf* de OpenHab. 
On trouve aussi des fichiers pour l'administration de la raspberry, dans *RaspAdmin*. 
Les scripts python qui permettent la connection aux arduino est dans *Python_MQTT2Arduino* ; 
il contient aussi  les sketchs arduino. 

Au final on utilise la V2.0 de OH. 

