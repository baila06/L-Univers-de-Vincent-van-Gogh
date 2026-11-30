# L'Univers de Vincent van Gogh

Galerie virtuelle dédiée à Vincent van Gogh (1853-1890), publiée avec GitHub Pages :
https://baila06.github.io/L-Univers-de-Vincent-van-Gogh/

## Structure du projet

```
.
├── index.html          Page unique du site
├── sitemap.xml         Plan du site pour Google
├── README.md           Ce fichier
└── assets/
    ├── css/
    │   └── style.css   Styles du site
    ├── js/
    │   └── script.js   Animations, galerie, langues FR/EN
    └── img/
        ├── apercu-partage.jpg   Image affichée lors d'un partage (1200×630)
        ├── icons/               Favicon et icône Apple
        ├── decor/               Éléments graphiques (étoile, chevalet)
        └── oeuvres/             Les tableaux de la galerie
```

## Ajouter un tableau

1. Déposer l'image dans `assets/img/oeuvres/` (nom en minuscules, sans accents, ex. `iris.jpg`).
2. Ajouter un bloc dans le tableau `oeuvres` de `assets/js/script.js` (chemin, titre, description FR et EN, texte alternatif).
3. Ajouter l'image dans `sitemap.xml` et dans les données structurées de `index.html`.
