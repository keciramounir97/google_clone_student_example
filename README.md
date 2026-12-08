# Google Clone

Ce projet est une reproduction fidèle et responsive de la page d'accueil de Google. Il est réalisé uniquement avec **HTML5** et **CSS3**, sans framework ni bibliothèque externe.

## Aperçu

La page comprend :

- l'en-tête avec les liens **Gmail** et **Images** ;
- les boutons Google Apps et compte utilisateur ;
- le logo Google multicolore ;
- une barre de recherche fonctionnelle ;
- les boutons **Google Search** et **I'm Feeling Lucky** ;
- un lien vers une langue alternative ;
- un pied de page avec les liens principaux de Google.

## Technologies utilisées

- **HTML5** pour la structure et le contenu ;
- **CSS3** pour la mise en page, les couleurs et le responsive design ;
- **SVG inline** pour les icônes de recherche ;
- des règles CSS modernes comme Flexbox, Grid et les media queries.

## Fonctionnement

Le formulaire de recherche utilise la méthode `GET` et envoie la requête saisie par l'utilisateur à Google :

```html
<form action="https://www.google.com/search" method="get">
```

Le champ porte le nom `q`, qui correspond au paramètre attendu par Google. Lors de l'envoi du formulaire, l'utilisateur est redirigé vers les résultats de recherche.

Le bouton **Google Search** utilise JavaScript inline pour soumettre le formulaire lorsque l'utilisateur clique dessus.

## Structure du projet

```text
google-clone/
├── index.html
├── style.css
└── README.md
```

- `index.html` contient la structure complète de la page.
- `style.css` contient les styles et l'adaptation responsive.
- `README.md` présente le projet et son fonctionnement.

## Installation et utilisation

1. Téléchargez ou clonez le dépôt.
2. Placez `index.html` et `style.css` dans le même dossier.
3. Ouvrez `index.html` dans votre navigateur.

Lancez aussi le projet avec Visual Studio Code et l'extension **Live Server** pour un rechargement automatique.

## Responsive design

La page s'adapte aux écrans de bureau, tablettes et téléphones grâce aux propriétés Flexbox, à une largeur maximale pour la recherche et à une media query inférieure à `600px`. Sur mobile, le pied de page se réorganise verticalement.

## Améliorations possibles

- ajouter une authentification avec Google ;
- créer des menus interactifs pour les applications et le compte ;
- ajouter une vraie fonctionnalité **I'm Feeling Lucky** ;
- améliorer l'accessibilité au clavier ;
- rendre les liens dynamiques ou ajouter plusieurs langues ;
- enregistrer les recherches avec JavaScript.

## Auteur

Projet étudiant réalisé dans le cadre de l'apprentissage du développement web HTML et CSS.
