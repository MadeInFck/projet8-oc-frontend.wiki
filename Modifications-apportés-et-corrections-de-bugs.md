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

#### * Les boucles <code>for</code>
#### * Simplification par la fonction <code>trim</code>
#### * Suppression de <code>findIndex</code>
#### * Suppression de <code>console.log</code>
#### * Le fichier <code>learn.json</code>