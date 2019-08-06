## Comparaison avec l'application TodoListMe:

Plusieurs outils en lignes ou extensions de navigateur permettent d'auditer la performance d'une application. A titre d'exemple GTMetrix et Lighthouse ont été utilisés dans notre cas.

### * Résumé du compte-rendu fourni par GTMetrix:
#### Notre application
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/gtmetrix_todolistapp.png"/>

#### L'application concurrente
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/gtmetrix_todolistme.png"/>

### * Résumé du compte-rendu fourni par LightHouse:
#### Notre application
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/perfo_todolistapp.png"/>

#### L'application concurrente
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/perfo_todolistme.png"/>

### * Première analyse
* La performance globale de notre application est de loin supérieure à l'application concurrente. Cela est essentiellement dû au poids de l'applicatif et au temps de chargement. Une analyse plus détaillée sera réalisée infra notamment sur l'utilisation des _framework_, des images et le nombre de requêtes faites par chaque application.
* Les performances en termes d'accessibilité et de référencement sont assez similaire. Un effort va s'imposer dans ces deux domaines pour rendre notre application plus attractive.
* En termes de bonnes pratiques, notre application obtient un score satisfaisant mais qui laisse la place à quelques voies d'amélioration.


### * Plus dans le détail
#### Poids et contenu de l'applicatif:
Notre application reste très légère (33Ko) une fois comparée avec l'application concurrente (1.2Mo).
Ce constat est d'ailleurs aggravé par le chargement des images publicitaires pour l'application concurrente.
<br>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/poids_par_type.png"/>
Ceci a donc une conséquence directe sur le temps de chargement de chacune de ces applications.

##### Ce contraste est parfaitement illustré par la _timeline_ proposée par _LightHouse_:
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/timeline_todolistapp.png"/>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/timeline_todolistme.png"/>

Plusieurs points importants ressortent pour éviter ces écueils si nous devions _scaler_ notre application:
* L'utilisation d'un framework
L'utilisation ici de Jquery pour une application aux fonctionnalités relativement simples alourdit trop significativement le poids de l'application concurrente. Le recours à des fonctions utilitaires dans notre application est donc un choix judicieux.

* Le nombre de requêtes doit être maîtrisé et raisonnable
<figure>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/load_todolistapp.png"  width="100%"/>
<figcaption>Notre application</figcaption>
</figure>
<br>
<br>
<figure>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/load_todolistme_img.png" width="100%"/>
<figcaption>Requêtes en images de l'application concurrente</figcaption>
</figure>

<br>
<br>
Le nombre de requêtes, essentiellement en fichiers JS et images pour l'application concurrente grève directement la performance de cette dernière.Notre application, quant à elle, ne fait appel à aucune image. Si cela devait évoluer, il faudra apporter une attention toute particulière au format des images et à leur compression pour maîtriser le poids apporté par des requêtes supplémentaires.<br>

* Le chargement de scripts externes
<figure>
<img src="https://github.com/MadeInFck/projet8-oc-frontend/blob/master/images/load_todolistme_scripts_ads_jquery_fb_twt.png"/>
<figcaption>Scripts externes de l'application concurrente</figcaption>
</figure>
<br>
<br>
L'aspect publicitaire, s'il est important à l'aune du business model de l'application, alourdit significativement le temps de chargement de l'application. Un chargement asynchrone afin de ne pas bloquer l'affichage des éléments fonctionnels de l'application devra être systématiquement recherché.

#### Accessibilité:
Rien n'a été mis en place à cet effet dans aucune des 2 applications. Le manque de contraste de couleurs ou le non respect de règles de base ne permettent pas à une personne mal-voyante de pouvoir utiliser ces outils.

#### Bonnes pratiques:


#### Référencement:

