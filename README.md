# Le Dernier Garage

Prototype indépendant de PopCorn Garage. L'illustration est un visuel d'ambiance provisoire.

## Démarrer

```sh
npm install
npm run dev
```

Une première énigme jouable, en français et néerlandais. La langue, les vies et la découverte sont stockées dans ce navigateur : il n'y a pas encore de compte, de serveur, de synchronisation ni de validation sécurisée. Les vies se régénèrent après 2 minutes dans ce prototype ; ce réglage reste à tester. Le carnet et la plaque servent de point de départ aux prochaines énigmes.

## Déploiement sur Vercel

Importer le dépôt Git dans Vercel. Le projet utilise le framework Vite : la commande de build est `npm run build` et le dossier publié est `dist`. Aucune variable d'environnement n'est nécessaire pour ce prototype.

Le site demande aux moteurs de recherche de ne pas l'indexer (`noindex, nofollow`). Cela ne restreint pas l'accès au site et ne garantit pas la désindexation par tous les moteurs.
