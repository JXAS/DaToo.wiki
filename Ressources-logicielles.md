# Préambule
Ce qui fait la puissance de cette solution, c'est la disponibilité de librairies fournies et collaboratives pour toutes sortes d'usage des bus d'entrées sorties mais aussi des protocole internet ou autre interface MIDI en passant par les bus I2C, SPI, la gestion d'une carte mémoire SD , des lignes PWM pour servocommande et bien d'autres choses.
Il y a une solution à tous vos projets.
Ces librairies sont écrites en C++, ce qui les rends plus facile à porter alors que les module RCM Rabbit se développait avec un compilateur C-like dont la compatibilité n'était pas assurée avec le C pour certains points. Néanmoins, on avait un noyau temps-réel collaboratif facile à mettre en oeuvre alors qu'ici, ce n'est plus le cas. Mais on peut s'appuyer sur des librariries développées par des tiers.

On dispose des librariries destinées au Arduino UNO et autres et,afin d'optimiser et de cibler certaines possibilités matérielle des Teensy, un ensemble de libraries spécifiques destinées à ce processeur ARM et optimisées pour lui.
Cest pour ça qu'on peut, pour commencer, utiliser l'EDI Arduino, qui, moyennant l'installation d'un petit bout de logiciel, permet la programmation et le téléchargement du module Teensy. Et, en plus, cette EDI fonctionne sous Mac OS et Windows
# Librariries nécessaires
## HTTP Server
### SPI.h
### NativeEthernet.h
* Accepter une requête et répondre 200 par exemple si tout s'est bien passé
* Détecter l'accès ou pas à internet (câble débranché ou accès interrompu à la connexion
## HTTP Client
### SPI.h
### NativeEthernet.h
* Envoi de requêtes HTTP de type POST et retour des Télécommandes
## XML Parser
### TinyXML (ou TiniXML-2) ou [yxml.h](https://github.com/JulStrat/LibYxml) plus récent semble-t-il.
* Parser le fichier de configuration sur le Serveur (JXAS Synology)
* Remplir les structures de données relatives au modules Xbee
* Récupérer les paramètres par défaut
## Gestion LCD-TFT
### Adafruit_ILI9341.h (gestion du processeur graphique)
### Adafruit_GFX.h (Gestion des graphiques évolués)
* Affichage des cadres, menus, télémesures TR et autres (tbd)
### URTouch.h (Gestion de l'écran tactile, à confirmer ou en trouver une autre)
## Gestion carte SD
### SPI.h
### SD.h
* Stockage des fichiers log locaux à des fins de debug
* stockage du fichiers de configuration XML pour le cas de l'impossibilité de le downloader.
## Gestion Horloge Temps Réel embarquée
### TimeLib.h (pour Teensy 3 et plus)
* Pour dater les logs ou déclencher des actions à heure fixe par exemple
## Gestion modules Xbee
### XBee.h
* Envoi des commandes vers les Xbee
* Réception des trames automatique asynchrones dites "I/O"
### SoftwareSerial.h
## Gestion Encodeur Incrémental (déplacement dans les menus)
### QuadEncoder.h
* Gestion des menus dans l'écran LCD-TFT

***

# Fonctions DadToo
* Formatage des datas de télémesure
* Parser des Télécommandes
* Récupération conf binaire et décommutation de celle-ci (si XML trop lourd à parser en local)
# Améliorations notoires
* Sécurité des transmissions (HTTPS par exemple)=> nécessité  d'un certificat
* Encryption du code embarqué
* Assurance des redémarrage propres et non bloquant en cas de panne secteur
* Garantir un fonctionnement autonome si isolé d'internet (Alarmes par exemple et pas de blocage style "Time-Out" sur les transmissions)
* Détection permanente d'une possible coupure internet que quelque nature qu'elle soit.
* Maximiser la vitesse d'horloge processeur si nécessaire.





