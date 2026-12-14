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

- Application web installable (PWA) avec cache de l'interface pour un accès hors ligne après le premier chargement.

## Utilisation

1. Ouvrir le site publié avec GitHub Pages ou le fichier `index.html`.
2. Saisir un multiplicateur observé et appuyer sur **Enregistrer**.
3. Consulter les indicateurs, la répartition, le graphique et les séries.
4. Pour une alerte, choisir un seuil et un mode, puis appuyer sur **Enregistrer**.
5. Utiliser **Exporter CSV** ou **Sauvegarde JSON** pour conserver une copie de l'historique.

## Installation sur iPhone

1. Publier le dépôt avec GitHub Pages et ouvrir l'adresse publiée dans Safari.
2. Appuyer sur le bouton de partage de Safari.
3. Choisir **Sur l'écran d'accueil**, puis confirmer.
4. Ouvrir l'icône ajoutée à l'écran d'accueil. Le cache hors ligne est préparé après un premier chargement avec une connexion Internet.

## Synchronisation depuis une API autorisée

La section « Collecte automatique depuis une API autorisée » permet de connecter un flux JSON HTTPS fourni par un service qui autorise explicitement cet usage.

- L'application accepte un tableau JSON ou un objet contenant une liste `results`, `rounds`, `history`, `items` ou `data`.
- Chaque entrée doit contenir un multiplicateur (`multiplier`, `crash_point`, `crashPoint`, `value` ou `result`) et un identifiant de manche (`round_id`, `roundId`, `id`, `uuid`) ou une date (`timestamp`, `created_at`, `createdAt`, `date`, `time`).
- La source doit accepter les requêtes du navigateur (CORS) depuis GitHub Pages.
- Une clé facultative est gardée en mémoire pendant l'ouverture de la page ; elle n'est pas enregistrée dans le navigateur.
- La synchronisation périodique s'arrête lorsque la page est fermée ou mise en veille. Sur iPhone, iOS peut suspendre les tâches en arrière-plan.

**Aucune source réelle n'est préconfigurée.** Il faut obtenir auprès d'un fournisseur une URL d'API, le format de réponse et, si nécessaire, une clé d'accès. Ne saisis jamais ton mot de passe 1win ni un cookie de session dans ce champ.

À la date de cette version, aucun flux public officiel de manches 1win n'a été identifié. Les jeux de données ouverts qui modélisent les résultats à partir du RTP ne sont pas les résultats réellement observés sur 1win et ne doivent pas être mélangés à l'historique réel.

## Données et confidentialité

Les résultats et les paramètres d'alerte sont enregistrés dans le stockage local du navigateur sur l'appareil utilisé. Ils ne sont pas envoyés à un serveur et ne sont pas automatiquement synchronisés entre appareils. Effacer les données du navigateur peut supprimer l'historique. Conserver périodiquement une sauvegarde CSV ou JSON.

## Limites importantes

L'application effectue des calculs descriptifs sur les valeurs saisies manuellement. Elle ne se connecte pas à un compte 1win, ne collecte pas automatiquement les manches et ne prédit pas les prochains multiplicateurs. Les séries et tendances affichées décrivent uniquement le passé ; elles ne garantissent aucun résultat futur et ne constituent pas un conseil de pari.

Les alertes signalent uniquement qu'un multiplicateur saisi a atteint le seuil choisi. Elles ne surveillent pas 1win en arrière-plan. Les notifications du navigateur peuvent nécessiter l'autorisation de l'utilisateur et, sur iPhone, l'ouverture de l'application web depuis l'écran d'accueil. Toute future collecte de données devra s'appuyer sur une source explicitement autorisée et documentée, sans contourner les protections d'un site ni accéder à des comptes ou sessions privés.

## Publication avec GitHub Pages

Dans le dépôt GitHub, ouvrir **Settings → Pages**, choisir **Deploy from a branch**, sélectionner la branche `main` et le dossier `/ (root)`, puis enregistrer. GitHub Pages publiera le fichier `index.html` à l'adresse affichée dans ces paramètres.
