# UNIFY — Public Preview

**Un seul espace pour organiser toute la vie du foyer.**

UNIFY est un projet d'application web d'organisation personnelle et familiale, destiné à être auto-hébergé. Cette préversion publique propose une découverte interactive du concept, avant la publication du logiciel complet.

## Découvrir la démo

Ouvrez `index.html` dans un navigateur moderne, ou utilisez la version hébergée sur GitHub Pages lorsqu'elle aura été activée.


### Explorez les modules

- **Tableau de bord** : synthèse des tâches, projets, agenda, budget, cuisine et sport.
- **Tâches** : ajouter une tâche, la terminer et filtrer la liste.
- **Projets** : découvrir le suivi d'avancement.
- **Agenda** : parcourir des semaines de démonstration.
- **Notes** : ajouter et modifier des notes.
- **Budget** : simuler une dépense et observer la synthèse.
- **Cuisine** : menus et liste de courses interactive.
- **Sport** : programme et objectifs illustratifs.
- **Voyages** : aperçu d'un séjour et checklist de préparation.

## Une preview, pas le logiciel complet

Cette démonstration est une interface statique recréée pour le teaser. Elle ne contient pas le backend de production, la base de données, l'authentification, les intégrations externes ni le code métier complet d'UNIFY. Toutes les données initiales sont fictives. Les modifications restent dans la mémoire de la page et disparaissent au rechargement. Aucun compte n'est nécessaire.

La démo n'effectue aucune requête API, n'utilise aucun service externe, ne contient aucun outil de suivi et ne stocke aucune donnée dans le navigateur de manière persistante. L'hébergeur statique peut toutefois tenir ses propres journaux techniques.

## Vision du projet

La version complète vise à réunir l'organisation, la vie quotidienne et les finances dans une application auto-hébergée. Chaque installation disposera de sa propre base de données et de ses propres secrets. Les connexions aux services tiers seront facultatives selon les fonctionnalités choisies.

La publication du logiciel complet est conditionnée à la revue de sécurité, au nettoyage des informations privées, aux tests d'installation et au choix de licence. Aucun calendrier de sortie n'est annoncé.

## Lancer localement

Aucune dépendance, installation npm ou clé API n'est nécessaire.

```sh
python -m http.server 8080
```

Puis ouvrir `http://localhost:8080` (ou ouvrir directement `index.html`).

## Publier sur GitHub Pages

1. Créez un nouveau dépôt GitHub indépendant, par exemple `unify-preview`.
2. Décompressez l'archive et ajoutez ses fichiers à la racine du dépôt. Ne copiez pas le dossier `.git` du projet privé.
3. Dans **Settings → Pages**, choisissez **Deploy from a branch**, puis `main` et `/ (root)`.
4. Une fois la publication effectuée, ajoutez l'URL de la démo à la description du dépôt.

## Licence

La licence n'a pas encore été choisie par le propriétaire du projet. Avant de publier ce dépôt comme logiciel open source, ajouter un fichier `LICENSE` approprié. En l'absence de licence, la visibilité publique ne constitue pas à elle seule une autorisation de réutilisation.

## Sécurité

Voir [SECURITY.md](SECURITY.md). Ne jamais ajouter de données réelles ou de secrets à cette démonstration.
