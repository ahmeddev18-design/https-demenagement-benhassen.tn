# Déménagement Ben Hassen — site vitrine

Site statique bilingue (français / arabe) pour Déménagement Ben Hassen, conçu pour GitHub Pages.

## Fichiers

- `index.html` : contenu, formulaire de devis, balises SEO et données structurées.
- `styles.css` : design responsive, couleurs de marque et adaptation RTL.
- `script.js` : sélecteur de langue, navigation mobile et lien WhatsApp prérempli.
- `robots.txt` et `sitemap.xml` : fichiers de base pour l’indexation.

## Voir le site en local

Ouvrez `index.html` dans un navigateur. Pour tester comme un vrai site statique, démarrez un serveur local simple depuis ce dossier : `python3 -m http.server 8000`, puis visitez `http://localhost:8000`.

## Publier avec GitHub Pages

Dans le dépôt GitHub, ouvrez **Settings → Pages**, choisissez la branche `main` et le dossier `/ (root)`, puis enregistrez. GitHub Pages affichera l’URL publiée dans cette section. Pour utiliser le domaine personnalisé, ajoutez-le dans Pages et configurez les enregistrements DNS du domaine vers GitHub Pages.

## À personnaliser avant la mise en ligne

1. Remplacez les images d’illustration par des photos réelles de vos véhicules et interventions, avec les autorisations nécessaires.
2. Vérifiez que le numéro et le lien WhatsApp sont corrects. Le formulaire ouvre WhatsApp avec le message préparé ; il ne stocke ni n’envoie les données sur un serveur.
3. Publiez uniquement des avis clients authentiques, avec leur accord. Aucune note ni aucun témoignage fictif n’est affiché.
4. Les polices et images sont chargées depuis des services externes (Google Fonts et Unsplash) ; une connexion Internet est nécessaire pour les afficher.
