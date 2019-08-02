Cette application permet de gérer une liste de tâches, communément appelée __todo-list. Il n'est pas nécessaire de créer un compte. Le simple fait d'utiliser le même navigateur permet de suivre cette liste. Cela constitue également une contrainte dans la mesure où elle ne peut être consultée ou modifiée à distance.

L'application permet de créer des tâches, les modifier, les supprimer, les clôturer, les réactiver et les filtrer selon leur statut (terminé ou active).

Les sections qui suivent décrivent le fonctionnement de chaque fonctionnalité. 

## La page d'accueil

L'application se base sur une page unique dans laquelle une fenêtre blanche vous invite à entrer votre première tâche à accomplir. En dessous, quelques instructions vous guide pour notamment modifier le nom d'une tâche en double cliquant dessus.
<br>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/Page%20d'accueil.png" width="350" height="200">
<br>
Après avoir entré plusieurs tâches, voilà à quoi ressemblera votre page.
<br>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/modification-tâche.png" width="350" height="200">
<br>
Vous aurez alors accès à:<br>
* un compteur du nombre de tâche non terminées;
* 3 filtres pour afficher vos tâches selon 3 critères : toutes, celles non terminées et celles terminées;
<br>

## Terminer vos tâches, les rendre active ou les supprimer.

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/tâche-terminee-supprimer.png" width="350" height="200">
<br>
Pour tagger une tâche comme terminée, il vous faut cliquer sur le cercle qui se situe à gauche de la tâche concernée. Un _check_ vert apparaîtra alors au milieu de ce cercle et la tâche se trouvera grisée et rayée pour symboliser cette complétude.
<br>
Pour supprimer une tâche, il vous suffit de survoler la tâche concernée avec le pointeur de votre souris. Une croix rouge apparaîtra alors à l'extrémité droite. Un simple clic sur cette croix permet de supprimer cette tâche. 

## Les filtres

### Filtre _All_

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/tâches-ajoutées.png" width="350" height="200">
<br>
Par défaut, le filtre sélectionné est _All_.
Vous visualiserez donc toutes les tâches que vous aurez insérées, qu'elles soient actives ou terminées.

### Filtre _Active_

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/tâches-actives.png" width="350" height="200">
<br>
En cliquant sur le filtre _Active_, vous pourrez visualiser uniquement les tâches qu'il vous reste à accomplir.

### Filtre _Completed_

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/tâches-completed.png" width="350" height="200">
<br>
En cliquant sur le filtre _Completed_, vous ne visualiserez que les tâches que vous avez taggées comme terminées.

## Activer ou terminer toutes les tâches

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/tâches-toutes-terminées.png" width="350" height="200">
<br>
Si vous souhaitez tagger toutes vos tâches comme terminées ou revenir en les rendant à nouveau active, il vous suffit de cliquer sur le chevron orienté vers le bas situé en haut de la fenêtre, à gauche de l'espace où vous avez déjà entré vos tâches. Le premier clic les taggera comme terminées, le second comme toutes actives.

## Supprimer toutes les tâches terminées

<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/clear-completed.png" width="350" height="200">
<br>
Enfin, vous pouvez également effacer les tâches que vous avez déjà étagées comme terminées en cliquant en bas à droite de la fenêtre sur _Clear completed_ (ici souligné sur l'image). Ce filtre n'apparaît que si l'une de vos tâches a été taguée comme terminée.