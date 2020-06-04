Pour notre circuit, nous avons besoin de choisir une référence de tension. Nous avons trouvé la suivante, bon marché, et de 1.25 V qui répond à nos besoins :

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/V-ref2.PNG?raw=true) 

Lien : https://www.mouser.ch/ProductDetail/?qs=QbsRYf82W3HpbHs%2FSsoyww%3D%3D

Il est également d'utiliser des Ampli OP pour diminuer la tension d'entrée de notre circuit afin d'éviter l’électrolyse de l'eau, nous avons voulu rester en dessous de 200mV, et nous avons donc pris un gain de 2/15 sur notre premier ampli.

Tout d'abord, en simulant nous nous sommes rendus compte qu'il fallait utiliser un Slew rate et un Gain bandwith assez élevé pour avoir un signal bien carré sur la sortie à mesurer. Avec un Slew rate de 4,5 V/us et un GBW de 10 Megaohms, nous avons un signal satisfaisant : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/SimulOPAMPs.PNG?raw=true)

Nous avons donc besoin de 2 ampli OP, nous avons choisi le dual channel suivant qui répond à ces spécifications : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/OP-AMP-45vus15M.PNG?raw=true)

Lien : https://www.mouser.ch/ProductDetail/?qs=xZ%2FP%252Ba9zWqaU8Tj%252BR1rwxQ%3D%3D

Il est important de noter que le signal de sortie doit ensuite être ré-amplifiée pour aller sur le GPIO. Cette tension de sortie ne doit pas dépasser 0,6 V. 

Sur la simulation ci-dessus, on remarque qu'on est en dessous de 0,6V. On peut prendre un gain de 5 et rester en dessous de 600Mv.

Sortie simulée : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Sortie_amplifi%C3%A9e.png?raw=true)

On voit que peu importe l'humidité de la terre, on reste en dessous de 600 mV. 

Le circuit complet est le suivant : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Circuit-LTSpice.PNG?raw=true)

