**# Documentation Des Web Components**

Les Web Components, font le buzz parmi les développeurs web, dont certains estiment qu’ils vont bouleverser la façon de développer les applications web. L’idée est de permettre aux développeurs d’applications web d’enrichir le HTML avec des éléments personnalisés, programmables, réutilisables, en s’appuyant sur des technologies standardisées. Il ne fonctionne que sous les versions les plus récentes de Chrome.
Les web components s’appuient sur les quatre technologies suivantes :
* 	Les Custom Elements ;
* 	Les Imports HTML ;
* 	Les Templates ;
* 	Le Shadow DOM.

**# 1.	Comment développer un nouveau web component**

La première chose indispensable pour créer une page avec des components, ce sont les custom elements. Il est en effet possible de créer sa propre balise HTML avec un peu de JavaScript.
On peut donner le nom qu’on veut à un custom élément, tant qu’il contient un « - » pour le distinguer des balises de base, et qu’il ne fait pas partie des noms réservés.
La méthode **registerElement** prend comme deuxième paramètre (optionnel) un objet décrivant le prototype de l’élément, qui va contenir des propriétés, des fonctions, et l’implémentation des callbacks suivants :

* 	**createdCallback**, appelé après que l’élément ait été créé et sa définition enregistrée ;
* 	**attachedCallback**, appelé après insertion de l’élément dans le DOM ;
* 	**detachedCallback**, appelé après que l’élément ait été retiré du DOM ;
* 	**attributeChangedCallback**, appelé lors du changement d’un attribut.
* 	**connectedCallback** est appelé lorsque l'élément personnalisé est connecté pour la première fois au DOM du document

**# Exemple de composant newsletter :** 
![](https://res.cloudinary.com/yanfomaweb/image/upload/v1542872029/webFacile/Exemple-de-composant-newsletter.png)
L'élément est appelé news-letter, son objet de classe est newsletter


# 2.	Comment utiliser un web component

Pour une page personnalisée,on a pas besoin d’écrire tout le code html dans le JS. Le cas échéant est d’utiliser un Template, puis importer le component écrit en js dans notre html comme suit <script src="newsletter.js"></script>
## Exemple :
![](https://res.cloudinary.com/yanfomaweb/image/upload/v1542872017/webFacile/Comment-utiliser-un-web-component.png)
 
3.	Comment intégrer un component web 