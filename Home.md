Welcome to the OpenHabArtilectFutura16 wiki!

# Origine du projet de maison domotisée
Le fablab [artilect](http://open.artilect.fr/fab-tronic/) a commencé à domotiser une maquette de maison, à l'occasion de futurapolis 2016. Le projet doit être poursuivi pour les futurs expositions et enrichi au fur et à mesure. C'est pourquoi le code associé à la maison est deposé sous ce wiki.

## Vue globale de la maison domotisée
La maquette est une réplique d'une maison de l'architecte Jean Prouvé.  
L'architecture principale de la domotique est la suivante: une raspberry fait tourner le logiciel de domotique [OpenHab] (http://www.openhab.org/) et un broker (boîte aux lettres) MQTT ; les équipements sont commandés par des arduino nano ; les cartes sont reliés directement à la raspberry par un hub USB.

## Contenu du dépot
La plupart des fichiers du dépot sont ceux qu'on trouve dans le repertoire `conf` de OpenHab. 
On trouve aussi des fichiers pour l'administration de la raspberry, dans `RaspAdmin`. 
Les scripts python qui permettent la connection aux arduinos est dans `Python_MQTT2Arduino` ; 
ce répertoire contient aussi les sketchs arduinos. 

## Point de départ pour la domotique
Le logiciel OpenHab a été choisi parce que le blog ci-dessous détaillait la chaine complète qui menait aux appareils électroniques.  
On peut trouver la documentation nécessaire à la domotique sur le site du logiciel [OpenHab](http://www.openhab.org/). En 2016 la version officielle était la V1.8, mais on a utilisé la V2.0 ; il y a très peu de différence dans les fichiers de configuration. Si on veut voir rapidement l'aspect du logiciel, on peut se connecter au serveur permanent qui est mis à disposition librement : [demo.openhab](http://demo.openhab.org:8080/start/index).  
Comme la documentation du site openhab est très fournie, il est plus rapide de se faire une idée en applicant le blog de [Marcus Jenkins](http://marcusjenkins.com/internet-of-house/).

