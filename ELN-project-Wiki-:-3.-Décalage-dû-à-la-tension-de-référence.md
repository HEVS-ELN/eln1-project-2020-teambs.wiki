A cause de notre référence de tension, on peut observer que le signal d'entrée n'est pas symétrique par rapport à 0, comme s'il y avait un offset DC d'environ +100mV. Le fait d'ajouter un condensateur après cette tension d'entrée permet de rééquilibrer le signal en supprimant cet effet. Nous avons pris un condo de  valeur 47 nF et cela nous donne la simulation suivante : 

Simulation : ![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Simulation-condo.JPG?raw=true)

Le fait d'ajouter un condo ajoute une contrainte supplémentaire. En effet, il faut attendre un certain temps avant de pouvoir prendre en compte les mesures pour qu'elles soient correct. On voit qu'après 15 ms le signal a l'air de s'être stabilisé.