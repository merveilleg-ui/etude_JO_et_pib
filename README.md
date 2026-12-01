# PIB et performances olympiques

**Projet d'analyse de données — R, SQL et MySQL**

Étude de la relation entre les indicateurs économiques des pays et leurs
résultats aux Jeux olympiques. Le projet croise des données socio-économiques
avec des résultats olympiques historiques, puis analyse les associations
observées au moyen de statistiques descriptives, d'une régression et de
classifications exploratoires.

> Projet collectif réalisé dans le cadre des UE Bases de données et Sciences
> des données 2.

## Problématique

Dans quelle mesure le PIB d'un pays est-il associé à son nombre de médailles
olympiques ? Les données économiques couvrent les années 1880 à 2010 et les
résultats olympiques les éditions de 1896 à 2022. Les données ont été nettoyées
et rapprochées par pays et par période avant l'analyse.

## Résultats principaux

- La corrélation observée entre PIB et nombre de médailles est positive mais
  faible (**r = 0,19**).
- Le modèle linéaire rapporté présente un **R² de 0,038** : le PIB seul explique
  une part limitée de la variation du nombre de médailles.
- Des classifications K-means, réalisées sur des variables standardisées,
  explorent les profils de pays et d'épreuves. Elles suggèrent des différences
  entre disciplines, sans établir de relation causale.

Ces résultats sont ceux présentés dans le rapport et doivent être interprétés
en tenant compte des limites des données : périodes économiques décennales,
éditions olympiques espacées de quatre ans et lacunes historiques.

## Ma contribution

Dans ce travail d'équipe, mes contributions principales ont été la rédaction
du rapport sous R Markdown, les requêtes sous R et l'analyse exploratoire des
données. Le nettoyage, la base relationnelle, les requêtes SQL et les analyses
complémentaires ont été réalisés collectivement avec les autres membres du
groupe.

## Compétences et outils mobilisés

- **R** : exploration, corrélation, régression linéaire et visualisation.
- **SQL / MySQL** : interrogation d'une base relationnelle et jointures entre
  données économiques et résultats sportifs.
- **R Markdown** : génération d'un rapport reproductible.
- **K-means / Orange Data Mining** : exploration de groupes de pays et
  d'épreuves après standardisation des variables.
- **Préparation de données** : nettoyage et harmonisation des noms de pays et
  des périodes.

## Rapport

Le rapport complet est disponible ici :

- [Consulter le rapport PDF](RAPPORT.pdf)
- [Source R Markdown](scdon2-UPV-report-template.Rmd)

Exemple de visualisation des clusters de pays :

![Clustering des pays, k = 4](images/k4ClusteringMedailles.png)

## Données et arborescence

- `Data/` : données PIB-médailles et fichiers de résultats de clustering.
- `images/` : diagrammes et graphiques utilisés dans le rapport.
- `archive/JO_2.sql` : dump SQL de la base utilisée par les analyses.
- `archive/` : documents annexes et anciens fichiers de compilation conservés.
- `template.tex`, `header.tex`, `unswthesis.cls` et `logo-upvm_4.jpg` :
  éléments nécessaires à la mise en page PDF.
- `references.bib`, `iso690-author-date-fr-no-abstract.csl` et
  `elsarticle-harv.bst` : références bibliographiques et style de citation.

Sources des jeux de données d'origine :

- [Indicateurs socio-économiques — Kaggle](https://www.kaggle.com/datasets/sdorius/globses)
- [Résultats des Jeux olympiques — Kaggle](https://www.kaggle.com/datasets/andreinovikov/olympic-games)

## Générer le rapport PDF

### Prérequis

- R, avec les packages `rmarkdown`, `knitr`, `DBI`, `RMySQL`, `dplyr`,
  `ggplot2` et `scales`.
- MySQL ou MariaDB.
- Pandoc et une distribution LaTeX (par exemple TinyTeX).

Installer les packages R une fois :

```r
install.packages(c(
  "rmarkdown", "knitr", "DBI", "RMySQL",
  "dplyr", "ggplot2", "scales"
))
```

Au besoin, installer TinyTeX :

```r
install.packages("tinytex")
tinytex::install_tinytex()
```

### Base de données et connexion

1. Démarrer le serveur MySQL/MariaDB.
2. Importer `archive/JO_2.sql` avec phpMyAdmin ou un client MySQL. Le script
   crée et sélectionne la base `jo2`; il utilise la collation
   `utf8mb4_unicode_ci`.
3. Dans la session R qui servira à générer le rapport, configurer l'accès à
   cette base :

```r
Sys.setenv(
  MYSQL_HOST = "127.0.0.1",
  MYSQL_PORT = "3306",
  MYSQL_USER = "root",
  MYSQL_PASSWORD = "votre_mot_de_passe",
  MYSQL_DATABASE = "jo2"
)
```

Remplacer l'utilisateur, le port et le mot de passe selon la configuration
locale. Si le compte n'a pas de mot de passe, utiliser `MYSQL_PASSWORD = ""`.
Ne jamais enregistrer un vrai mot de passe dans le dépôt.

### Compilation

Ouvrir R/RStudio à la racine du dépôt, puis exécuter dans la même session où
les variables `MYSQL_*` ont été définies :

```r
rmarkdown::render(
  "scdon2-UPV-report-template.Rmd",
  output_format = "pdf_document",
  output_file = "RAPPORT.pdf"
)
```

Le serveur MySQL doit rester accessible pendant la compilation, car le rapport
exécute des requêtes SQL et produit des graphiques à partir de la base. Les
fichiers Markdown, LaTeX et figures intermédiaires sont générés automatiquement
et ignorés par Git.
