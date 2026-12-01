---
title: "Rapport de groupe des UE \\newline  Bases de données + Sciences des Données 2"
author: "Merveille Goussanou, Thomas Isidro, Yaye Mankou, Cassandre Pesce"
date: "01 décembre 2026"
output:
  pdf_document:
    fig_caption: yes
    keep_md: yes
    keep_tex: yes
    md_extensions: +raw_attribute
    number_sections: yes
    pandoc_args:
    - --top-level-division="chapter"
    - --bibliography="references.bib"
    template: template.tex
    toc: yes
    toc_depth: 1
  word_document:
    fig_caption: yes
    number_sections: yes
    pandoc_args: 
    - --top-level-division="chapter"
    - --to="odt+native_numbering"
    toc: yes
    toc_depth: '2'
  html_document:
    df_print: paged
    toc: yes
    toc_depth: '2'
toc-title: "Table des matières"
bibliography: references.bib
coursecode: TV15MI-TV25MI
csl: iso690-author-date-fr-no-abstract.csl
Acknowledgements:
- Nos plus sincères remerciements vont à nos encadrants pédagogiques pour les conseils
  avisés sur notre travail.
biblio-style: elsarticle-harv
session: 2026
team: TYMC
groupeTD : TD2
---




# Introduction {.label:s-intro}

## Introduction
TEST
Depuis leur renaissance à l’ère moderne en 1896, les jeux olympiques représentent le summum de l’excellence sportive mondiale. Si les performances célèbrent le talent et l’effort individuel, elles soulèvent également des questions quant aux structures qui soutiennent les athlètes. En effet, la formation d’un athlète à haut niveau nécessite des infrastructures, programmes et accompagnement optimal. Dès lors, il est légitime de se demander dans quelle mesure le développement économique d’une nation dicte ses succès sportifs sur la scène internationale. Pour explorer cette dynamique nous avons fusionné et analysé deux ensembles de données historiques : l’un recensant les indicateurs sociaux et économiques mondiaux (notamment le PIB) depuis 1880. L’autre compte l’intégralité des résultats et médailles des jeux olympiques de 1896 à 2022. À la croisée de ces deux bases de données, se situe le cœur de notre étude, guidée par la question suivante : 


\bigskip

\begin{center}

\textbf{Dans quelle mesure le Produit Intérieur Brut (PIB) d'un pays influence-t-il ses performances aux Jeux Olympiques ?}

\end{center}
\medskip 

\justifying
Cette question de recherche s’inscrit dans une actualité marquée par les débats sur l’équité dans le sport à haut niveau. Comprendre et quantifier l’impact de la richesse nationale sur le succès olympique permet de mettre en lumière les inégalités entre les nations. Si nous parvenons à isoler et prouver cet impact, les éléments de réponses obtenus pourront aider les pays en développement à mieux cibler leurs investissements sportifs.

\medskip




## Responsabilités et composition de l’équipe

Dans notre équipe, nous avons décidé de répartir les rôles de la façon suivante entre chaque membre, cependant nous travaillons tout de même tous ensemble sur chaque partie.

\medskip

GOUSSANOU Merveille: Responsable du Rapport R, Responsable Requetes R et Analyse Exploratoire.
\medskip

ISIDRO Thomas: Responsable collecte et import des donnees.
\medskip

MANKOU Yaye Marieme : Responsable Test Statistique.
\medskip

PESCE Cassandre: Responsable MCD/MOD, Responsable Requetes SQL, Responsable Orange Data Mining
\medskip




\bigskip

# Base de données

## Provenance des données
Présentation des jeux de données utilisés:

- base 1: https://www.kaggle.com/datasets/sdorius/globses
Il s'agit des scores de statut socio-économique des pays de 1880 à 2010. Ces scores sont pris chaque décennie et la base contient le pib(produit intérieur brut) de chaque pays mais également d'autres variables comme la répartition de la population et le nombre d'années d'éducation chez les personnes ayant au moins 15 ans.

- base 2: https://www.kaggle.com/datasets/andreinovikov/olympic-games Il s'agit du bilan de participation des pays aux jeux olympiques entre 1896 et 2022. Cette base comporte entre autres le nombre de médailles (or,argent et bronze) de chaque pays selon l'année, le nombre d'athlètes et d'équipes envoyées 
\bigskip

Les données sont stockées au format csv.
Dans la base 1 (concernant le pib), les colonnes de l'année, du pays et de la valeur du pib ont été retenues. 
Dans la base 2 (concernant les jeux olympiques), les colonnes de l'année et des noms de pays ont été retenues.

Pour la correspondance des données des individus dans les deux nous avons retenus uniquement les pays apparaissant dans les deux bases, et la même plage d'années.

Le nettoyage des bases n'étant pas terminé, nous ne mettons pas encore de nombre de lignes totales exact. Par contre nous pouvons faire une estimation de 2000 lignes environ (plus ou moins) dans la base 1 et 2000 pour la base 2.


\bigskip





## Descriptif des tables


| Nom de colonne | Type                 | Signification                                             | Caractéristique                        |
|----------------|----------------------|-----------------------------------------------------------|----------------------------------------|
| id_pays        | Entier               | Identifiant unique permettant  de reconnaître chaque pays | Clé primaire de la table PAYS          |
| nom_pays       | Chaîne de caractères | Il s’agit des noms des pays                               | Ne contient pas de valeurs manquantes. |

Table: PAYS (3 $\times$ 4)


\bigskip

| Nom de colonne 	| Type    	| Signification                                              	| Caractéristique                                            	|
|----------------	|---------	|------------------------------------------------------------	|------------------------------------------------------------	|
| id_pib                      	| Entier  	| Identifiant du pays qui contient les pays du PIB           	| Clé primaire de la table RELEVE_PIB                        	|
| annee_pib                   	| Entier  	| L’année au cours de laquelle le pib a été relevé           	| Ne contient pas de valeurs manquantes.                     	|
| valeur_pib                  	| Réel    	| Le nombre correspondant au pib relevé au cours de l’année. 	| Ne contient pas de valeurs manquantes.                     	|
| #id_pays                     	| Entier  	| Identifiant unique permettant de reconnaître chaque pays   	| Clé étrangère faisant référence à id_pays de la table PAYS 	|

Table: RELEVES_PIB (5 $\times$ 4)


\bigskip
|                   Nom de colonne                   	|               Type               	| Signification                                                                    	| Caractéristique                                                       	|
|:--------------------------------------------------:	|:--------------------------------:	|----------------------------------------------------------------------------------	|-----------------------------------------------------------------------	|
|                     id_medaille                    	|              Entier              	| Code unique associé à une médaille précise.                                      	| Clé primaire de la table MEDAILLE                                     	|
|                      annee jo                      	|              Entier              	| L’année où s’est déroulée les Jeux olympiques                                    	| Ne contient pas de valeurs manquantes.                                	|
|                 couleur_medaille                   	|             Chaîne de caractères 	| Le type de médaille : trois valeurs possibles : Gold, Silver, Bronze             	| Ne contient pas de valeurs manquantes.                                	|
|                      #id_sport                     	|              Entier              	| Identifiant du sport dans lequel la médaille a été gagnée.                       	| Clé étrangère faisant référence à id_sport de la table SPORT          	|
|                      #id_unite                     	|              Entier              	| Identifiant du genre et de la catégorie dans laquelle la médaille a été gagnée.  	| Clé étrangère faisant référence à id_unite de la table UNITE_SPORTIVE 	|
|                      #id_pays                      	|              Entier              	| identifiant du pays qui contient les pays du PIB                                 	| Clé étrangère faisant référence à id_pays de la table PAYS            	|


Table: MEDAILLES (7 $\times$ 4)
\bigskip

\bigskip
\bigskip
\bigskip
\bigskip

| Nom de colonne 	|                 Type                 	| Signification                                                                       	| Caractéristique                        	|
|----------------	|:------------------------------------:	|-------------------------------------------------------------------------------------	|----------------------------------------	|
| id_sport       	|                Entier                	| Code unique associé à un sport précis.                                              	| Clé primaire de la table SPORT         	|
| nom_sport      	|                Chaîne de caractères  	| Nom précis du sport en anglais, souvent avec précision du genre associé à ce sport  	| Ne contient pas de valeurs manquantes. 	|

Table: SPORT (3 $\times$ 4)
\bigskip

| Nom de colonne 	|             Type             	| Signification                                                                                                                                       	| Caractéristique                         	|
|:--------------:	|:----------------------------:	|-----------------------------------------------------------------------------------------------------------------------------------------------------	|-----------------------------------------	|
|    id_unite           	|            Entier            	| Code unique associé à une unité sportive.                                                                                                           	| Clé primaire de la table UNITE_SPORTIVE 	|
|      genre            	|       Chaîne de caractères   	| Le genre associé à l’unité sportive, avec trois valeurs possibles en lettre H/F/M pour homme, femme ou mixte  (quand il s’agit d’une équipe mixte). 	| Ne contient pas de valeurs manquantes.  	|
|    categorie          	|       Chaîne de caractères   	| La catégorie s’associe à l’unité sportive, avec deux valeurs possibles : team ou individual.                                                        	| Ne contient pas de valeurs manquantes.  	|

Table: UNITE SPORTIVE (4 $\times$ 4)

\bigskip
## Modèles MCD et MOD

- MCD:
\bigskip
  ![Relations.](images/MCD.jpeg){#MCD width="5cm" height="4cm"}
  
Ici on inclut une image du mcd réalisée avec le logiciel mocodo, visible sur la figure Relations ci-dessous.
\bigskip


- MOD

PAYS( id_pays, nom_pays)

RELEVE_PIB( id_pib, annee_pib, valeur_pib, #id_pays)

SPORT(id_sport, nom_sport)

UNITE_SPORTIVE(id_unite, genre, categorie)

MEDAILLE(id_medaille, annee_jo, couleur_medaille
,#id_pays,#id_sport,#id_unite)

A partir du modèle précédent,nous avons créé la version manuscrite de notre mod sur la figure qui suit, réalisée avec le logiciel phpmyadmin:
\bigskip 


![MOD.](images/MOD.png){#MOD width="8cm" height="7cm"}

\bigskip


## Import des données 
Avant d’importer les données, il a fallu les nettoyer. Tout d’abord, il a fallu nettoyer la base athlète comme ceci :
- Suppression des pays n’apparaissant pas dans la base PIB
- Suppression des données où aucune médaille n’était gagnée car non pertinentes
- Suppression de la colonne ID car celle-ci est liée au sportif donc non unique
- Suppression des colonnes NOC, Games, Season et Sport car non nécessaires à la problématique

\bigskip
Nous avons ensuite séparé la table athlète comme ceci :
Pour toutes les tables : création d’une clé primaire
- Table pays : clé primaire + Team
- Table sport : clé primaire + Event
- Table unite_sportive : clé primaire, création de la modalité categorie, modification de la modalité sex pour inclure les sports mixtes en équipe
- Table medaille : Clé primaire + medal + year, rajout de clés étrangères en référence aux clés primaires des tables pays, sport et unite_sportive



\bigskip
Il a ensuite fallu nettoyer la base PIB comme ceci :
- Suppression des pays n’apparaissant pas dans la base athlète
- Suppression des colonnes unid, wbid, SES, yrseduc et popshare car non nécessaires à la problématique
- Création d’une clé primaire
-  Rajout d’une clé étrangère en référence à la clé primaire de la table pays


\bigskip







## Requêtes réalisées




Première Requête : 
Objectif : Identifier le pays ayant la valeur de PIB la plus élevée dans la base et afficher le nombre de médailles obtenues sur la même période. Puis, analyser l'évolution de ce même pays en comparant sa situation économique la plus faible avec ses performances sportives. 




``` sql
#-- 1. Identifier le pays avec le PIB le plus haut
SELECT p.nom_pays, r.annee_pib, r.valeur_pib
FROM RELEVE_PIB r
JOIN PAYS p ON r.id_pays = p.id_pays
ORDER BY r.valeur_pib DESC
LIMIT 1;

```




Table: 1 records

|nom_pays | annee_pib| valeur_pib|
|:--------|---------:|----------:|
|Qatar    |      2010|   126144.7|

``` sql
#-- 2. Ajouter le nombre de médailles pour ce pic de PIB
SELECT p.nom_pays, r.annee_pib, r.valeur_pib,
COUNT(m.id_medaille) AS nb_medailles
FROM RELEVE_PIB r
JOIN PAYS p ON r.id_pays = p.id_pays
LEFT JOIN MEDAILLE m ON r.id_pays = m.id_pays 
AND r.annee_pib = m.annee_jo
GROUP BY p.nom_pays, r.annee_pib, r.valeur_pib
ORDER BY r.valeur_pib DESC
LIMIT 1;

```




Table: 1 records

|nom_pays | annee_pib| valeur_pib| nb_medailles|
|:--------|---------:|----------:|------------:|
|Qatar    |      2010|   126144.7|            0|


``` sql
#-- 3. Regarder le PIB le plus bas de ce même pays (le Qatar)
SELECT p.nom_pays, r.annee_pib, r.valeur_pib
FROM RELEVE_PIB r
JOIN PAYS p ON r.id_pays = p.id_pays
WHERE p.nom_pays = 'qatar'
ORDER BY r.valeur_pib ASC
LIMIT 1;

```




Table: 1 records

|nom_pays | annee_pib| valeur_pib|
|:--------|---------:|----------:|
|Qatar    |      1880|     811.77|



``` sql
#-- 4. Ajouter les médailles pour cette période de PIB bas
SELECT p.nom_pays, r.annee_pib, r.valeur_pib,
COUNT(m.id_medaille) AS nb_medailles
FROM RELEVE_PIB r
JOIN PAYS p ON r.id_pays = p.id_pays
LEFT JOIN MEDAILLE m ON r.id_pays = m.id_pays
AND r.annee_pib = m.annee_jo
WHERE p.nom_pays = 'qatar'
GROUP BY p.nom_pays, r.annee_pib, r.valeur_pib
ORDER BY r.valeur_pib ASC
LIMIT 1;

```




Table: 1 records

|nom_pays | annee_pib| valeur_pib| nb_medailles|
|:--------|---------:|----------:|------------:|
|Qatar    |      1880|     811.77|            0|

Analyse des résultats : Le Qatar est le pays avec le PIB le plus élevé avec une valeur de 126144.71 dans la base en 2010 mais ne possède pas de médailles. Cela montre que la richesse ne suffit pas à expliquer la performance sportive. De plus, lorsqu’on observe son PIB le plus bas avec une valeur de 811.77, on constate également zéro nombre de médailles, ce qui suggère que même avec une évolution économique importante, la performance sportive ne suit pas nécessairement la même dynamique.

\bigskip

\bigskip
Deuxième Requête : 
Objectif : Trouver le pays qui a gagné le plus de médailles au fil du temps (en total et par catégorie : Or, Argent, Bronze). Analyser également les pays ayant gagné le moins de médailles.


``` sql
#-- Top 5 des pays avec le plus de médailles 
SELECT p.nom_pays, COUNT(*) AS total_medailles, 
SUM(CASE WHEN m.couleur_medaille = 'Gold' 
THEN 1 ELSE 0 END) AS medailles_or, 
SUM(CASE WHEN m.couleur_medaille = 'Silver'
THEN 1 ELSE 0 END) AS medailles_argent, 
SUM(CASE WHEN m.couleur_medaille = 'Bronze' 
THEN 1 ELSE 0 END) AS medailles_bronze 
FROM MEDAILLE m JOIN PAYS p ON m.id_pays = p.id_pays 
GROUP BY p.nom_pays ORDER BY total_medailles
DESC LIMIT 5;
#-- Note : Pour voir les pays avec le moins de
#médailles, remplacer DESC par ASC.
```




Table: 5 records

|nom_pays       | total_medailles| medailles_or| medailles_argent| medailles_bronze|
|:--------------|---------------:|------------:|----------------:|----------------:|
|United States  |            2790|         1114|              895|              781|
|Germany        |             989|          312|              341|              336|
|United Kingdom |             867|          266|              302|              299|
|France         |             844|          256|              270|              318|
|Italy          |             711|          250|              223|              238|
Analyse des résultats : Les États-Unis sont le pays ayant gagné le plus de médailles au fil des temps. Ce qui est d’autant plus surprenant est qu’ils ont plus de deux fois le nombre de médailles que leur concurrent le plus proche (l’Allemagne). Cette requête évalue notre questionnement : quel est l’impact du PIB sur ce gain de médaille au fil du temps pour les États-Unis ?
En triant par ASC, plusieurs pays sont classés comme n’ayant eu qu’une seule médaille (en prenant en compte l'impact de notre nettoyage de base de données). Si nous décidions que la médaille de bronze a la valeur la plus faible, alors les pays suivants sont les "premiers derniers" : Maurice, Guyana, Barbados, Togo et Irak.
L’idée qui suit serait de faire une courbe pour que l’on puisse visualiser les médailles gagnées par les pays et leur PIB, pour voir s’il y a eu un piqué dans le PIB du pays lors de sa victoire.

\bigskip
\bigskip
Troisième Requête : 
Objectif : Sélectionner des sports qui nécessitent des investissements financiers importants (ex: le pentathlon moderne) et faire une étude sur les pays qui ont gagné le plus de médailles dans ces sports en relation avec leur PIB.


``` sql
#-- 1. Quels pays dominent le pentathlon moderne dans son ensemble ?
SELECT p.nom_pays, COUNT(m.id_medaille) AS nb_medailles
FROM MEDAILLE m
JOIN SPORT s ON m.id_sport = s.id_sport
JOIN PAYS p ON m.id_pays = p.id_pays
WHERE s.nom_sport LIKE 'Modern Pentathlon%'
GROUP BY p.nom_pays
ORDER BY nb_medailles DESC;
```




Table: Displaying records 1 - 10

|nom_pays       | nb_medailles|
|:--------------|------------:|
|Hungary        |           22|
|Sweden         |           21|
|United States  |            9|
|Italy          |            7|
|United Kingdom |            7|
|Russia         |            5|
|Finland        |            5|
|Lithuania      |            4|
|Poland         |            4|
|Germany        |            3|


``` sql
#-- 2. Ajout de la moyenne du PIB pour ces pays
SELECT p.nom_pays, COUNT(m.id_medaille) AS nb_medailles,
AVG(r.valeur_pib) AS pib_moyen
FROM MEDAILLE m
JOIN SPORT s ON m.id_sport = s.id_sport
JOIN PAYS p ON m.id_pays = p.id_pays
JOIN RELEVE_PIB r ON p.id_pays = r.id_pays
WHERE s.nom_sport LIKE 'Modern Pentathlon%'
GROUP BY p.nom_pays
ORDER BY nb_medailles DESC;
```




Table: Displaying records 1 - 10

|nom_pays       | nb_medailles| pib_moyen|
|:--------------|------------:|---------:|
|Hungary        |          308|  5516.494|
|Sweden         |          294| 12513.576|
|United States  |          126| 15808.786|
|Italy          |           98| 10895.706|
|United Kingdom |           98| 12045.911|
|Finland        |           70| 10749.420|
|Russia         |           70|  6221.824|
|Poland         |           56|  5311.373|
|Lithuania      |           56|  5155.468|
|France         |           42| 11585.329|
Analyse des résultats : Le pentathlon moderne est un des sports les plus coûteux (environ 13 580 $ pour débuter). Les résultats obtenus de cette requête montrent que des pays comme la Hongrie, la Suède et les États-Unis figurent parmi ceux ayant remporté le plus de médailles dans cette discipline. Cependant, on observe que les pays dominants ne sont pas systématiquement les plus riches en termes de PIB. Donc, même dans un sport nécessitant des investissements importants, la richesse économique ne constitue pas le seul facteur déterminant de la performance. Ainsi, cette analyse permet de nuancer l’hypothèse initiale selon laquelle un PIB élevé entraînerait automatiquement de meilleures performances sportives. Le lien entre richesse et succès olympique existe, mais il ne peut pas être considéré comme une relation directe et systématique.
Source: https://en.wikipedia.org/wiki/Modern_pentathlon 

\bigskip
\bigskip
Quatrième Requête : 
Objectif : Observer le lien entre le nombre et la couleur des médailles gagnées, et le PIB pour la France, l'Allemagne et les États-Unis sur la décennie 1910-1920. Dans un contexte de guerre. (D'ailleurs on pourrait dire de 1910-1950 avant le boom économique)

``` sql
SELECT p.nom_pays, COUNT(m.id_medaille) AS nb_medailles, 
SUM(m.couleur_medaille = 'Gold') AS or_, 
SUM(m.couleur_medaille = 'Silver') AS argent, 
SUM(m.couleur_medaille = 'Bronze') AS bronze, 
r.annee_pib, r.valeur_pib 
FROM pays AS p 
JOIN medaille AS m ON p.id_pays = m.id_pays AND m.annee_jo BETWEEN 1910 AND 1920 
JOIN releve_pib AS r ON p.id_pays = r.id_pays AND r.annee_pib BETWEEN 1910 AND 1920 
WHERE p.nom_pays IN ('France', 'Germany', 'United States') 
GROUP BY p.nom_pays, r.annee_pib, r.valeur_pib 
ORDER BY p.nom_pays, r.annee_pib;

```




Table: 6 records

|nom_pays      | nb_medailles| or_| argent| bronze| annee_pib| valeur_pib|
|:-------------|------------:|---:|------:|------:|---------:|----------:|
|France        |           55|  15|     24|     16|      1910|       2965|
|France        |           55|  15|     24|     16|      1920|       3227|
|Germany       |           25|   5|     13|      7|      1910|       3348|
|Germany       |           25|   5|     13|      7|      1920|       2796|
|United States |          159|  67|     46|     46|      1910|       4964|
|United States |          159|  67|     46|     46|      1920|       5552|

Analyse des résultats : On remarque qu’au cours de ces périodes de guerre, le pib des trois pays étudiés  est plutôt croissant avec des variations autour de 1000 points de pib, ce qui est plutôt élevé par rapport aux variations de pib d’autres pays. Le nombre de médailles gagnées  est également plus ou moins croissant au cours de la période et cela se remarque encore plus lorsqu'on compare par exemple les résultats des années 1910 à celles de 1920 par exemple
où la France a gagné près de 10 fois plus de médailles et près de 4 fois plus pour les USA.
\bigskip
\bigskip
Cinquième Requête : 
Objectif : Avoir toutes les informations (PIB et nombre de médailles) de la France sur toutes les années enregistrées pour observer l'impact sur notre propre pays. 


``` sql
#-- Partie PIB
SELECT p.*, r.* FROM `releve_pib` as r, pays as p 
WHERE p.nom_pays LIKE "France" AND p.id_pays = r.id_pays
ORDER BY `r`.`annee_pib` ASC;

```




Table: Displaying records 1 - 10

| id_pays|nom_pays | id_pib| annee_pib| valeur_pib| id_pays|
|-------:|:--------|------:|---------:|----------:|-------:|
|      36|France   |    503|      1880|       2120|      36|
|      36|France   |    497|      1890|       2376|      36|
|      36|France   |    495|      1900|       2876|      36|
|      36|France   |    493|      1910|       2965|      36|
|      36|France   |    504|      1920|       3227|      36|
|      36|France   |    492|      1930|       4532|      36|
|      36|France   |    500|      1940|       4042|      36|
|      36|France   |    496|      1950|       5186|      36|
|      36|France   |    498|      1960|       7398|      36|
|      36|France   |    494|      1970|      11410|      36|


``` sql
#-- Partie médailles
SELECT p.*, m.* FROM `medaille` as m, pays as p 
WHERE p.nom_pays LIKE "France" AND p.id_pays = m.id_pays
ORDER BY `m`.`annee_jo` ASC;

```




Table: Displaying records 1 - 10

| id_pays|nom_pays | id_medaille| annee_jo|couleur_medaille | id_pays| id_sport| id_unite|
|-------:|:--------|-----------:|--------:|:----------------|-------:|--------:|--------:|
|      36|France   |        6742|     1896|Silver           |      36|      648|        5|
|      36|France   |        7361|     1896|Gold             |      36|      227|        5|
|      36|France   |       10585|     1896|Gold             |      36|      648|        5|
|      36|France   |       12140|     1896|Silver           |      36|      700|        5|
|      36|France   |        5191|     1896|Silver           |      36|      227|        5|
|      36|France   |       14586|     1896|Silver           |      36|      248|        5|
|      36|France   |        9908|     1896|Bronze           |      36|      238|        5|
|      36|France   |        6741|     1896|Bronze           |      36|      465|        5|
|      36|France   |       10584|     1896|Gold             |      36|      596|        5|
|      36|France   |        6743|     1896|Gold             |      36|      454|        5|


``` sql
#-- Alternative (avec somme des médailles)
SELECT m.annee_jo, COUNT(m.id_medaille) AS nb_medailles 
FROM `medaille` as m, pays as p 
WHERE p.nom_pays LIKE "France" AND p.id_pays = m.id_pays 
GROUP BY m.annee_jo ORDER BY `nb_medailles` ASC;

```




Table: Displaying records 1 - 10

| annee_jo| nb_medailles|
|--------:|------------:|
|     1904|            1|
|     1994|            5|
|     1998|            8|
|     1960|            8|
|     2006|            9|
|     1976|           10|
|     2002|           11|
|     1896|           11|
|     2010|           11|
|     1912|           14|


``` sql
#-- Les deux parties jointes
SELECT p.nom_pays, m.annee_jo, m.couleur_medaille, r.annee_pib, r.valeur_pib
FROM pays AS p
JOIN medaille AS m    ON p.id_pays = m.id_pays
JOIN releve_pib AS r  ON p.id_pays = r.id_pays
    AND m.annee_jo BETWEEN r.annee_pib AND (r.annee_pib + 9)
WHERE p.nom_pays LIKE 'France'
ORDER BY m.annee_jo ASC; 

```




Table: Displaying records 1 - 10

|nom_pays | annee_jo|couleur_medaille | annee_pib| valeur_pib|
|:--------|--------:|:----------------|---------:|----------:|
|France   |     1896|Gold             |      1890|       2376|
|France   |     1896|Gold             |      1890|       2376|
|France   |     1896|Gold             |      1890|       2376|
|France   |     1896|Bronze           |      1890|       2376|
|France   |     1896|Silver           |      1890|       2376|
|France   |     1896|Gold             |      1890|       2376|
|France   |     1896|Bronze           |      1890|       2376|
|France   |     1896|Gold             |      1890|       2376|
|France   |     1896|Silver           |      1890|       2376|
|France   |     1896|Silver           |      1890|       2376|
Analyse des résultats : On observe que le PIB de la France est constamment supérieur à 2000, plus ou moins croissant continuellement, et que ce pays a gagné des médailles lors de presque tous les jeux olympiques avec le plus grand total à 79 en 1900.
\bigskip
\bigskip
Sixième requête : 
Objectif : Déterminer quelle catégorie de sport remporte le plus de médailles, puis quel sport spécifique donne le plus de médailles dans le monde depuis 2014 (pour des raisons de cohérence des données récentes et du coût potentiel du matériel).


``` sql
#-- Par catégorie
SELECT u.categorie, COUNT(*) AS total_medailles FROM MEDAILLE m 
JOIN UNITE_SPORTIVE u ON m.id_unite = u.id_unite 
WHERE m.annee_jo >= 2014 
GROUP BY u.categorie ORDER BY total_medailles DESC;

```




Table: 2 records

|categorie  | total_medailles|
|:----------|---------------:|
|individual |             885|
|team       |             312|


``` sql
#-- Par sport spécifique
SELECT s.nom_sport, COUNT(*) AS total_medailles FROM MEDAILLE m 
JOIN SPORT s ON m.id_sport = s.id_sport 
JOIN UNITE_SPORTIVE u ON m.id_unite = u.id_unite 
WHERE m.annee_jo >= 2014 
GROUP BY s.nom_sport ORDER BY total_medailles DESC LIMIT 10;

```




Table: Displaying records 1 - 10

|nom_sport                               | total_medailles|
|:---------------------------------------|---------------:|
|Boxing Women's Lightweight              |               4|
|Canoeing Men's Kayak Singles 200 metres |               4|
|Taekwondo Men's Featherweight           |               4|
|Judo Women's Half-Middleweight          |               4|
|Boxing Women's Middleweight             |               4|
|Boxing Men's Light-Heavyweight          |               4|
|Wrestling Women's Heavyweight Freestyle |               4|
|Boxing Women's Flyweight                |               4|
|Judo Women's Lightweight                |               4|
|Alpine Skiing Men's Super G             |               4|
Analyse des résultats : Concernant les catégories, les résultats sont clairs : ce sont les sportifs individuels qui rapportent le plus de médailles à un pays. Ceci rentre dans notre nettoyage de données, car même si théoriquement un sport de groupe génère plus de médailles (une par joueur), le pays remporte une seule victoire. Ainsi grâce à notre base on observe bien que ce sont les sports individuels qui rapportent le plus de victoires ou de médailles aux pays.
Concernant le sport spécifique, d’après les résultats ce sont souvent les sports d’arts martiaux qui remportent le plus de médailles. Ceci est dû à deux choses : premièrement, ils sont souvent séparés en catégories de poids (entre 2 et 6 selon le sport et le genre). 
Deuxièmement, les arts martiaux donnent typiquement 4 médailles pour une catégorie (une or, une argent, et deux bronzes).




# Matériel et Méthodes

Afin de faciliter les échanges tout au long du projet nous avons utilisé Google Docs avec un dossier partagé permettant à chaque membre du groupe d’avancer sur sa partie de manière collaborative.
Pour la communication en temps réel nous avons également utilisé whatsapp ainsi que des emails pour partager les avancées et les différentes modifications.
\bigskip
Pour la gestion et la préparation des données, nous avons également utilisé:
Le logiciel Excel qui nous a permis de supprimer les colonnes inutiles, de nettoyer
les données comme évoqué dans la partie sur l'importation des données et de créer différentes feuilles correspondant aux tables.
Le langage Python a également été utilisé pour faciliter certaines opérations de traitement et de manipulation des données. 
Grâce à l'outil open-source MOCODO, nous avons pu créer le Modèle Conceptuel
de données (MCD). Et ensuite avec l'application MAMP et LAMP, via l'interface Php-
MyAdmin, nous avons créé le Modèle Organisationnel de Données (MOD) et manipulé nos données pour réaliser les requêtes nécessaires à l'analyse.
Nous avons ensuite utilisé le logiciel R, à travers son interface RStudio, pour
effectuer des analyses statistiques, produire des graphiques, établir une connexion
directe avec notre base de données, et générer un rapport complet au format PDF
à l'aide de R Markdown.
Par ailleurs, des outils d’intelligence artificielle tels que ChatGPT, Gemini et Claude ont été utilisés pour la correction orthographique ainsi que pour l’amélioration rédactionnelle. Nous précisons que nous ne leur avons pas demandé de générer directement du texte : il s’agit de nos propres productions, qui ont simplement été corrigées et améliorées. Ces outils nous ont également aidés à résoudre nos bugs, corriger des erreurs de code et réaliser des graphiques. 
Enfin l’outil tables generator qui a été utilisé pour faciliter la mise en forme et la présentation des tableaux dans le rapport.



# Analyse Exploratoire des Données
Avant d'aborder les tests statistiques entre les variables étudiées, nous avons réalisé quelques courbes permettant de d'avoir une idée visuelle de la répartition des données, c'est à dire comment elles se comportent et surtout si elles se comportent de façon similaire. Nous faisons remarquer l'utilisation de l'intelligence artificielle (Claude,Chatgpt) pour corriger certains problèmes rencontrés lors de la réalisation des courbes. 

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-16-1.pdf)<!-- --> 
Analyse: On observe qu'avec le temps le minimum de pib des pays augmente, tout comme les moyennes mais surtout les valeurs maximales.
L'étendue également a connu une variation positive tout au long de la période.


![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-17-1.pdf)<!-- --> 
On observe une variation fréquente de l'étendue avec des valeurs maximales plus ou moins aléatoires. La moyenne reste toute fois en dessous de 20 pendant toute la période et ne connait pas de grande variations.




![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-18-1.pdf)<!-- --> 



![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-19-1.pdf)<!-- --> 

![](scdon2-UPV-report-template_files/figure-latex/unnamed-chunk-20-1.pdf)<!-- --> 

L'observation des courbes de quelques pays permet de confirmer l'absence de corrélation entre le pib et le nombre de médailles gagnées. En effet on remarque que les courbes n'ont pas la même allure.


# Inférence statistique et modélisation
## Tests statistiques


1.Description des variables:
\bigskip
Le jeu de données utilisé dans cette étude est composé de quatre variables principales.

La variable nom_pays: Il s’agit d’une variable qualitative nominale, car elle permet d’identifier les pays sans notion d’ordre.

La variable annee_pib par habitant :Il s’agit d’une variable quantitative discrète, exprimée en années.

La variable valeur_pib :Il s’agit d’une variable quantitative continue, car elle peut prendre un grand nombre de valeurs numériques.

Enfin, la variable nb_medailles:Il s’agit d’une variable quantitative discrète, car elle correspond à un comptage (valeurs entières).

2. Calcul de la corrélation 
\bigskip
La corrélation entre le PIB et le nombre de médailles a d’abord été calculée dans LibreOffice à l’aide de la formule suivante :
=COEFFICIENT.CORRELATION(C2:C1611 ; D2:D1611)
Cette formule permet de mesurer le lien linéaire entre les deux variables.
\bigskip


 3. Régression linéaire
Une première estimation de la régression linéaire a été réalisée à l’aide des fonctions :
=PENTE(D2:D1611 ; C2:C1611)
=ORDONNEE.ORIGINE(D2:D1611 ; C2:C1611)

Ces formules permettent d’obtenir respectivement la pente et l’ordonnée à l’origine de la droite de régression.

4. Analyse sous R
\bigskip
Les données ont ensuite été importées dans le logiciel R afin de confirmer les résultats et d’obtenir une analyse statistique plus complète.
PIB.medailles <- read.csv("Data/PIB-medailles.csv")

Calcul de la corrélation :
cor(PIB.medailles$valeur_pib, PIB.medailles$nb_medailles)
\bigskip

\bigskip
![calcul de corrélation.](images/corrélation.png){#MOD width="10cm" height="1cm"}

\bigskip
\bigskip
Régression linéaire :

modele <- lm(nb_medailles ~ valeur_pib, data = PIB.medailles)

summary(modele)
\bigskip

\bigskip
![Regression linéaire.](images/regression lineaire.png){#MOD width="12cm" height="6cm"}
\bigskip

Analyse statistique

Afin d’étudier la relation entre le produit intérieur brut (PIB) et le nombre de médailles, nous avons réalisé une analyse de corrélation ainsi qu’une régression linéaire à l’aide du logiciel R.
Le coefficient de corrélation obtenu est de 0,19, ce qui indique une relation positive mais faible entre ces deux variables.
La régression linéaire met en évidence une pente de 0,000128, ce qui signifie que l’augmentation du PIB entraîne une augmentation très limitée du nombre de médailles.
La p-value associée est extrêmement faible (3.10e-15), ce qui indique que la relation observée est statistiquement significative. Toutefois, le coefficient de détermination R² est de 0,038, ce qui signifie que le PIB n’explique qu’environ 3,8% de la variabilité du nombre de médailles.
Ces résultats montrent que bien qu’un lien existe entre richesse économique et performance sportive celui-ci reste très limité. D’autres facteurs, tels que la politique sportive, la culture ou l’histoire des pays, jouent probablement un rôle plus important.
\bigskip

\bigskip
![Nuage de points.](images/nuage de points.png){#MOD width="12cm" height="7cm"}
\bigskip
\bigskip
\bigskip


Un nuage de points a été aussi réalisé afin de visualiser la relation entre le PIB et la médaille.
Le graphique met en évidence une forte dispersion des données, avec une concentration importante de points autour de faibles valeurs de médailles.
On observe que certains pays ayant un PIB élevé n’obtiennent pas nécessairement un grand nombre de médailles ce qui confirme que la relation entre c’est deux variables et faible 
ce résultat est cohérent avec les analyses précédentes,notamment la corrélation faible et la régression linéaire qui montrent que le PIB n’explique qu’une faible part des 

5. Problèmes rencontrés et corrections
\bigskip
Plusieurs erreurs ont été rencontrées lors du traitement des données :
Erreur de type “x doit être numérique” dans R
 → causée par le fait que la variable valeur_pib était stockée sous forme de texte.
 → corrigée en convertissant les valeurs en format numérique après remplacement des virgules par des points.
PIB.medailles$valeur_pib <- as.numeric(gsub(",", ".", PIB.medailles$valeur_pib))


## Clustering ORANGE


Afin de visualiser et d'explorer la relation entre le niveau de vie économique et les performances olympiques, une démarche de classification non supervisée (clustering) a été mise en œuvre sous Orange Data Mining. Au préalable, les données ont été agrégées afin d'obtenir, pour chaque pays, le nombre total de médailles remportées et la moyenne de son Produit Intérieur Brut par habitant (PIB/hab) sur la période étudiée. Les deux variables quantitatives présentant des ordres de grandeur très différents, les données ont été centrées et réduites en amont (Standardisation). Les résultats de l'algorithme des K-moyennes (K-Means) ont ensuite été projetés sur un nuage de points (Scatter Plot).
Voici nos deux résultats obtenus : 


![K2 Clustering Pays.](images/k2ClusteringMedailles.png){#K2 width="15cm" height="10cm"}



















Afin d'établir une typologie économique des disciplines sportives, nous avons appliqué un algorithme de classification non supervisée K-Means k = 3. Les deux variables étudiées (le volume historique de médailles distribuées et le PIB moyen des nations victorieuses) ont été préalablement centrées et réduites (standardisation) afin de ne pas biaiser le calcul des distances.
La partition en trois clusters met en évidence une structure claire des épreuves olympiques :
Le Cluster C3 (Centre-Haut) : Ce groupe se caractérise par un volume massif de médailles (épreuves historiques comme l'Athlétisme ou la Natation). Son PIB, centré sur la moyenne, indique une très forte diversité économique des vainqueurs. Nécessitant peu d'infrastructures coûteuses, ces sports sont remportés aussi bien par des superpuissances que par des nations en développement.
Le Cluster C2 (Bas-Droite) : Ce cluster regroupe les épreuves (Sports d'hiver, Équitation, Voile) où le PIB moyen des vainqueurs est le plus élevé de notre échantillon. Si nos données ne permettent pas de prouver une causalité stricte, ce positionnement exclusif permet de formuler l'hypothèse d'une barrière financière à l'entrée : ces disciplines exigent possiblement des équipements ou des infrastructures que seules les nations à fort revenu parviennent à entretenir à un niveau compétitif.
Le Cluster C1 (Bas-Gauche) : Situé sous la moyenne économique et avec un plus faible volume de médailles par épreuve, ce groupe contient de nombreux sports de combat (Judo, Boxe) et des épreuves féminines. Factuellement, la richesse moyenne des nations dominant ces épreuves est plus faible. Toutefois, il est fortement probable que l'absence des indicateurs macroéconomiques de l'URSS et de la RDA tire mathématiquement cette moyenne vers le bas. Ce biais d'attrition doit être considéré avant de tirer des conclusions définitives sur l'accessibilité de ces sports.








![K4 Clustering Pays.](images/k4ClusteringMedailles.png){#K4 width="15cm" height="10cm"}

























Afin d'affiner l'analyse de cette forte dispersion, un second modèle a été généré en autorisant k=4 clusters. On observe que le cluster C1 initial reste stable, confirmant la robustesse de ce groupe de pays à faible PIB/hab et faible palmarès. En revanche, le précédent cluster C2 se scinde désormais en trois profils distincts :
Le cluster C2 isole de manière stricte les États-Unis. Ce point se distingue comme une valeur extrême (outlier) du jeu de données, combinant un PIB par habitant élevé et un total de médailles très largement supérieur au reste de l'échantillon.
Le cluster C3 rassemble un groupe de nations (situées dans la partie supérieure du graphique) se caractérisant par un cumul de médailles très important, tout en présentant un PIB par habitant moyen à modérément fort.
Le cluster C4 met en évidence une dynamique différente : il regroupe des pays étirés sur la droite de l'axe des abscisses. Factuellement, ces pays affichent un PIB par habitant très élevé, mais un total de médailles comparativement faible.

Ces résultats nous donnent de nouvelles pistes pour répondre à notre problématique. Si une part importante des médailles semble concentrée parmi des pays disposant d'une certaine solidité économique, la présence du cluster C4 démontre qu'un PIB par habitant très élevé n'est pas strictement proportionnel au succès olympique.
Face à ce constat, on peut émettre l'hypothèse que l'utilisation exclusive du PIB par habitant, bien qu'excellente pour mesurer le niveau de vie, omet une variable potentiellement déterminante : le poids démographique du pays. En effet, un pays très riche mais peu peuplé dispose mathématiquement d'un vivier d'athlètes plus restreint. De plus, d'autres variables non quantifiées dans notre modèle actuel (comme l'histoire de la nation ou les politiques d'État spécifiques au sport) pourraient expliquer la position très hétérogène des pays du cluster C3.







![K3 Clustering Event Sport.](images/k3ClusteringSport.png){#k3 width="15cm" height="10cm"}





















Afin d'établir une typologie économique des disciplines sportives, nous avons appliqué un algorithme de classification non supervisée K-Means k = 3. Les deux variables étudiées (le volume historique de médailles distribuées et le PIB moyen des nations victorieuses) ont été préalablement centrées et réduites (standardisation) afin de ne pas biaiser le calcul des distances.
La partition en trois clusters met en évidence une structure claire des épreuves olympiques :
Le Cluster C3 (Centre-Haut) : Ce groupe se caractérise par un volume massif de médailles (épreuves historiques comme l'Athlétisme ou la Natation). Son PIB, centré sur la moyenne, indique une très forte diversité économique des vainqueurs. Nécessitant peu d'infrastructures coûteuses, ces sports sont remportés aussi bien par des superpuissances que par des nations en développement.
Le Cluster C2 (Bas-Droite) : Ce cluster regroupe les épreuves (Sports d'hiver, Équitation, Voile) où le PIB moyen des vainqueurs est le plus élevé de notre échantillon. Si nos données ne permettent pas de prouver une causalité stricte, ce positionnement exclusif permet de formuler l'hypothèse d'une barrière financière à l'entrée : ces disciplines exigent possiblement des équipements ou des infrastructures que seules les nations à fort revenu parviennent à entretenir à un niveau compétitif.
Le Cluster C1 (Bas-Gauche) : Situé sous la moyenne économique et avec un plus faible volume de médailles par épreuve, ce groupe contient de nombreux sports de combat (Judo, Boxe) et des épreuves féminines. Factuellement, la richesse moyenne des nations dominant ces épreuves est plus faible. Toutefois, il est fortement probable que l'absence des indicateurs macroéconomiques de l'URSS et de la RDA tire mathématiquement cette moyenne vers le bas. Ce biais d'attrition doit être considéré avant de tirer des conclusions définitives sur l'accessibilité de ces sports.




# Discussion

L’objectif de notre analyse visait à déterminer dans quelle mesure le pib d'un pays influence ses performances aux Jeux olympiques.
Premièrement, les résultats statistiques montrent l’existence d'une relation positive mais faible entre pib et nombre de médailles. En effet, le coefficient de corrélation calculé est de 0,19 ce qui traduit un lien peu marqué entre ces deux variables. Aussi, la régression linéaire met en évidence une pente très faible ainsi qu’un coefficient de R² de seulement 0,038 justifiant que le PIB n’explique qu’une faible influence sur la variation du nombre de médailles. Ces résultats suggèrent que contrairement à l'hypothèse initiale, la richesse économique d'un pays ne suffit pas à expliquer les performances sportives.

De plus, lors du clustering entre la valeur moyenne du PIB par pays et le total des médailles gagnées, on observe que plusieurs pays ayant un PIB moyen élevé ont un gain de médailles faible. Ce qui va à l'inverse de notre hypothèse selon laquelle le PIB a un impact sur le gain de médaille.
Lors du clustering entre le PIB moyen et le nombre de médailles gagnées dans les sports spécifiques, on observe une tendance de sports gagnés par des PIB plus élevés que la moyenne. Ceci révèle que certains sports ont potentiellement un coût plus élevé pour entraîner les athlètes. 
Ainsi, on peut énoncer l'hypothèse selon laquelle le gain de médaille aux JO est un phénomène multifactoriel.

# Conclusion et perspectives {.label:ccl}

Au terme de cette étude, nos analyses démontrent que le Produit Intérieur Brut (PIB) ne peut être considéré comme l'unique facteur explicatif, ni même le principal déterminant, de la réussite olympique globale. Si la puissance économique constitue indéniablement un seuil d'accès pour certaines disciplines nécessitant des infrastructures lourdes, le gain de médailles s'affirme comme un phénomène fondamentalement multifactoriel. 

Recommandation au commanditaire: Au vu de ces résultats, nous recommandons de ne pas baser les stratégies d'investissement ou les modèles prédictifs de performance sur le seul indicateur macroéconomique du PIB. Une approche holistique, intégrant d'autres indicateurs, est indispensable pour modéliser le succès olympique de manière fiable.

Afin de pallier les limites de notre modèle actuel et d'approfondir notre problématique, plusieurs axes d'amélioration peuvent être envisagés :

Perspectives à court terme :

Il serait pertinent de restructurer la base de données pour séparer strictement les Jeux d'été et d'hiver, les dynamiques économiques et géographiques de ces deux événements étant radicalement différentes. De plus le passage d'une analyse par épreuve spécifique (Event) à une analyse par macro-catégories (ex: sports de combat, sports collectifs, sports de précision) permettrait de lisser la variance et de faire ressortir des tendances économiques plus nettes.

Perspectives à long terme :
Un travail de fond sur le sourcing des données serait nécessaire pour estimer et intégrer les valeurs manquantes historiques. De plus remplacer nos hypothèses par des données chiffrées sur le coût monétaire réel de la pratique par sport (coût de l'équipement, coût de formation).
Finalement ajouter l'âge moyen de la population du pays ainsi que la durée de carrière moyenne (coût physique) par discipline. Cela permettrait de croiser la viabilité économique avec le "vivier" démographique réel d'une nation. 

La réalisation de ce projet nous a confrontés à plusieurs défis techniques et méthodologiques. Premièrement la granularité temporelle (Jointure JO / Décennie) : L'alignement de cycles quadriennaux (Jeux Olympiques) avec des relevés économiques décennaux (PIB) a posé un défi logique majeur en SQL. Il a fallu concevoir des clés de jointure par périodes pour pouvoir lier les années des Jeux Olympiques avec celles des PIB.
Deuxièmement, le biais d'attrition historique (Absence de l'URSS et de la RDA) : Le manque de données macroéconomiques fiables pour les pays du bloc de l'Est pendant la Guerre Froide a constitué un obstacle important. Cette absence nous a obligés à adapter notre analyse pour tenir compte de la surreprésentation mécanique des pays occidentaux dans nos clusters.
Finalement la base de données initiale présentait un bruit statistique important. Le travail de nettoyage (gestion des données manquantes, harmonisation des chaînes de caractères pour les noms de pays et de sports) a représenté une part très chronophage, mais indispensable, pour garantir la validité de nos modèles.



# Annexes {-}

1. Requêtes SQL


Premier objectif : Obtenir le PIB de tous les pays pour une année donnée existante (ex: 2000) pour avoir un aperçu global des disparités.

Table: Displaying records 1 - 10

|nom_pays             | annee_pib| valeur_pib|
|:--------------------|---------:|----------:|
|Afghanistan          |      2000|     565.00|
|United Arab Emirates |      2000|  107206.46|
|Argentina            |      2000|   14924.37|
|Armenia              |      2000|    2918.56|
|Australia            |      2000|   35244.50|
|Austria              |      2000|   38812.05|
|Burundi              |      2000|     713.27|
|Belgium              |      2000|   37253.47|
|Bulgaria             |      2000|    8958.09|
|Bahrain              |      2000|   44791.52|
Analyse des résultats : On observe des écarts importants en 2000 entre les pays, avec certains ayant un PIB très élevé comme les Émirats Arabes Unis (107206.46) tandis que d’autres présentent des valeurs beaucoup plus faibles comme l’Afghanistan avec un PIB de 565 pour la même période.

Deuxième Objectif : Observer le pays ayant remporté le plus de médailles féminines et son PIB associé, d'abord pour les JO avant 1920, puis pour une année récente (2016).
-- Pour les JO avant 1920

Table: 3 records

|nom_pays       | AVG(releve_pib.valeur_pib)| nombre|
|:--------------|--------------------------:|------:|
|United Kingdom |                    4147.25|     64|
|United States  |                    3907.75|     44|
|Germany        |                    2688.00|     12|

Analyse des résultats : Les pays avec le plus de médailles féminines sont le Royaume-Uni (64 médailles) avec un PIB/habitant moyen de 4147, les États-Unis (44 médailles) avec un PIB/habitant moyen de 3907 et l’Allemagne (12 médailles) avec un PIB/habitant moyen de 2688

Table: 3 records

|nom_pays      | AVG(releve_pib.valeur_pib)| nombre|
|:-------------|--------------------------:|------:|
|United States |                   49372.83|     61|
|China         |                    9525.82|     41|
|Russia        |                   23107.79|     29|
Analyse des résultats : Les pays avec le plus de médailles féminines sont les Etats-Unis (61 médailles) avec un PIB/habitant de 49372, la Chine (41 médailles) avec un PIB/habitant de 9525 et la Russie (29 médailles) avec un PIB/habitant de 23107

Analyse globale : On remarque que les deux pays avec le plus de médailles féminines sont des pays avec des PIB/habitant élevés, de plus, ces deux pays ont le plus grand PIB/habitant parmi les trois pays ayant le plus de médailles féminines à leurs époques respectives. On peut faire l'hypothèse qu’il y a peut-être une corrélation entre pib et le nombre de médailles gagnées dans les sports féminins (pour pousser cette analyse on pourrait faire un nuage de points pour essayer d’observer ou non ce phénomène).


\vspace{3em}


