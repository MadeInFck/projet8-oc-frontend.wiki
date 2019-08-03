## Les _bugs_

#### 1. Erreur de syntaxe
Dans le fichier <code>[controller.js](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/js/controller.js)</code>, la fonction <code>addItem</code> a été [incorrectement orthographiée](https://github.com/MadeInFck/projet8-oc-frontend/commit/029d57f94c5e414face627ab81ab0f465e4accd0#diff-ceb739c986db75454cd0d5c8f22f2928).

#### 2. Conflit potentiel entre deux IDs
Une nouvelle tâche, quand elle est créée, se voit attribuer un ID. Il convient donc de vérifier, avant de l'attribuer, que cet ID n'a pas déjà été utilisé pour d'autres tâches. Quoique probablement très faible,Le code tel que livré initialement autorisait plusieurs tâches à partager le même ID. [La modification apportée](https://github.com/MadeInFck/projet8-oc-frontend/commit/ad9ec31b49614e7c2605daed33fa833bf2b97d62) permet d'éviter cet écueil.

#### 3. Cocher ou décocher toutes les tâches en cliquant sur le chevron du champ de saisie
Le projet livré initialement ne permet pas d'utiliser la fonctionnalité d'activation ou de complétude de toutes les tâches par un clic sur le chevron bas situé à gauche de la zone de saisie. [La modification apportée](https://github.com/MadeInFck/projet8-oc-frontend/commit/59b3999dcc7799d3ec81329724d8f5b4bbce794b) porte sur l'attribution de l'<code>id</code> opportun dans le fichier <code>[index.html](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/index.html)</code>.

#### 4. Ajout d'un favicon 
Une erreur 404 est systématiquement générée au chargement de l'application du fait de l'absence de <code>favicon</code>. [L'ajout de la commande adéquate](https://github.com/MadeInFck/projet8-oc-frontend/commit/070c45465512b8ad957b80cafbfe5608ae646933) dans le fichier <code>[index.html](https://github.com/MadeInFck/projet8-oc-frontend/blob/master/index.html)</code> permet de ne plus avoir cette erreur.

## Les modifications proposées

#### Les boucles <code>for</code>
[Le remplacement d'une double boucle <code>for</code>](https://github.com/MadeInFck/projet8-oc-frontend/commit/287a7dbff0170dacdc5f9b744a7f77b3a0e931aa) par une simple boucle permet de fluidifier le code.
<br>
D'une manière générale à travers tout le code, les boucles <code>for</code> implémentent une double déclaration de variable. Cela peut s'avérer plus économe pour les anciens navigateurs. A cet effet, aucune modification n'a été faite. Pour autant, les nouveaux navigateurs mettent en cache la valeur de seuil et ne sont pas impactés par cette moindre performance.<br>
<code>
for (var i = 0, len = todos.length; i < len; i++) {}
</code> 
#### Simplification par la fonction <code>trim</code>
[Remplacement d'un morceau de code](https://github.com/MadeInFck/projet8-oc-frontend/commit/94002b8bdac63961610cd82fd3066ed54596c692) par une fonction plus directe: <code>trim()</code>.
#### Suppression de <code>console.log</code>
[Suppression d'un morceau de code](https://github.com/MadeInFck/projet8-oc-frontend/commit/2d0bad43873354660ce32855de7d84b0c07238e7) inutile qui n'avait d'autre vocation que d'afficher une ligne via un console.log.
#### Le fichier <code>learn.json</code>
Fichier manquant dans le _package_ de l'application, une version a été retrouvée en ligne. Or celui-ci grève le temps de chargement alors qu'il s'avère inutile. Il a ainsi été tout simplement vidé. Ainsi, l'erreur spécifiant l'absence de ce fichier ne remonte plus. Une autre solution aurait consisté à tout simplement retirer la ligne <code>248 getFile('learn.json', Learn);</code> du fichier <code>node_modules/todomvc-common/base.js</code>.