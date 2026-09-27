**Notez que les commit précédents ne sont pas présent dans le devblog car il a été ajouté tard dans la création du projet. Cependant ils seront ajoutés par la suite**

## DevBlog 01 
### Système de lampe.
Batterie : 
Lors ce que la batterie descend sous un certain pourcentage, la lampe se mettra à clignoter aléatoirement pour indiquer au joueur qu'il faut recharger la lampe.
Si la batterie a un niveau de batterie trop bas elle finira par s'éteindre avec une énergie de lumière qui baisse exponentiellement avant de vous laisser à la merci des horreurs qui se cachent dans le noir. Bonne chance :) 

**Explication du choix :**
Au début j'ai pensé à un système de gestion de batterie classique, une barre sur un HUD, quand elle se vide le joueur n'a plus de batterie.
Problème, la barre sur l'HUD du joueur casse l'immersion, et retire la tension de ne pas savoir combien de batterie on a. Avec le système que j'ai implémenté, le joueur ne sait jamais combien de batterie il a, doit-il recharger sa batterie maintenant car ça fait un moment qu'elle clignote? Doit-il économiser les piles qu'il a trouvé car elles se font rare? Et si la lampe tombait en panne au mauvais moment? Sont les question que le joueur va se poser désormais. 

**Implémentation technique :**
Pour faire clignoter la lampe j'ai ajouté une variable qui contient un nombre aléatoire entre 1 et n valeur, si la variable est égal à 1 lors de sa mise à jour, elle déclenchera un clignotement de la lampe torche qui se fait avec une variation d'énergie de sa source de lumière entre n valeur et sa valeur actuelle.
Pour faire baisser sa luminosité, la source de lumière va se basé sur un ratio qui fait batterie actuelle / 3 pour une extinction douce de la lampe.
Via une fonction process qui tourne une fois par frame (image) ses fonctions vont s’exécuter en fonction de la batterie actuelle. 

### Trapdoor.
La trapdoor permet au joueur de passer d'un niveau x à un niveau y lors de l'interaction. Je pense que c'est assez clair.