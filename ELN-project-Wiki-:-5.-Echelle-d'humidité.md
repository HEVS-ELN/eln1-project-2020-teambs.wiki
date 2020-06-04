Dans cette partie, nous nous intéressons à produire une valeur qui exprime quelle est l'humidité du terreau. C'est cette valeur qui sera lue sur le téléphone de l'utilisateur. 

Tout d'abord, nous faisons le calcul le calcul suivant grace à notre microprocesseur : 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/index1.JPG?raw=true)

En calculant plusieurs de ses ratios (avec des humidités différentes), on peut trouver une fonction qui peut calculer l'index d'humidité. Nous avons utilisé Excel pour ceci et nous avons trouvé la fonction suivante: 

![](https://github.com/HEVS-ELN/eln1-project-2020-teambs/blob/master/index2.JPG?raw=true)

On en sort la formule simplifiée : 

Humidité=0.66*x^2-0.01*x-0.09, avec x étant la valeur du ratio initialement calculé.