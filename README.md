# Portfolio de Kevin Haroutunian (BTS SIO SISR)

Je suis Kevin Haroutunian, étudiant en 2e année de BTS SIO option SISR à l'ESTIAM Paris, en alternance chez Tenexa. Ce dépôt contient mon portfolio, que j'utilise pour présenter mon parcours, mes compétences, mes projets et ma veille technologique pour l'examen du BTS.

Le site est en ligne ici : **https://kevin-haroutunian.github.io**

## Ce que contient le site

Le site est organisé en 4 onglets : **accueil, projets, veille et contact**.

Pour l'identité visuelle, je me suis inspiré de l'univers de GTA 6 et de Vice City :

- une scène 3D en temps réel sur l'accueil (WebGL) : une ville au bord de l'eau avec le ciel, le soleil ou la lune, les reflets et les néons ;
- un mode jour et un mode nuit, avec un vrai coucher ou lever de soleil quand on change de mode ;
- une courte intro au chargement (qu'on peut passer) et un effet de zoom à travers mon prénom quand on fait défiler la page ;
- des boutons effet verre et des animations au défilement, qui se coupent si le visiteur a activé l'option « réduire les animations ».

J'ai fait le choix d'un site statique en HTML, CSS et JavaScript, sans framework ni bibliothèque. Il est hébergé gratuitement sur GitHub Pages.

## Organisation des fichiers

```
├── index.html               contenu du site
├── assets/
│   ├── style.css            styles et couleurs des modes jour et nuit
│   ├── world.js             scène 3D (shader WebGL)
│   └── app.js               onglets, intro, zoom, thème et affichage de la veille
├── data/veille.json         articles de veille (mis à jour automatiquement)
├── scripts/veille.py        script de veille en Python
└── .github/workflows/
    └── veille.yml           lancement automatique de la veille chaque jour
```

## Ma veille technologique automatique

Je voulais une veille qui vive vraiment, donc je l'ai automatisée. Chaque matin, un workflow GitHub Actions lance mon script `scripts/veille.py`, qui récupère les dernières publications de sécurité et les ajoute au site.

J'utilise uniquement des sources officielles et librement réutilisables, ce qui me permet d'afficher chaque bulletin en entier directement sur le site, sans renvoyer vers des liens externes :

| Source | Contenu | Licence |
|---|---|---|
| **CERT-FR** (ANSSI) | alertes et avis de sécurité, en français | Licence Ouverte 2.0 (Etalab) |
| **CISA** (agence américaine de cybersécurité) | catalogue KEV des failles activement exploitées | domaine public |
| **CISA** | alertes et avis de sécurité, en anglais | domaine public |

À chaque lancement, le script :

1. récupère les publications depuis le 1er octobre 2026, date de début de ma veille, et rattrape les jours manquants si besoin ;
2. donne un score d'importance à chaque bulletin, selon plusieurs critères : alerte ou simple avis, faille exploitée activement, exécution de code à distance, rançongiciels, équipements réseau (Cisco, Fortinet...), Microsoft et Active Directory, nombre de CVE ;
3. garde pour chaque jour le bulletin le plus important de chaque source. J'ai choisi d'écarter les sujets trop éloignés du réseau et des systèmes, comme les automates industriels.

Les jours sans publication, comme les week-ends ou les jours fériés, n'ont pas d'article.

## À venir

- Ajouter mes projets réalisés au fur et à mesure qu'ils sont terminés.
- Ajouter mon CV et mon tableau de synthèse.
- Mettre à jour mon adresse e-mail définitive sur la page contact.

## Contact

- LinkedIn : [kevin-haroutunian](https://fr.linkedin.com/in/kevin-haroutunian)
- GitHub : [Kevin-Haroutunian](https://github.com/Kevin-Haroutunian)
