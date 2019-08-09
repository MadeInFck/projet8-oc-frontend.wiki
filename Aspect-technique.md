## Installation

Pour obtenir cette application, il convient dans un premier temps:
* soit de télécharger le projet en cliquant sur le lien suivant : [https://github.com/MadeInFck/projet8-oc-frontend](https://github.com/MadeInFck/projet8-oc-frontend)
* soit de cloner la dernière version du projet via le lien donné précédemment ou avec la commande suivante dans votre terminal: <code>git clone https://github.com/MadeInFck/projet8-oc-frontend.git</code>.
<br>
Après avoir installé le projet dans le dossier de votre choix, se positionner dans ce répertoire et lancer la commande suivante : <code>npm install</code>. Les différents modules et dépendances nécessaires au bon fonctionnement du projet s'installeront.
<br>
Il suffit ensuite d'entrer le chemin vers le fichier <code>index.html</code> dans un navigateur pour lancer l'application.

## Structure de l'application

L'arborescence suivante, non exhaustive, présente les dossiers et fichiers importants du projet.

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

Parler du fonctionnement technique de l'application revient à décrire globalement la structure du dossier <code>js</code>. Ce répertoire contient les 7 fichiers suivants :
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

* <code>qs</code> : nommé ainsi pour querySelector, récupère le premier élément html d'après un sélecteur à l'intérieur d'un autre élement (scope);
* <code>qsa</code> : nommé ainsi pour query SelectorAll, récupères tous les éléments html d'après un sélecteur à l'intérieur d'un autre élement (scope);
* <code>$on</code> : attacher un addEventListener à un élément existant;
* <code>$delegate</code> : attacher un gestionnaire d'évènements à un élément existant ou qui sera créé par la suite;
* <code>$parent</code> : permettre de récupérer le parent d'un élément html;
* <code>forEach</code> : simplifier la gestion d'un forEach sur des éléments HTML.

### [model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)
Ce fichier initialise le modèle et s'occupe de récupérer et de gérer les informations dans la base de données. Ces méthodes ne sont appelées que par les fichiers <code>[model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)</code> et <code>[controller.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/controller.js)</code>.

* <code>Model</code> : créer une nouvelle instance de <code>model</code>;
* <code>Model.prototype.create</code> : créer un nouveau model de tâche;
* <code>Model.prototype.read</code> : récupérer un ou plusieurs modèles du stockage existant;
* <code>Model.prototype.update</code> : mettre à jour <code>model</code>;
* <code>Model.prototype.remove</code> : supprimer un modèle du stockage;
* <code>Model.prototype.removeAll</code> : supprimer tous les modèles du stockage;
* <code>Model.prototype.getCount</code> : compter le nombre de tâches.

### [view.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/view.js)
Ce fichier est principalement en charge de l'affichage de l'application. Les fonctions sont responsables de prendre les données fournies et de les afficher en se servant du _template_ défini dans <code>[template.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/template.js)</code>.

Le code HTML de la page est modifié au travers des fonctions de ce fichier.

* <code>View</code> : définir le _template_ à utiliser et préparer les éléments à cibler au travers des classes CSS;
* <code>View.prototype._removeItem</code> : supprimer une tâche;
* <code>View.prototype._clearCompletedButton</code> : afficher ou cacher le bouton _Clear completed_;
* <code>View.prototype._setFilter</code> : activer visuellement le bouton du filtre sélectionné;
* <code>View.prototype._elementComplete</code> : rayer ou "dérayer" une tâche;
* <code>View.prototype._editItem</code> : gérer l'affichage lors de l'édition du titre d'une tâche existante;
* <code>View.prototype._editItemDone</code> : remettre un affichage normal à la tâche qui vient d'être modifiée;
* <code>View.prototype.render</code> : lancer l'une des fonctions suivantes;
* <code>showEntries</code> : afficher les tâches;
* <code>removeItem</code> : retirer une tâche;
* <code>updateElementCount</code> : mettre à jour le nombre de tâches;
* <code>clearCompletedButton</code> : mettre à jour le bouton _Clear completed_;
* <code>contentBlockVisibility</code> : afficher ou masquer le _footer_ de la liste de tâches;
* <code>toggleAll</code> : terminer ou activer toutes les tâches;
* <code>setFilter</code> : gérer l'affichrage des filtres;
* <code>clearNewTodo</code> : vide le champ texte principal de la liste de tâches;
* <code>elementComplete</code> : gére l'affichage d'une tâche terminée;
* <code>editItem</code> : gérer l'affichage d'une tâche en cours de modification;
* <code>editItemDone</code> : gérer l'affichage d'une tâche dont la modification vient d'être terminée;
* <code>View.prototype._itemId</code> : récupérer l'ID d'une tâche;
* <code>View.prototype._bindItemEditDone</code> : gérer l'affichage lors de la perte de focus d'une tâche en cours d'édition;
* <code>View.prototype._bindItemEditCancel</code> : gérer l'affichage de la tâche dont la modification est annulée;
* <code>View.prototype.bind</code> : attacher un gestionnaire d'évènement avec des évènements javascript associés qui permettront d'effectuer le rendu.

### [controller.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/js/controller.js)
C'est dans ce fichier que les données et l'affichage du site seront mis en relation en fonction des actions de l'utilisateur. Quand une action est effectuée, le _controller_ fait en sorte que cela affecte à la fois les données et l'affichage.

* <code>Controller</code> : créer le lien entre le model et la view;
* <code>Controller.prototype.setView</code> : initialiser la vue;
* <code>Controller.prototype.showAll</code> : afficher toutes les tâches;
* <code>Controller.prototype.showActive</code> : afficher les tâches actives uniquement;
* <code>Controller.prototype.showCompleted</code> : afficher les tâches terminées uniquement;
* <code>Controller.prototype.addItem</code> : ajouter une tâche;
* <code>Controller.prototype.editItem</code> : modifier le titre d'une tâche;
* <code>Controller.prototype.editItemSave</code> : enregistrer une tâche dont le titre a été modifié;
* <code>Controller.prototype.editItemCancel</code> : annuler la modification du titre d'une tâche;
* <code>Controller.prototype.removeItem</code> : supprimer une tâche;
* <code>Controller.prototype.removeCompletedItems</code> : supprimer tous les tâches terminées;
* <code>Controller.prototype.toggleComplete</code> : cocher ou décocher une tâche;
* <code>Controller.prototype.toggleAll</code> : cocher ou décocher tous les tâches;
* <code>Controller.prototype._updateCount</code> : mettre à jour le nombre de tâches;
* <code>Controller.prototype._filter</code> : filtrer les tâches selon leur statut;
* <code>Controller.prototype._updateFilterState</code> : mettre à jour le statut coché selon l'url.

### [store.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/store.js)
Ce fichier crée une nouvel objet qui sera la base de données. Cette base est stockée dans le _LocalStorage_ du navigateur. À noter que ces méthodes ne sont appelées que dans le fichier <code>[model.js](https://github.com/MadeInFck/projet8-oc-frontend/tree/master/js/model.js)</code>.

* <code>Store</code> : créer une nouvelle base de données dans le _LocalStorage_ du navigateur si elle n'existe pas déjà;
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
Le _framework_ utilisé est Jasmine et permet de mettre en oeuvre les tests créés pour cette application. Pour accéder aux résultats des tests, il suffit d'ouvrir le fichier <code>[SpecRunner.html](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/test/ControllerSpec.js)</code> dans votre navigateur, fichier situé dans le dossier test.

Les tests se trouvent dans le fichier <code>[ControllerSpec.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/test/ControllerSpec.js)</code> et vérifient la plupart des cas d'utilisation du site.
<br>
Pour exemple :
* le chargement de l'affichage "All" quand on arrive sur le site.
* le chargement des todos filtrés, en fonction du hashtag présent dans l'url du site.
* l'affichage du footer de la todo-list en fonction de la présence ou non de todos.
* l'affichage du bouton "Clear completed" ou non.
* l'activation ou désactivation des todos.
* l'ajout ou la suppression de todos,
* l'affichage du champ texte.
* l'édition du titre d'un todo.