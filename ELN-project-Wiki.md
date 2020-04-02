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

5) Une fois ces expressions trouvées, nous les avons plotées sur MATLAB, dans un premier temps en ignorant l'influence de Cscope et Rscope, ce qui nous donne les graphe suivant pour Rpr : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Rpr_sans_Rscope.JPG?raw=true)

Et pour Cpr : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Cpr_sans_Cscope.JPG?raw=true)

On aperçoit donc 5 courbes par valeur mesurée ce qui correspond à 5 mesures de terreau de différente humidité. 

6) Dans la réalité, on ne peut pas négliger l'influence de Cscope et Rscope. Vous que nous avons Cpr en parallèle avec Cscope, ce que nous mesurons n'est donc pas Cpr, mais Cpr+Cscope. C'est pourquoi il faut soustraire la valeur de Cscope pour trouver notre vrai Cpr

Rpr en prenant compte de Cpr et Rpr : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Rpr_avec_Rscope.JPG?raw=true)

Et pour Cpr : 
![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/Cpr_avec_Cscope.JPG?raw=true)

On peut donc voir que la valeur de Rpr et de Cpr dépend de la fréquence. Nous avons tout d'abord choisi de travailler avec une fréquence de 1 KHz, ce qui nous donne les valeurs suivantes : 

Mesure 1 : Rpr = 1,2136 [MOhm] , Cpr = 82,2 [pF]
Mesure 2 : Rpr = 39,26 [KOhm] , Cpr = 3,63 [nF]
Mesure 3 : Rpr = 14,9 [KOhm] , Cpr = 8,83 [nF]
Mesure 4 : Rpr = 9,55 [KOhm] , Cpr = 13,87 [nF]
Mesure 5 : Rpr = 1,16 [KOhm] , Cpr = 3,63 [nF]
