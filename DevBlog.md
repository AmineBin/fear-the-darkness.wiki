Désormais la lampe torche a un système de batterie. 
Lors ce que la batterie descend sous un certain pourcentage, la lampe se mettra à clignoter aléatoirement pour indiquer au joueur qu'il faut recharger la lampe.
Si la batterie a un niveau de batterie trop bas elle finira par s'éteindre avec une énergie de lumière qui baisse exponentiellement avant de vous laisser à la merci des horreurs qui se cachent dans le noir. Bonne chance :) 

Implémentation technique : 
Pour faire clignoter la lampe j'ai ajouté une variable qui contient un nombre aléatoire entre 1 et n valeur, si la variable est égal à 1 lors de sa mise à jour, elle déclanchera un clignotement de la lampe torche qui se fait avec une variation d'énergie de sa source de lumière entre n valeur et sa valeur actuelle.
Pour faire baisser sa luminosité, la source de lumière va se basé sur un ratio qui battery actuelle / 3 pour une extinction douce de la lampe.
Via une fonction process qui tourne une fois par frame (iamge) ses fonctions vont s'executer en fonction de la batterie actuelle. 
