# Leçon 1 : découverte de l'interface

**Objectif.** Me repérer dans Power BI Desktop et produire un premier rapport.

## Ce que j'ai fait

J'ai connecté `Lecon01_ventes_retail.xlsx` : 15 792 lignes de ventes de 2024, déjà propres. Je les ai chargées sans transformation. Sur une page, j'ai mis une carte du chiffre d'affaires, un histogramme du CA par catégorie, une courbe du CA par mois et un segment par région.

![Rapport de la leçon 1](images/l1_rapport.png)

## Ce que les données disent

- Le CA 2024 est de 1 628 615,72 €.
- Vêtements Femme est la première catégorie (377 K€), Enfant la dernière (187 K€).
- Novembre est le meilleur mois (176 K€), avril le plus faible (111 K€). Janvier et juin ont des pics plus petits, probablement les soldes.
- La région Provence-Alpes-Côte d'Azur a le plus gros CA (334 K€), devant l'Occitanie (332 K€).

## Ce qui m'a fait perdre du temps

Mon premier histogramme affichait « Count of Catégorie by Montant », avec des milliers de barres. J'avais mis Montant sur l'axe et la catégorie dans les valeurs. Dans un graphique en colonnes, l'axe X reçoit la dimension (la catégorie) et l'axe Y la mesure (le montant). Dans un graphique en barres horizontales, c'est l'inverse.

Le Σ devant une colonne veut dire que Power BI peut l'additionner, pas qu'il le faut. Additionner des remises en pourcentage ne veut rien dire : il faut une moyenne. Changer l'agrégation de `Remise (%)` dans la Table view faisait planter Power BI sur « Working on it ». Je n'ai pas résolu ça. Je choisis l'agrégation directement dans le visuel, et la leçon 4 remplace tout cela par des mesures DAX.
