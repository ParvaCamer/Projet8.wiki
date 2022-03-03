## **Introduction** :

L'application comporte les fichiers suivants :
 * app.js
 * controller.js
 * helper.js
 * model.js
 * store.js
 * template.js
 * view.js
 * ControllerSpec.js

Elle est tournée MVC ou Modèle-Vue-Contrôleur, c'est-à-dire composé de trois types de modules ayant trois responsabilités différentes : les modèles, les vues et les contrôleurs;
 * Un modèle (model.js) qui contient les données à afficher
 * Une vue (view.js) qui contient la présentation de l'interface graphique
 * Un contrôleur (controller.js) qui contient la logique concernant les actions effectuées par l'utilisateur

![Modèle-vue-contrôleur_(MVC)_-_fr (1)](https://user-images.githubusercontent.com/64281030/156629274-10e1e704-e650-4bf3-a93a-982df3b8767a.png)

En résumé, lorsqu'un client envoie une requête à l'application :
 * la requête envoyée depuis la vue est analysée par le contrôleur
 * le contrôleur demande au modèle approprié d'effectuer les traitements et notifie à la vue que la requête est traitée
 * la vue notifiée fait une requête au modèle pour se mettre à jour (par exemple affiche le résultat du traitement via le modèle)

## 1. App.js
 * `new Todo()`
   ligne 18 : Créé une nouvelle Todo List
 * `setView()`
   ligne 20 : Ajoute la route de la page dans l'URL

## 2. Controller.js
 * `setView`
   ligne 54 : Charge et initialise la vue
 * `showAll`
   ligne 64 : Obtient tous les éléments et les charges dans la todo-list
 * `showActive`
   ligne 74 : Rend toutes les tâches actives
 * `showCompleted`
   ligne 84 : Rend toutes les tâches complétées 
 * `addItem`
   ligne 95 : Ajoute un élément
 * `editItem`
   ligne 111 : Déclenche le mode d'édition des éléments
 * `editItemSave`
   ligne 121 : Termine le mode d'édition d'élément avec succès
 * `editItemCancel`
   ligne 144 : Annule le mode d'édition des éléments
 * `removeItem`
   ligne 158 : Supprime un élément du DOM et du stockage
 * `removeCompletedItems`
   ligne 181 : Supprime tous les éléments du DOM et du stockage
 * `toggleComplete`
   ligne 201 : Met à jour l'élément stocké en fonction de l'état de la case à cocher
 * `toggleAll`
   ligne 219 : Bascule l'état d'activation / désactivation de toutes les cases à cocher et l'exhaustivité des modèles
 * `_updateCount`
   ligne 234 : Met à jour les éléments de la page qui changent en fonction du nombre de tâches restantes
 * `_filter`
   ligne 252 : Re-filtre les éléments de todo, en fonction de l'itinéraire actif
 * `_updateFilterState`
   ligne 271 : Met simplement à jour les états sélectionnés du navigateur de filtre

## 3. Helper.js
 * `qs`
   ligne 6 : Récupère l'élément par le sélecteur CSS (querySelector)
 * `qsa`
   ligne 9 : Récupère l'élément par le sélecteur CSS (querySelectorAll)
 * `$on`
   ligne 14 : Enveloppe l'addEventListener
 * `$delegate`
   ligne 20 : Attache un gestionnaire à l'évènement pour tous les éléments qui correspondent au sélecteur, maintenant ou dans le futur, en fonction d'un élément racine
 * `$parent`
   ligne 39 : Trouve le parent de l'élément avec le nom de balise donné

## 4. Model.js
 * `create`
   ligne 20 : Crée un nouveau modèle de todo
 * `read`
   ligne 47 : Recherche et renvoie un modèle stocké. Si aucune requête n'est donnée, il retournera simplement tout. Si vous passez une chaîne ou un nombre, il recherchera l'ID du modèle à trouver. Enfin, vous pouvez lui passer un objet à comparer
 * `update`
   ligne 70 : Met à jour un modèle en lui attribuant un ID, des données à mettre à jour et un rappel à déclencher lorsque la mise à jour est terminée
 * `remove`
   ligne 80 : Supprime un modèle du stockage
 * `removeAll`
   ligne 89 : Supprime toutes les données du stockage
 * `getCount`
   ligne 96 : Renvoie le nombre de tous les todos

## 5. Store.js
 * `find`
   ligne 42 : Recherche des éléments en fonction d'une requête donnée en tant qu'objet JavaScript
 * `findAll`
   ligne 64 : Récupèrera toutes les données de la collection
 * `save`
   ligne 77 : Sauvegardera les données fournies dans la base de données. Si aucun élément n'existe, il créera un nouvel élément, sinon il mettra simplement à jour les propriétés d'un élément existant
 * `remove`
   ligne 117 : Supprimera un objet du store en fonction de son identifiant
 * `drop`
   ligne 143 : Va abandonner tout le stockage et recommencer à zéro

## 6. Template.js
 * `show`
   ligne 60 : Crée une chaîne HTML et la renvoie pour la placer dans l'application
 * `itemCounter`
   ligne 91 : Affiche un compteur du nombre de tâches qu'il reste à accomplir
 * `clearCompletedButton`
   ligne 103 : Met à jour le texte dans le bouton "Clear Completed"

## 7. View.js
 * `_removeItem`
   ligne 30 : Supprime la todo en fonction de l'ID
 * `_clearCompletedButton`
   ligne 38 : Masque les éléments terminés
 * `_setFilter`
   ligne 43 : Indique la page actuelle
 * `_elementComplete`
   ligne 48 : Teste si l'élément est terminé
 * `_editItem`
   ligne 61 : Éditer un élément 
 * `_editItemDone`
   ligne 78 : Remplace l'ancien élément par celui édité
 * `render`
   ligne 95 : Retourne les éléments dans le DOM
 * `_itemID`
   ligne 136 : Ajoute un ID à l'élément
 * `_bindItemEditDone`
   ligne 141 : Valide l'édition d'un élément
 * `_bindItemEditCancel`
   ligne 161 : Annule l'édition d'un élément
 * `bind`
   ligne 173 : Fait le lien entre les méthodes du Controller et les éléments du View