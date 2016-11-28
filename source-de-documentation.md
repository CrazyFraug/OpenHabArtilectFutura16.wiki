#source de documentation
Voici une liste de sites qui apportent une bonne documentation sur le système domotique.


site officiel:
http://www.openhab.org/
en bas de la page d’entrée, on peut avoir une demo par le bouton qui renvoie sur un serveur pour la démo.
Dans la section download, la version V1.8 est proposée en 1er, mais en bas de page, on a accès à la V2.0.
Sur la 1re ligne, qui correspond à la V1.8, on n’a pas besoin de charger les addons, car ils sont inclus directement dans le package de la V2.0 ; par contre on peut charger le package demo setup qui contient les fichiers de configurations de la présentation en demo (compatible V1.8 et V2.0).


Le logiciel est en java, ce qui le rend facilement compatible avec les différentes plateformes ; il demande la présence de java 1.8




site github:
https://github.com/openhab/openhab/wiki  
le wiki sur le site github est plus fourni que le site officiel.




Le projet a un forum pour chercher des réponses:
https://community.openhab.org




L’installation (ici c’est plutôt la v1.8 et pas la v2.0) peut être trouvée ici:
https://github.com/openhab/openhab/wiki/Ubuntu-on-x64


j’ai suivi une installation plus directe sur ce blog:
http://marcusjenkins.com/internet-of-house/
A noter: cette installation utilise la V1.8, qui marche bien ; malgré tout j’ai ensuite utilisé la V2.0 qui marche bien aussi. J’ai ensuite ajouté un peu plus de fonctionnalités que ce blogger.




On est très satisfait de l’utilisation de MQTT comme boîte aux lettres intermédiaire entre la centrale domotique et les capteurs.


On a utilisé le broker mosquitto (opensource, géré par la fondation eclipse).
Le broker se teste facilement en ligne de commande.


Pour la domotique on utilise un script python pour écouter les capteurs en USB et transmettre les messages au broker MQTT. On utilise la librairie python paho-MQTT pour cela.
Leur site contient des exemples faciles à récupérer:
https://pypi.python.org/pypi/paho-mqtt/1.1


hivemq est une alternative payante à mosquitto. Leur site est une source d’information claire sur MQTT:
http://www.hivemq.com/blog/mqtt-essentials/



Il y a un autre blog, une bonne source d’information sur le réseau et sur MQTT en particulier:
http://www.steves-internet-guide.com/



Si vous n’avez pas encore démarré votre broker mosquitto en local, vous pouvez communiquer avec un broker mosquitto disponible sur internet:
iot.eclipse.org 
un autre est fourni par openhab je crois.


