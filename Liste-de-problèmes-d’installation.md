Voici une liste de problèmes rencontrés lors de nos travaux. En dehors de ceux-ci, vous pouvez espérez que tout se passera comme prévu dans la documentation officielle. :)

##mosquitto
J’ai installé mosquitto sur mon laptop d’après les paquets officiels; c’est un linux mint (~ubuntu 14.04). Dans cette version il comprend MQTT en version 3.1 mais pas forcément en version 3.1.1 Lorsque je m’y connecte par la librairie python, je dois préciser que je me restreint à MQTT v3.1.1


##python
Je n’ai pas pu mettre au pas la librairie pyserial de lecture du port série. Elle est instable si je prends une vitesse supérieur à 9600 baud, sur mon laptop linux Mint et sur raspbian, alors que le moniteur de l’arduino arrive très bien à communiquer jusqu’à 115200.


##openHab

mauvaise réactivité de l’affichage 


en V2, il faut activer les modules séparément par l’interface web, en choisissant paper UI à la place de basic UI:
http://<hostname>:8080/paperui
