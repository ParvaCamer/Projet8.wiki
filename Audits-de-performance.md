# 1/ BENCHMARK

Tout d'abord, une présentation de l'aspect de l'application TodoListMe :

![site page](https://user-images.githubusercontent.com/64281030/153932440-f71d54ab-0c9f-4b7c-863c-ce87b133e08c.png)

Puis son aspect en version Responsive :

![page site responsive](https://user-images.githubusercontent.com/64281030/153933196-22bd43cc-5b36-45f3-83b9-3d355bb2ba72.png)

Ensuite, il faut que nous mettions en avant les points forts et les points faibles de l'application.

Point fort : 
  * Fonctionnalités de l'application

Points faibles :
  * Application surchargée
  * Choix des couleurs / mise en page
  * Responsive du site

#  2/ Utilisation du "Réseau" dans la console du navigateur Google Chrome 

![Réseau](https://user-images.githubusercontent.com/64281030/153939157-c18c35a3-58e0-42bd-8527-9ab61f34f1bb.png)

Nous pouvons voir que l'application met au total 8 secondes à s'afficher entièrement.
Les images ainsi que les catégories sur le côté droit de la liste mettent plus de temps à s'afficher. Il faudrait faire des améliorations là-dessus.

# 3/ Utilisation de "Lighthouse" dans la console du navigateur Google Chrome

Lighthouse nous donne plusieurs informations concernant l'application : 

![allStats](https://user-images.githubusercontent.com/64281030/154806510-8ef4fc68-005f-49a6-8644-108e26068f4d.png)

Divisées donc en plusieurs catégories :
 * les Performances
 * l'Accessibilité
 * les Bonnes Pratiques
 * le SEO ( "Search Engine Optimization" ou "Optimisation pour les moteurs de recherche" en français )
 * PWA ( l'application en elle-même )
 * les Publicités

Ces différentes catégories sont évaluées sur un total de 100 :
 * 0-49 est en rouge (faible)
 * 50-89 est en orange (correct)
 * 90-100 (performant / optimisé)

A/ Performances

![statistiques](https://user-images.githubusercontent.com/64281030/154807037-756e737b-31df-487a-8858-140afd721e15.png)

Nous avons une note de 64 pour les performances. Nous allons voir les points à améliorer.

![erreurs](https://user-images.githubusercontent.com/64281030/154807472-1570c10c-52e3-4488-a118-209ea883ce25.png)

Comment augmenter la rapidité :
 * changer le format des images
 * supprimer les ressources qui bloquent le rendue.

![audits réussis](https://user-images.githubusercontent.com/64281030/154807544-5cf91360-c2fe-4d95-bb10-8c2bdf0b8143.png)

B/ Accessibilité

![score](https://user-images.githubusercontent.com/64281030/154810807-627c66c6-d06c-4bc9-bd95-0d35422652f0.png)

Ici nous avons 61 points pour l'accessibilité, ce qui est moins bien qu'avant.

![erreurs](https://user-images.githubusercontent.com/64281030/154810833-26b6676b-12bb-4cf9-b782-ec34273e8d7f.png)

Axes d'amélioration :
 * modifier le ratio de contraste entre le premier plan et l'arrière plan
 * ajouter un titre aux éléments <frame> ou <iframe> qui n'en ont pas
 * ajouter un attribut [alt] aux images n'en ayant pas
 * ajouter un attribut [lang] à l'élément <html>

![audits réussis](https://user-images.githubusercontent.com/64281030/154810841-2c252530-fe06-452d-ba7a-8d93592957b8.png)

Nous avons plusieurs points positifs :
 * les attributs [id] sont uniques
 * la page a une bonne structure

C/ Bonnes Pratiques

![score - erreurs](https://user-images.githubusercontent.com/64281030/154811111-2adb6740-e4ce-4627-b41c-18c61323bf3e.png)

Nous avons là la moins bonne note de toutes les catégories, une note qui est de 60/100.

Pour obtenir une meilleure note, on pourrait donc : 
 * utiliser un HTTPS
 * sécuriser les librairies JavaScript (4 vulnérabilités détectées)
 * méliorer la résolution des images
 * régler les erreurs dans la console

![audits réussis](https://user-images.githubusercontent.com/64281030/154811345-3b2e2663-40fd-42b2-a14b-b159b2731981.png)

Nous avons plusieurs points positifs :
 * les images sont affichées au bon format
 * la page n'utilise pas d'API obsolètes

D/ SEO

![score - erreurs](https://user-images.githubusercontent.com/64281030/154811986-8c294df1-e1c7-431f-9c01-7d1e045d9771.png)

La catégorie SEO obtient la note de 70.

Les points à améliorer sont :
 * ajouter un attribut [alt] aux images n'en ayant pas

![audits réussis](https://user-images.githubusercontent.com/64281030/154839462-a890b753-ad56-4481-af26-8634acccecc3.png)

Les points forts sont :
 * le document contient un élément titre 
 * les liens contiennent un texte descriptif
 * l'indexation de la page n'est pas bloquée

E/ Progressive Web App

![titre](https://user-images.githubusercontent.com/64281030/154840246-98976696-10b4-427b-8532-edd462e605d7.png)

![erreurs](https://user-images.githubusercontent.com/64281030/154840258-3a19986e-a8c7-4fa1-ae5b-9dcaedff7cec.png)

L'erreur ici :
 * problème de la sécurité (l'url n'utilise pas de HTTPS mais un HTTP classique, comme dit plus haut)

F/ Publisher ADS

![score - erreurs](https://user-images.githubusercontent.com/64281030/154840498-cf1a1f17-5f80-484b-8288-ab1d33647bfe.png)

Nous obtenons une note de 96/100, une très bonne note pour cette catégorie.

![audits réussis](https://user-images.githubusercontent.com/64281030/154840535-ade003d5-c253-4f3d-8faa-a4e32eac72b2.png)

Rien à redire sur les audits. Les publicités se chargent rapidement et ne gênent pas le déroulement de l'application.

# 4/ Comparaison avec notre application
![uofeiubefzbuij](https://user-images.githubusercontent.com/64281030/165914294-13029536-0e81-4a0f-a5c2-f0b99d46ceed.png)

Nous pouvons voir que notre application est mieux optimisée.

En effet, les scores de l'audit sont bien meilleurs. Nous pouvons le voir grâce à la note de 100/100 en Performance (contrairement à 64/100 pour l'application TodoListMe) et de 83/100 dans les Bonnes Pratiques (contrairement à 60/100 pour TodoListMe). De plus, notre application ne comporte pas de pubs.

# 5/ Résumé et conclusion

Pour conclure cet audit de performance, nous pouvons constater plusieurs choses.

D'après le benchmark, si nous comparons les deux applications de todos, nous pouvons voir que la notre est plus sobre, plus belle, épurée avec les fonctionnalités de base mais suffisantes. TodoListMe elle fait le choix de trop surcharger son interface avec des fonctionnalités presque inutiles, et le choix des couleurs n'est pas le meilleur choix possible. De plus, le côté réactif n'existe pas.

D'après les outils de la console de Chrome, nous pouvons voir que notre application est bien mieux optimisée (100 contre 64), de même pour les pratiques (83 contre 60).

Notre application est donc meilleure sur tous les points.