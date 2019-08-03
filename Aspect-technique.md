## Installation

Pour obtenir cette application, il vous faut dans un premier temps:
* soit télécharger le projet en cliquant sur le lien suivant : [https://github.com/MadeInFck/projet8-oc-frontend](https://github.com/MadeInFck/projet8-oc-frontend)
* soit cloner la dernière version du projet via le lien donné précédemment ou avec la commande suivante dans votre terminal: <code>git clone https://github.com/MadeInFck/projet8-oc-frontend.git</code>.
<br>
Après avoir installé le projet dans le dossier de votre choix, positionnez vous dans ce répertoire et lancez la commande suivante : <code>npm install</code>. Les différents modules et dépendances nécessaires au bon fonctionnement du projet s'installeront.
<br>
Il vous suffit ensuite d'entrer le chemin vers le fichier <code>index.html</code> dans votre navigateur pour lancer l'application.

## Structure de l'application

L'arborescence suivant (non complète) présente les dossiers et fichiers importants du projet.

OpenClassrooms-Projet-8-To-do-List-Javascript<br>
|<br>
│ index.html<br>
│<br>
├─── js<br>
│       app.js<br>
│       controller.js<br>
│       helpers.js<br>
│       model.js<br>
│       store.js<br>
│       template.js<br>
│       view.js<br>
│<br>
├─── node_modules<br>
|       todomvc-common/base.css
|       todomvc-app-css/index.css
│<br>
└─── test<br>
        ControllerSpec.js<br>
        SpecRunner.html<br>

Tout d'abord, l'interface visuelle est gérée par 3 fichiers:
* index.html
* todomvc-common/base.css (dans le dossier node_modules)
* todomvc-app-css/index.css (dans le dossier node_modules)

Le dossier js est responsable quant à lui de la gestion de l'application et constitue le coeur de l'application. 

Le dossier node_modules contient les fichiers responsable du bon affichage de l'interface comme évoqué précédemment. Il contient également lee _framework_ de test Jasmine qui sera évoqué plus tard dans cette page.

Enfin, le dossier test contient les tests unitaires déployés par le biais de Jasmine.

## Fonctionnement technique dans le détail

Parler du fonctionnement technique de l'application revient à décrire globalement la structure du dossier <code>js</code>. Ce répertoire contient 7 fichiers:
* app.js
* helpers.js
* model.js
* view.js
* controller.js
* template.js
* store.js

Vous constatez donc que cette application est construite sur un _pattern_ MVC.

### app.js

###helpers.js
Ce n'est pas le fichier le plus important, mais il est primordiale d'aller le lire avant les autres si on souhaite comprendre pleinement certains bouts de code dans les autres fichiers. Au lieu de charger une dépendance très lourde comme jQuery afin d'effectuer quelques opérations très légères, nous avons créé des helpers.

qs : Nommé ainsi pour querySelector, récupère le premier élément html d'après un sélecteur à l'intérieur d'un autre élement (scope).
qsa : Nommé ainsi pour query SelectorAll, récupères tous les éléments html d'après un sélecteur à l'intérieur d'un autre élement (scope).
$on : Attache un addEventListener à un élément existant.
$delegate : Attache un gestionnaire d'évènements à un élément existant ou qui sera créé par la suite.
$parent : Permet de récupérer le parent d'un élément html.
forEach : Simplifie la gestion d'un forEach sur des éléments HTML.
app.js
C'est ici que l'application s'initialisera, avec sa base de données, son controller, etc... C'est également dans ce fichier qu'est géré la mise à jour de la view au chargement de la page ou à chaque changement d'url (grâce à la fonction $on qui a été définit dans le fichier helpers.js)

Todo : met en place la todo-list "todos-vaillajs" qui sera stockée dans le LocalStorage du navigateur. Elle crée une instance du model qui permettra d'intéragir avec les données (créer, lire, mettre à jour, efface). Le template html de base d'un todo est définit ici, et la view par défaut est attachée à ce template. (dans ce projet, la viewne contient pas de HTML, tout est dans le template.js) Le controller fait alors le lien entre le model et la view.
setView : gère le chargement de la view en fonction de l'url actuelle. Cette fonction est appelée au chargement de la page, mais également lorsque le hashtag de l'url change.

### store.js
Ce fichier va créer une nouvel objet qui sera la base de données et qui sera stockée dans le LocalStorage du navigateur. Nous allons décrire la fonction Store et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js.

Store : Créé une nouvelle base de données dans le LocalStorage du navigateur, si elle n'existe pas déjà.
Store.prototype.find : Permet de trouver un item dans la base à partir d'une requête.
Store.prototype.findAll : Récupère tous les items de la base.
Store.prototype.save : Enregistre un nouvel item, ou met à jour un item déjà existant.
Store.prototype.remove : Retirer un item de la base.
Store.prototype.drop : Efface toute la base.

### model.js
Ce fichier va initialiser le model et s'occupera de récupérer et de gérer les informations dans la base. Nous allons décrire la fonction Model et ses méthodes. À noter que ces méthodes ne sont appelées que dans le fichier model.js, ainsi que dans le fichier controller.js qui va se charger de faire le lien entre la gestion des données et l'affichage des données.

Model : Créé une nouvelle instance de model.
Model.prototype.create : Créé un nouveau model de todo.
Model.prototype.read : Recupère un ou plusieurs models de stockage existant.
Model.prototype.update : Met à jour un model.
Model.prototype.remove : Supprime un model du stockage.
Model.prototype.removeAll : Supprime tous les models du stockage.
Model.prototype.getCount : Compte le nombre de todos.

### template.js
Contrairement au modèle classique de MVC, le code HTML n'est pas géré dans la view mais dans le fichier template.js. Nous allons décrire la fonction Template et ses méthodes. À noter que ces méthodes ne sont appelées que dans les fichiers template.js et view.js.

Template : Fourni un template par défaut.
Template.prototype.show : Récupère le template par défaut et y injecte les informations du todo.
Template.prototype.itemCounter : Gère l'affichage du nombre de todos.
Template.prototype.clearCompletedButton : Gère l'affichage du bouton "Clear completed".

### view.js
Ce fichier va se concentrer sur l'affichage. Les fonctions vont se charger de prendre les données qu'on lui donne (depuis model.js via controller.js) et de les afficher en se servant du template qu'on aura défini dans template.js.

Bien qu'il n'y ai pas de code HTML (comme dit précédemment, cette partie est dans le fichier template.js), c'est pourtant bien le code HTML de la page qui sera modifiée à travers les fonctions de ce fichier.

Il y a deux methods principales liée à la fonction View : bind et render. Toutes les autres sont utilisées par ces deux methods. Nous allons tout détaillé, dans l'ordre d'écriture du code :

View : Définit le template à utiliser et prépare les éléments à cibler via les class CSS.
View.prototype._removeItem : Supprimer un todo.
View.prototype._clearCompletedButton : Affiche ou cache le bouton "Clear completed".
View.prototype._setFilter : "Active" visuellement le bouton de filtre sélectionné.
View.prototype._elementComplete : Raye ou déraye un todo.
View.prototype._editItem : Gère l'affichage lors de l'édition du titre d'un todo existante.
View.prototype._editItemDone : Remet un affichage normal au todo qui vient d'être modifié.
View.prototype.render : Va, selon les paramètres utilisés, lancé une des fonctions suivantes.
showEntries : affiche les todos.
removeItem : retire un todo.
updateElementCount : met à jour le nombre de todos.
clearCompletedButton : mets à jour le bouton Clear completed.
contentBlockVisibility : affiche ou masque le "footer" de la todo-list.
toggleAll : Check tous les éléments.
setFilter : Gère l'affichage des filtres.
clearNewTodo : Vide le champ texte principal de la todo-list.
elementComplete : Gère l'affichage d'un todo complété.
editItem : Gère l'affichage d'un todo en cours de modification.
editItemDone : Gère l'affichage d'un todo dont la modification vient d'être terminée.
View.prototype._itemId : Récupère l'ID d'un todo.
View.prototype._bindItemEditDone : Gère l'affichage lors de la perte de focus du todo en cours d'édition.
View.prototype._bindItemEditCancel : Gère l'affichage du todo dont la modification est annulée.
View.prototype.bind : Attache un gestionnaire d'évènement, avec des évènements javascript associées qui permettront d'effectuer le rendu.
controller.js
C'est dans ce fichier que les données de la base (Model) et l'affichage du site (View) seront mis en relation en fonction des actions de l'utilisateur. Quand une action sera effectuée, le controller fera en sorte que cela affecte à la fois les données et l'affichage.

Controller : Crée le lien entre le model et la view.
Controller.prototype.setView : Initialise la vue.
Controller.prototype.showAll : Affiche tous les todos.
Controller.prototype.showActive : Affiche les todos actifs.
Controller.prototype.showCompleted : Affiche les todos complétés.
Controller.prototype.addItem : Ajoute un todo.
Controller.prototype.editItem : Modifie le titre d'un todo.
Controller.prototype.editItemSave : Enregistrer un todo dont le titre a été modifié.
Controller.prototype.editItemCancel : Annule la modification du titre d'un todo.
Controller.prototype.removeItem : Supprime un todo.
Controller.prototype.removeCompletedItems : Supprime tous les todos complétés.
Controller.prototype.toggleComplete : Coche ou décoche un todo.
Controller.prototype.toggleAll : Coche ou décoche tous les todos.
Controller.prototype._updateCount : Met à jour le nombre de todos.
Controller.prototype._filter : Filtre les todos selon leur statut.
Controller.prototype._updateFilterState : Mets à jour le statut coché selon l'url.

## Tests unitaires
Le _framework utilisé est Jasmine et permet de mettre en oeuvre les tests créés pour cette application. Pour accéder aux résultats des tests, il suffit d'ouvrir le fichier <code>SpecRunner.html</code> dans votre navigateur, fichier situé dans le dossier test.

Les tests se trouvent dans le fichier <code>[ControllerSpec.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/test/ControllerSpec.js)</code> et vérifient la plupart des cas d'utilisation du site. Pour exemple :

Le chargement de l'affichage "All" quand on arrive sur le site.
Le chargement des todos filtrés, en fonction du hashtag présent dans l'url du site.
L'affichage du footer de la todo-list en fonction de la présence ou non de todos.
L'affichage du bouton "Clear completed" ou non.
L'activation ou désactivation des todos.
L'ajout ou la suppression de todos,
L'affichage du champ texte.
L'édition du titre d'un todo.