## Installation

Pour obtenir cette application, il convient dans un premier temps:
* soit de télécharger le projet en cliquant sur le lien suivant : [https://github.com/MadeInFck/projet8-oc-frontend](https://github.com/MadeInFck/projet8-oc-frontend)
* soit de cloner la dernière version du projet via le lien donné précédemment ou avec la commande suivante dans votre terminal: <code>git clone https://github.com/MadeInFck/projet8-oc-frontend.git</code>.
<br>
Après avoir installé le projet dans le dossier de votre choix, se positionner dans ce répertoire et lancer la commande suivante : <code>npm install</code>. Les différents modules et dépendances nécessaires au bon fonctionnement du projet s'installeront.
<br>
Il suffit ensuite d'entrer le chemin vers le fichier <code>index.html</code> dans un navigateur pour lancer l'application.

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
* [index.html](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/index.html)
* todomvc-common/base.css (dans le dossier node_modules après avoir exécuté <code>nom install</code>)
* todomvc-app-css/index.css (dans le dossier node_modules après avoir exécuté <code>nom install</code>)

Le dossier js est responsable quant à lui de la gestion de l'application et constitue le coeur de l'application. 

Le dossier node_modules contient les fichiers responsables du bon affichage de l'interface comme évoqué précédemment. Il contient également le _framework_ de test Jasmine qui sera évoqué plus tard dans cette page.

Enfin, le dossier test contient les tests unitaires déployés par le biais de Jasmine.

## Fonctionnement technique dans le détail

Parler du fonctionnement technique de l'application revient à décrire globalement la structure du dossier <code>js</code>. Ce répertoire contient 7 fichiers:
* app.js
* helpers.js
* model.js
* view.js
* controller.js
* store.js
* template.js

Cette application est construite sur la base d'un _pattern_ MVC.

### [app.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/app.js)
L'initialisation de l'application se fait dans ce fichier par la création d'une _Todo-list_ avec sa base de données, ses modèles, ses vues, son controller. C'est également dans ce fichier qu'est gérée la mise à jour de la view au chargement de la page ou à chaque changement d'url (grâce à la fonction <code>$on</code> qui a été défini dans le fichier <code>[helpers.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/helpers.js)</code>.

L'instance créée via <code>var todo = new Todo('todos-vanillajs')</code> met en place cette _Todo-list_ qui sera stockée dans le _LocalStorage_ du navigateur.
A noter que la <code>view</code> associée ne contient pas de <code>html</code> puisque tout est défini dans le fichier <code>[template.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/template.js).

La fonction <code>setView</code> gère, quant à elle, le chargement de la view en fonction de l'url actuelle. Cette fonction est appelée au chargement de la page, mais également lorsque le hashtag de l'url change.

### [helpers.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/helpers.js)
Loin d'être le fichier le plus important, ce fichier permet néanmoins l'implémentation de quelques fonctions utilitaires simples et communément utilisés dans l'ensemble des fichiers JS. Ce procédé permet ainsi d'éviter le chargement d'un _framework_ tel que _Jquery_, ce qui alourdirait considérablement le poids de l'application pour l'utilisation de quelques fonctionnalités. 

* <code>qs</code> : nommé ainsi pour querySelector, récupère le premier élément html d'après un sélecteur à l'intérieur d'un autre élement (scope).
* <code>qsa</code> : nommé ainsi pour query SelectorAll, récupères tous les éléments html d'après un sélecteur à l'intérieur d'un autre élement (scope).
* <code>$on</code> : attacher un addEventListener à un élément existant.
* <code>$delegate</code> : attacher un gestionnaire d'évènements à un élément existant ou qui sera créé par la suite.
* <code>$parent</code> : permettre de récupérer le parent d'un élément html.
* <code>forEach</code> : simplifier la gestion d'un forEach sur des éléments HTML.

### [model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)
Ce fichier initialise le modèle et s'occupe de récupérer et de gérer les informations dans la base de données. Ces méthodes ne sont appelées que par les fichiers <code>[model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)</code> et <code>[controller.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/controller.js)</code>.

* <code>Model</code> : créer une nouvelle instance de <code>model</code>.
* <code>Model.prototype.create</code> : créer un nouveau model de tâche.
* <code>Model.prototype.read</code> : récupérer un ou plusieurs modèles du stockage existant.
* <code>Model.prototype.update</code> : mettre à jour <code>model</code>.
* <code>Model.prototype.remove</code> : supprimer un modèle du stockage.
* <code>Model.prototype.removeAll</code> : supprimer tous les modèles du stockage.
* <code>Model.prototype.getCount</code> : compter le nombre de tâches.

### [view.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/view.js)
Ce fichier va se concentrer sur l'affichage. Les fonctions vont se charger de prendre les données qu'on lui donne (depuis model.js via controller.js) et de les afficher en se servant du template qu'on aura défini dans template.js.

Bien qu'il n'y ai pas de code HTML (comme dit précédemment, cette partie est dans le fichier template.js), c'est pourtant bien le code HTML de la page qui sera modifiée à travers les fonctions de ce fichier.

Il y a deux methods principales liée à la fonction View : bind et render. Toutes les autres sont utilisées par ces deux methods. Nous allons tout détaillé, dans l'ordre d'écriture du code :

* <code>View</code> : Définit le template à utiliser et prépare les éléments à cibler via les class CSS.
* <code>View.prototype._removeItem</code> : Supprimer un todo.
* <code>View.prototype._clearCompletedButton</code> : Affiche ou cache le bouton "Clear completed".
* <code>View.prototype._setFilter</code> : "Active" visuellement le bouton de filtre sélectionné.
* <code>View.prototype._elementComplete</code> : Raye ou déraye un todo.
* <code>View.prototype._editItem</code> : Gère l'affichage lors de l'édition du titre d'un todo existante.
* <code>View.prototype._editItemDone</code> : Remet un affichage normal au todo qui vient d'être modifié.
* <code>View.prototype.render</code> : Va, selon les paramètres utilisés, lancé une des fonctions suivantes.
* <code>showEntries</code> : affiche les todos.
* <code>removeItem</code> : retire un todo.
* <code>updateElementCount</code> : met à jour le nombre de todos.
* <code>clearCompletedButton</code> : mets à jour le bouton Clear completed.
* <code>contentBlockVisibility</code> : affiche ou masque le "footer" de la todo-list.
* <code>toggleAll</code> : Check tous les éléments.
* <code>setFilter</code> : Gère l'affichage des filtres.
* <code>clearNewTodo</code> : Vide le champ texte principal de la todo-list.
* <code>elementComplete</code> : Gère l'affichage d'un todo complété.
* <code>editItem</code> : Gère l'affichage d'un todo en cours de modification.
* <code>editItemDone</code> : Gère l'affichage d'un todo dont la modification vient d'être terminée.
* <code>View.prototype._itemId</code> : Récupère l'ID d'un todo.
* <code>View.prototype._bindItemEditDone</code> : Gère l'affichage lors de la perte de focus du todo en cours d'édition.
* <code>View.prototype._bindItemEditCancel</code> : Gère l'affichage du todo dont la modification est annulée.
* <code>View.prototype.bind</code> : Attache un gestionnaire d'évènement, avec des évènements javascript associées qui permettront d'effectuer le rendu.

### [controller.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/js/controller.js)
C'est dans ce fichier que les données de la base (Model) et l'affichage du site (View) seront mis en relation en fonction des actions de l'utilisateur. Quand une action sera effectuée, le controller fera en sorte que cela affecte à la fois les données et l'affichage.

* <code>Controller</code> : Créer le lien entre le model et la view.
* <code>Controller.prototype.setView</code> : Initialiser la vue.
* <code>Controller.prototype.showAll</code> : Afficher toutes les tâches.
* <code>Controller.prototype.showActive</code> : Afficherr les tâches actives.
* <code>Controller.prototype.showCompleted</code> : Afficher les tâches terminées.
* <code>Controller.prototype.addItem</code> : Ajouter une tâche.
* <code>Controller.prototype.editItem</code> : Modifier le titre d'une tâche.
* <code>Controller.prototype.editItemSave</code> : Enregistrer une tâche dont le titre a été modifié.
* <code>Controller.prototype.editItemCancel</code> : Annuler la modification du titre d'une tâche.
* <code>Controller.prototype.removeItem</code> : Supprimer une tâche.
* <code>Controller.prototype.removeCompletedItems</code> : Supprimer tous les tâches terminées.
* <code>Controller.prototype.toggleComplete</code> : Cocher ou décocher une tâche.
* <code>Controller.prototype.toggleAll</code> : Cocher ou décocher tous les tâches.
* <code>Controller.prototype._updateCount</code> : Mettre à jour le nombre de tâches.
* <code>Controller.prototype._filter</code> : Filtrer les tâches selon leur statut.
* <code>Controller.prototype._updateFilterState</code> : Mettre à jour le statut coché selon l'url.

### [store.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/store.js)
Ce fichier crée une nouvel objet qui sera la base de données et qui sera stockée dans le LocalStorage du navigateur. À noter que ces méthodes ne sont appelées que dans le fichier <code>[model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)</code>.

* <code>Store</code> : créer une nouvelle base de données dans le LocalStorage du navigateur si elle n'existe pas déjà;
* <code>Store.prototype.find</code> : permettre de trouver un item dans la base à partir d'une requête;
* <code>Store.prototype.findAll</code> : récupérer tous les items de la base;
* <code>Store.prototype.save</code> : enregistrer un nouvel item ou mettre à jour un item déjà existant;
* <code>Store.prototype.remove</code> : retirer un item de la base;
* <code>Store.prototype.drop</code> : effacer toute la base.

### [template.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/template.js)
Contrairement au modèle classique de MVC, le code HTML n'est pas géré dans la view mais dans le fichier <code>[template.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/template.js)</code>. À noter que ces méthodes ne sont appelées que dans les fichiers template.js et view.js.

* <code>Template</code> : fournir un template par défaut;
* <code>Template.prototype.show</code> : récupérer le template par défaut et y injecter les informations de la tâche;
* <code>Template.prototype.itemCounter</code> : gérer l'affichage du nombre de tâches;
* <code>Template.prototype.clearCompletedButton</code> : gérer l'affichage du bouton <code>Clear completed</code>.


## Tests unitaires
Le _framework utilisé est Jasmine et permet de mettre en oeuvre les tests créés pour cette application. Pour accéder aux résultats des tests, il suffit d'ouvrir le fichier <code>[SpecRunner.html](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/test/ControllerSpec.js)</code> dans votre navigateur, fichier situé dans le dossier test.

Les tests se trouvent dans le fichier <code>[ControllerSpec.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/test/ControllerSpec.js)</code> et vérifient la plupart des cas d'utilisation du site. Pour exemple :

Le chargement de l'affichage "All" quand on arrive sur le site.
Le chargement des todos filtrés, en fonction du hashtag présent dans l'url du site.
L'affichage du footer de la todo-list en fonction de la présence ou non de todos.
L'affichage du bouton "Clear completed" ou non.
L'activation ou désactivation des todos.
L'ajout ou la suppression de todos,
L'affichage du champ texte.
L'édition du titre d'un todo.