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

| **Matériel**               | **Quantité** | **Prix unitaire** | **Total** |
|----------------------------|--------------|----------------|-----------|
| Arduino Uno                | 2            | 25             | 50        |
| Module Bluetooth HC-05     | 2            | 9              | 18        |
| Servomoteur HS-485HB       | 3            | 22             | 66        |
| Micro-servo FS90           | 2            | 7              | 14        |
| Moteur pas à pas Nema17    | 1            | 15             | 15        |
| Encodeur rotatif waveshare | 4            | 3.5            | 14        |
| **Impression**             |              |                |           |
| Pince                      | 46g          | 0.2€/g         | 0,92      |
| bras                       | 79g          | 0.2€/g         | 1,58      |
| Base du bras               | 38g          | 0.2€/g         | 0,76      |
| Contrôleur du bras         | 64g          | 0.2€/g         | 1,28      |
| Total                      |              |                | 181,54    |

## Bilan

L'objectif initial de notre projet était de compléter un rover par l'ajout d'un bras mécanique équipé d'une pince, capable de préhension d'objets au sol et dans l'environnement proche du bras. Le contrôle de ce bras se fait via un autre bras miniature équipé d'encodeurs rotatifs, dont les positions sont transmises par Bluetooth au bras sur le rover pour reproduction des mouvements.

### Réalisations et Défis

Le projet s'est déroulé avec succès, marqué par plusieurs réalisations notables et quelques défis. Les principaux accomplissements incluent :

- L'assemblage et la programmation réussis d'un bras mécanique fonctionnel, fixé sur le rover.
- L'implémentation efficace de la communication Bluetooth entre le bras miniature et le bras sur le rover.
- L'utilisation d'encodeurs rotatifs pour le contrôle du bras, qui a nettement amélioré la précision et l'impression du mouvement.

Cependant, nous avons rencontré un défi majeur : les servomoteurs initialement choisis (HS-485HB) ne possédaient pas suffisamment de force pour lever le bras. Cette limitation a été surmontée en intégrant des ressorts pour compenser le manque de force, permettant ainsi au bras de fonctionner comme prévu et de remplir le cahier des charges.

### Leçons Apprises

Ce projet a été une opportunité d'apprentissage importante pour notre équipe. Nous avons tiré plusieurs leçons, notamment :

- L'importance de tester tous les composants dans des conditions réelles avant leur intégration finale.
- La nécessité d'avoir une compréhension approfondie des capacités et des limites de chaque composant utilisé.

### Conclusion 

En conclusion, bien que le projet ait rencontré des difficultés, notamment en ce qui concerne la capacité de levage des servos, ces défis ont été surmontés avec succès. Le projet a finalement atteint tous ses objectifs. Les résultats obtenus sur cette preuve de concept permettent de voir les limites de notre concept et les éléments à modifier ou à conserver avant une possible construction pour une utilisation réelle. 

## Extensions Possibles

Au terme de ce projet, nous pouvons déjà envisager plusieurs pistes d'amélioration à notre projet telles que :

* L'ajout d'un support/trépied qui monte et qui descend sous le rover pour le stabiliser et éviter qu'il bascule lorsqu'un objet plus lourd est saisi à l'aide de la pince
* Le remplacement des servo-moteurs par des modèles plus puissants et plus légers afin d'avoir plus d'amplitude de contrôle sur les mouvements du bras motorisé, ou utilisation de vérin pour avoir plus de force sur les articulations
* Le remplacement des encodeurs rotatifs par des modèles avec de la résistance ou l'ajout d'éléments appliquant une résistance au niveau des encodeurs pour maintenir les articulations du bras miniature dans leur position. On  pourrait ainsi le manipuler dans une configuration debout, plus réaliste
* L'ajout de "grip" à la pince pour avoir une meilleure préhension des objets, ainsi qu'un capteur de pression afin de ne pas endommager la pince ou l'objet qu'elle tient.

## Remerciements

Nous remercions Germain et Noé de l'équipe du fablab pour le temps qu'ils ont passé à nous former aux différents appareils et à leurs propositions d'améliorations de la pince connecté.