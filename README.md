# Lucky Jet Analyst

Tableau de bord web, adapté aux écrans mobiles, pour enregistrer et analyser les multiplicateurs observés sur Lucky Jet.

## Fonctionnalités

- Saisie manuelle des multiplicateurs (valeur minimale : 1.00x).
- Sauvegarde automatique de l'historique dans le stockage local du navigateur.
- Calcul de la moyenne et de la médiane.
- Comptage des résultats inférieurs à 2x et des résultats à partir de 2x.
- Consultation de l'historique récent.
- Export de l'historique au format CSV.
- Interface responsive utilisable sur iPhone et ordinateur.

## Utilisation

1. Ouvrir `index.html` dans un navigateur ou publier le dépôt avec GitHub Pages.
2. Saisir un multiplicateur réellement observé, puis appuyer sur **Enregistrer le résultat**.
3. Les statistiques et l'historique se mettent à jour automatiquement.
4. Utiliser **Exporter CSV** pour télécharger une copie des données.

## Stockage des données

L'historique est conservé dans le stockage local du navigateur sur l'appareil utilisé. Il n'est pas envoyé à un serveur et n'est pas automatiquement synchronisé entre appareils. Effacer les données du navigateur peut supprimer cet historique ; exporter régulièrement un CSV si vous souhaitez conserver une copie.

## Limites importantes

Cette application effectue des calculs descriptifs sur les valeurs saisies manuellement. Elle ne se connecte pas à votre compte 1win, ne collecte pas automatiquement les manches et ne prédit pas les prochains multiplicateurs. Les résultats passés ne garantissent aucun résultat futur et ne constituent pas un signal de pari.

Toute future intégration de données devra utiliser une source explicitement autorisée et documentée, sans contourner les protections d'un site ou accéder à des comptes ou sessions privés.

## Publication avec GitHub Pages

Dans le dépôt GitHub, ouvrir **Settings → Pages**, choisir **Deploy from a branch**, sélectionner la branche `main` et le dossier `/ (root)`, puis enregistrer. GitHub Pages publiera le fichier `index.html` à l'adresse indiquée dans les paramètres Pages.
