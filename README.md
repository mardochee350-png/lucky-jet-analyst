# Lucky Jet Analyst

Tableau de bord web responsive pour enregistrer et analyser les multiplicateurs observés sur Lucky Jet. L'interface est conçue pour fonctionner sur mobile et ordinateur.

## Fonctionnalités

- Saisie manuelle des multiplicateurs (minimum 1.00x).
- Sauvegarde automatique dans le stockage local du navigateur.
- Indicateurs : nombre de résultats, moyenne, médiane, minimum et maximum.
- Répartition en quatre tranches : 1.00–1.49x, 1.50–1.99x, 2.00–4.99x et 5.00x et plus.
- Comptage des valeurs sous 2x et à partir de 2x.
- Graphique des 30 derniers résultats.
- Analyse descriptive des séries consécutives sous 2x et à partir de 2x.
- Historique filtrable (20 derniers, 50 derniers ou tout).
- Export CSV et sauvegarde JSON.
- Alertes configurables lorsqu'un résultat saisi atteint un seuil choisi. Les notifications navigateur dépendent du navigateur, de ses permissions et du fait que la page soit ouverte.

- Application web installable (PWA) avec cache de l'interface pour un accès hors ligne après le premier chargement.\n\n## Utilisation

1. Ouvrir le site publié avec GitHub Pages ou le fichier `index.html`.
2. Saisir un multiplicateur observé et appuyer sur **Enregistrer**.
3. Consulter les indicateurs, la répartition, le graphique et les séries.
4. Pour une alerte, choisir un seuil et un mode, puis appuyer sur **Enregistrer**.
5. Utiliser **Exporter CSV** ou **Sauvegarde JSON** pour conserver une copie de l'historique.

## Installation sur iPhone\n\n1. Publier le dépôt avec GitHub Pages et ouvrir l'adresse publiée dans Safari.\n2. Appuyer sur le bouton de partage de Safari.\n3. Choisir **Sur l'écran d'accueil**, puis confirmer.\n4. Ouvrir l'icône ajoutée à l'écran d'accueil. Le cache hors ligne est préparé après un premier chargement avec une connexion Internet.\n\n## Données et confidentialité

Les résultats et les paramètres d'alerte sont enregistrés dans le stockage local du navigateur sur l'appareil utilisé. Ils ne sont pas envoyés à un serveur et ne sont pas automatiquement synchronisés entre appareils. Effacer les données du navigateur peut supprimer l'historique. Conserver périodiquement une sauvegarde CSV ou JSON.

## Limites importantes

L'application effectue des calculs descriptifs sur les valeurs saisies manuellement. Elle ne se connecte pas à un compte 1win, ne collecte pas automatiquement les manches et ne prédit pas les prochains multiplicateurs. Les séries et tendances affichées décrivent uniquement le passé ; elles ne garantissent aucun résultat futur et ne constituent pas un conseil de pari.

Les alertes signalent uniquement qu'un multiplicateur saisi a atteint le seuil choisi. Elles ne surveillent pas 1win en arrière-plan. Les notifications du navigateur peuvent nécessiter l'autorisation de l'utilisateur et, sur iPhone, l'ouverture de l'application web depuis l'écran d'accueil. Toute future collecte de données devra s'appuyer sur une source explicitement autorisée et documentée, sans contourner les protections d'un site ni accéder à des comptes ou sessions privés.

## Publication avec GitHub Pages

Dans le dépôt GitHub, ouvrir **Settings → Pages**, choisir **Deploy from a branch**, sélectionner la branche `main` et le dossier `/ (root)`, puis enregistrer. GitHub Pages publiera le fichier `index.html` à l'adresse affichée dans ces paramètres.
