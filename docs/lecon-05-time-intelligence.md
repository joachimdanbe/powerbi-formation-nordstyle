# Leçon 5 : DAX, Time Intelligence

**Objectif.** Calculer des cumuls, comparer avec l'année précédente et lisser les ventes avec une moyenne mobile, dans une page « Suivi de Performance ».

## La page

CA cumulé depuis janvier, CA mensuel et moyenne mobile sur 3 mois, une matrice des évolutions année sur année en vert et rouge, un visuel KPI qui compare le cumul à celui de l'an dernier, et des segments Année et Mois. Les mesures sont dans `dax/mesures.dax`.

![Page Suivi de Performance](images/l5_suivi_performance.png)

## Ce que les données disent

- Le CA augmente de 25 917 € en 2024 (+1,6 %) et de 26 647 € en 2025 (+1,6 %).
- En 2024, octobre progresse le plus (+17,6 %) et juillet recule le plus (−12,1 %). En 2025, c'est janvier (+10,1 %) et mars (−13,8 %).
- Décembre fait partie des mois qui vendent le plus (170 K€ en 2024), mais il recule de 6,6 % par rapport à 2023. Le niveau et l'évolution ne disent pas la même chose.
- En 2025, le cumul démarre à +10,1 % en janvier, passe sous celui de 2024 de mars à juin, repasse devant en juillet et finit à +1,6 %.

## Les pièges

- L'autocomplétion a remplacé `TOTALQTD` par `DATESQTD`, qui n'accepte qu'un argument. Je relis le nom de la fonction avant de valider.
- Mon `Evolution CA %` affichait « 0.0 » partout : la mesure n'était pas au format pourcentage. Je ne pouvais pas classer les mois.
- En 2023, `Evolution CA` affichait le CA total. En DAX, un vide compte pour 0 dans une soustraction. J'ai ajouté un test : si l'année précédente est vide, la mesure est vide.
- Ma moyenne mobile affichait 132 400 € en janvier et en février 2023, au lieu d'un vide. La fenêtre de 3 mois commençait avant le début de la table de dates et était ramenée au 1er janvier. Je compare maintenant le début de la fenêtre à la première date du calendrier. Ma formule semblait juste ailleurs : le défaut était au bord du calendrier.
- Sans année sélectionnée dans le segment, les trois années se mélangent et l'évolution passe à +54 %, un chiffre faux. Le segment Année est maintenant à choix unique.
- Le segment Mois filtrait aussi mes graphiques. *Edit interactions* permet de l'en empêcher, visuel par visuel.
