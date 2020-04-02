# Projet : sonde de mesure d'humidité

Le but du projet est de réaliser un circuit électronique qui sert à mesurer l'humidité d'un terreau. Celui-ci peut avoir un taux d'humidité allant de terre séchée au four à sol complètement noyé. 

La première partie du travail à réaliser consiste à simuler le fonctionnement de la sonde. Le circuit est modélisé selon le schéma suivant : 
![](ttps://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Circuit1.JPG?raw=true)

1) A partir du circuit ci-dessus, on peut écrire une équation pour le rapport des tensions V2/V1. Dans un premier temps, nous ignorons l'influence de Rscope et Cscope. 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/ELN-point1.JPG?raw=true)

2) Cette équation peut être exprimée en une partie amplitude et une partie argument. L'amplitude est calculée en prenant le module de l'expression et l'argument en prenant l'arctan de la partie imaginaire sur la partie réelle : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/ELN-point2.JPG?raw=true)

3) Pour notre simulation sur Matlab, nous avons besoin d'exprimer la valeur de la résistance Rpr en fonction de la phase et de l'amplitude de V2, ainsi que de la résistance R1, ce qui nous donne :  

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/ELN-point3.JPG?raw=true)

4) Similairement, nous avons exprimé la valeur de la capacité Cpr en fonction de la phase de V2, de sa fréquence, de R1 et de Rpr : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/ELN-point4.JPG?raw=true)