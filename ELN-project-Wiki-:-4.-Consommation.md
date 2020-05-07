On va maintenant s'intéresser à la consommation de notre circuit et de la manière dont on va prendre les mesures. Cela permettra aussi de prendre une batterie adaptée pour ne pas avoir besoin d'en changer trop souvent.

Tout d'abord le processeur reste allumé en mode sleep la plupart du temps. On choisit le premier mode dans le tableau issu du datasheet ci-dessous : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Sleep-mode.PNG?raw=true)

Ce qui donne une conso de 0,6 uA. Il n'y a pas besoin d'avoir une rétention de RAM vu que l'on ne stock pas les mesures quand il n'y a pas de client

Vu qu'il n'est pas possible de réveiller le processeur par une requête, il faut que le processeur se réveille à chaque intervalle de temps pour essayer de trouver un client à proximité.

Le processeur va se réveiller chaque 30 minutes et vérifier s'il trouve un client via Bluetooth, s'il n'y en a pas il se remet en mode sleep.

Dans le pire des cas, un fait donc 48 mesures par jour.

Le tableau ci-dessous récapitule tous les éléments à prendre en compte pour le calcul de consommation : 
