On va maintenant s'intéresser à la consommation de notre circuit et de la manière dont on va prendre les mesures. Cela permettra aussi de prendre une batterie adaptée pour ne pas avoir besoin d'en changer trop souvent.

Tout d'abord le processeur reste allumé en mode sleep la plupart du temps. On choisit le premier mode dans le tableau issu du datasheet ci-dessous : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Sleep-mode.PNG?raw=true)

Ce qui donne une conso de 1,4 uA vu qu'on utilise le RTC. Il n'y a pas besoin d'avoir une rétention de RAM vu que l'on ne stock pas les mesures quand il n'y a pas de client

Vu qu'il n'est pas possible de réveiller le processeur par une requête, il faut que le processeur se réveille à chaque intervalle de temps pour essayer de trouver un client à proximité.

Le processeur va se réveiller chaque 1 heure pour faire une mesure. 

Génération d'onde carrée : Fréquence : 1 KHz, temps avant stabilité : 15 ms
ADC : fréquence : 10 kHz, 2 channels (1 pour la tension à l'entrée de la sonde et un pour la tension à la sortie de la sonde) 

Le tableau ci-dessous récapitule tous les éléments à prendre en compte pour le calcul de consommation : 








