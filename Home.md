# Projet Objet Connecté

Ce projet a pour but de compléter un rover (dont le wiki est trouvable [ici](https://projetobjetsconnectes.gricad-pages.univ-grenoble-alpes.fr/pocsiteweb/2020/12/31/20rover/rover/)), via l'ajout d'un bras mécanique équipé d'une pince, permettant la préhension d'objets au sol et dans l'environnement proche du bras. La commande du bras se fait à l'aide d'un autre bras miniature équipé d'encodeurs rotatifs, les positions de ceux-ci étant envoyées par Bluetooth au bras sur le rover pour qu'il puisse les reproduire. 

Notre équipe constituée de Hadrien Eyraud, Maxime Lhermite, Arthur Pinto Rosa et Dorian Voland a travaillé dessus, en 2023-2024.

## Liste du Matériel Utilisé

| Matériel  | Quantité          | Raison |
| :--------------- |:---------------:| -----:|
| Arduino Uno  |   2        |  Contrôle du bras motorisé et enregistrement de la position du bras miniature |
| Module Bluetooth HC-05  |   2        |  Envoi et réception des trames de position entre les Arduino |
| Servomoteur HS-485HB  |   3        |  Mouvement des bras et de la pince |
| Micro-servo FS90  | 2             |   Fermeture et ouverture de la pince |
| Moteur pas à pas Nema17  | 1          |    Rotation au niveau de la base |
| Encodeur rotatif waveshare  | 4          |    Enregistrement des mouvement de la pince de commande |

## Scénario d'Utilisation

Le schéma suivant résume le déroulement des deux programmes en parallèle.

![Scénario POOC](https://github.com/eyraudh/POOC/assets/62841004/4b0d9e57-c65b-4795-a0af-fa79ce7380e6)

Comme présenté dans le diagramme ci-dessus, nous disposons d'un Arduino branché au bras miniature et aux encodeurs rotatifs qui sont fixés sur ce bras. Le programme tournant sur cet Arduino reçoit donc la position de chaque encodeur à chaque fois que l'un d'entre eux change de position. Toutes les positions sont alors empaquetées dans un tableau d'entiers qui sont envoyés dans une trame par Bluetooth. Cela fonctionne de manière similaire lorsque c'est le bouton de la pince qui est actionné.

Le second Arduino est branché sur le bras motorisé fixé sur le rover. Chaque moteur se trouvant sur une des articulations du bras correspond à un encodeur rotatif du bras miniature. Les moteurs de la pince sont contrôlés par le bouton du bras miniature. Le programme de ce bras tourne en permanence en attente de recevoir des trames par Bluetooth. Lorsque c'est le cas, les positions ou l'action de la pince empaquetées sont décodées. Les ordres correspondants sont envoyés aux moteurs associés.
Si d'autres trames sont reçues avant que le dernier ordre reçu soit totalement exécuté, cet ordre est outrepassé. Ainsi, on s'assure que le bras parcoure le chemin minimal pour atteindre le dernier ordre de position reçu.

## Budget approximatif

| Matériel                   | Quantité | Prix unité | Total  |   |
|----------------------------|----------|------------|--------|---|
| Arduino Uno                | 2        | 25         | 50     |   |
| Module Bluetooth HC-05     | 2        | 9          | 18     |   |
| Servomoteur HS-485HB       | 3        | 22         | 66     |   |
| Micro-servo FS90           | 2        | 7          | 14     |   |
| Moteur pas à pas Nema17    | 1        | 15         | 15     |   |
| Encodeur rotatif waveshare | 4        | 3.5        | 14     |   |
| Impression                 |          |            |        |   |
| Pince                      | 46g      | 0.2€/g     | 0,92   |   |
| bras                       | 79g      | 0.2€/g     | 1,58   |   |
| Base du bras               | 38g      | 0.2€/g     | 0,76   |   |
|                            |          |            |        |   |
|                            |          |            |        |   |
|                            |          |            |        |   |
|                            |          |            | 180,26 |   |

## Bilan

## Extensions Possibles

* Support qui monte et qui descend sous le rover pour le stabiliser et éviter qu'il bascule lorsqu'un objet est saisi
* Servo-moteurs plus puissants et plus légers afin d'avoir plus d'amplitude de contrôle sur les mouvements du bras motorisé
* Encodeurs rotatifs avec de la résistance / éléments appliquant une résistance pour maintenir les articulations du bras miniature dans leur position (et ainsi pouvoir le manipuler dans une configuration debout, plus réaliste)