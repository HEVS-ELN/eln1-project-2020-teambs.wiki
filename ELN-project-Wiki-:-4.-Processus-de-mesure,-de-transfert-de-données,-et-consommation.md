On va maintenant s'intéresser à la consommation de notre circuit et de la manière dont on va prendre les mesures. Cela permettra aussi de prendre une batterie adaptée pour ne pas avoir besoin d'en changer trop souvent.

Tout d'abord le processeur reste allumé en mode sleep la plupart du temps. On choisit le premier mode dans le tableau issu du datasheet ci-dessous : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Sleep-mode.PNG?raw=true)

Ce qui donne une conso de 1,4 uA vu qu'on utilise le RTC. Il n'y a pas besoin d'avoir une rétention de RAM vu que l'on ne stock pas les mesures quand il n'y a pas de client

Vu qu'il n'est pas possible de réveiller le processeur par une requête, il faut que le processeur se réveille à chaque intervalle de temps pour essayer de trouver un client à proximité.

Le processeur va se réveiller chaque 1 heure pour faire une mesure. 

Génération d'onde carrée : Fréquence : 1 KHz, temps avant stabilité : 15 ms
ADC : fréquence : 100 kHz, 2 channels (1 pour la tension à l'entrée de la sonde et un pour la tension à la sortie de la sonde), 1000 mesures par channel

Il y a un 3eme channel utilisé pour la batterie, mais il suffit de prendre cette mesure 1x par jour, donc c'est négligeable dans notre calcul. De même pour notre 4eme channel utilisé pour la tension de référence

Le tableau ci-dessous récapitule tous les éléments à prendre en compte pour le calcul de consommation : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Consommation.JPG?raw=true)

A noter qu'ici nous avons décidé de chercher une autre tension de référence qui consomme beaucoup moins que la précédente.

Stratégie de mesure : 

* Temps de stabilisation : 15 ms
* Temps nécessaire à faire toutes les mesures : 20 ms
* Temps de calcul : 10 ms
* Temps total pour une mesure : 45 ms
* Sleep -> 1h

-> ceci 1x par heure

Boucle BLE :

1. 30 sec advertise -> intervalle de 0.2 sec
2. Client found : send data (5ms pour envoyer) + sleep 2h (il n'est pas nécessaire d'envoyer plus que chaque 2 heures l'humidité ne change pas si vite)
3. Client not found : sleep 20 min

Après calculs (les détails se trouvent dans le rapport), on se rend compte que la batterie (CR1632) tient à peine un mois. Pour améliorer ceci, il faut ajouter un MOSFET dans notre circuit qui coupe l'alimentation de l'ampli OP et de la tension de référence lorsque l'on ne fait pas de mesure. 

Avec un MOSFET, on passe de 30 jours à 6 ans et demi !!













