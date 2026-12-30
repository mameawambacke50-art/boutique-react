 Mini-boutique React
 Mame Awa Mbacke
 L2 IAGE/G3

Une mini-boutique avec catalogue, recherche, filtre par catégorie et panier, faite avec React et TypeScript.

 Lancer le projet

    npm install
    npm.cmd run dev

 Comparaison des deux ateliers

 1. Combien de fois écrivait-on afficherPanier() ou afficherCatalogue() ?

Dans l'atelier 1, j'appelais afficherPanier() 3 fois et afficherCatalogue() 1 fois, et je donnais aussi afficherCatalogue à 2 écouteurs d'événements. Dans l'atelier 2, zéro fois : quand l'état change, React met l'écran à jour.

 2. Quels fichiers sont identiques dans les deux ateliers ? Pourquoi ?

types.ts, catalogue.ts, outils.ts et panier.ts. Ils contiennent seulement des données et des calculs en TypeScript, sans manipuler la page.

 3. Un avantage et une difficulté

Avantage : je n'ai plus besoin de créer les éléments à la main ni de penser à réafficher.
Difficulté : comprendre comment les props font passer les données et les fonctions entre les composants.