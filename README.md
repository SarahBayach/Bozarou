# Bozarou · prototype cliquable

Bozarou est un doudou qui raconte des histoires aux enfants de 3 à 6 ans pendant la visite du Musée des Beaux-Arts de Nancy. Ce dépôt contient le prototype cliquable des écrans du service.

**Voir le prototype :** https://sarahbayach.github.io/Bozarou/

**Version Figma :** https://www.figma.com/proto/QQCa09CX1WIIBxYQJpjQaq/Bozarou-%E2%80%93-Prototype?node-id=1-646&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2&show-proto-sidebar=1

Projet réalisé dans le cadre de l'UE Conception de l'interaction (M1 Sciences Cognitives, IDMC, Université de Lorraine, 2026-2027), thème « IA et Culture ».
Groupe 5 : Sarah Bayach, Majda Fatihi, Hatice Inciroglu, Feriel Triki.

## Utiliser le prototype

Ouvrez le lien ci-dessus, sur ordinateur ou sur téléphone, puis touchez les boutons des écrans pour avancer.

- Les boutons en haut de la page lancent l'un des quatre parcours.
- « Écran précédent » ou la flèche « ‹ » en haut d'un écran ramène en arrière.
- « Montrer les zones » affiche ce qui est cliquable. Pendant un test utilisateur, laissez cette option désactivée.

Le prototype fonctionne aussi hors ligne : téléchargez `index.html` et ouvrez-le dans un navigateur.

## Les quatre parcours

| Parcours | Écran de départ | Qui l'utilise | Écrans |
|---|---|---|---|
| Réservation | A0 | L'adulte, avant la visite | A0 Page d'accueil, A1 Choix de la date, A2 Choix du créneau, A3 Enfants, A4 Récapitulatif, A5 Confirmation |
| Visite | B1 | L'adulte, à l'accueil et pendant la visite | B1 Accueil, B2 Profil de l'enfant, B3 Scan du doudou, B4 Prêt hors ligne, B5 Plan du parcours, B6 Réglages en visite, B7 Fin de visite et carnet |
| Accueil | C1 | Le personnel, sur l'ordinateur de l'accueil | C1 Réservations du jour, C2 Tableau de bord des doudous, C3 Prêt et retour |
| Personnel | D1 | Les médiatrices et agents, sur leur smartphone | D1 Notification d'appel, D2 Liste des appels |

En B6, « Appeler un agent » ouvre l'écran D1, pour montrer l'appel du côté du personnel.

Les écrans non maquettés (« Comment ça marche ? », « Ajouter un autre enfant ») affichent un message au lieu d'ouvrir un écran.

## Ouvrir un écran précis

Ajoutez le code de l'écran à la fin du lien, après un `#` :

- https://sarahbayach.github.io/Bozarou/#A0 pour la réservation
- https://sarahbayach.github.io/Bozarou/#B1 pour la visite
- https://sarahbayach.github.io/Bozarou/#C1 pour l'accueil
- https://sarahbayach.github.io/Bozarou/#D1 pour le smartphone du personnel

C'est utile pour démarrer chaque tâche du test de l'application (section 7.2.3 du rapport) au bon endroit.

## Contenu du dépôt

- `index.html` : le prototype complet (écrans, liens et code), en un seul fichier.
- `README.md` : ce fichier.

## Limites

Ce prototype simule les écrans et leurs enchaînements. Il ne contient ni le doudou, ni les balises, ni la génération des récits : ces éléments sont testés à part, avec la méthode du Magicien d'Oz (section 7.2.5 du rapport). Les données affichées (réservations, doudous, appels) sont fictives.
