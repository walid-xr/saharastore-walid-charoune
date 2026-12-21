# SaharaStore

Boutique pédagogique de composants électroniques réalisée avec React et Vite.

[Site publié](https://walid-xr.github.io/saharastore-walid-charoune/) · [Exécutions GitHub Actions](https://github.com/walid-xr/saharastore-walid-charoune/actions)

## Développement

Avec Node.js 24, exécuter `npm ci`, puis `npm run dev` et ouvrir le lien indiqué par Vite.
La commande `npm test` vérifie le sous-total du panier. La commande `npm run build` produit le dossier dist pour GitHub Pages.

## Docker

```sh
docker build -t saharastore .
docker run --rm -p 127.0.0.1:8080:80 saharastore
```

Ouvrir http://localhost:8080/ et arrêter le serveur avec Ctrl+C.
Pour utiliser l’image du registre, exécuter les commandes suivantes.

```sh
docker pull ghcr.io/walid-xr/saharastore-walid-charoune:latest
docker run --rm -p 127.0.0.1:8080:80 ghcr.io/walid-xr/saharastore-walid-charoune:latest
```

## Automatisation

- CI installe les dépendances et compile la boutique.
- Deploy publie dist sur GitHub Pages. Les déploiements sont exécutés en série.
- Test vérifie le panier vide et le calcul de plusieurs lignes.
- Docker vérifie les tests avant de construire l’image Nginx. Une pull request ne publie aucune image. Une publication porte le SHA court et la branche principale met à jour latest.

GitHub Pages utilise le sous-chemin du dépôt. Dans le conteneur, la compilation utilise la racine pour que Nginx trouve les ressources.
