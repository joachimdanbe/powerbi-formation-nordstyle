# Formation Power BI : le cas NordStyle

Je suis un programme de formation Power BI en 10 leçons, de 3 heures chacune. J'ai conçu ce programme moi-même. Ce dépôt garde ce que je produis au fil des leçons : les rapports, les mesures DAX et mes notes.

Je suis le programme avec Claude (Anthropic), qui joue le rôle du formateur. Il me donne les consignes étape par étape et vérifie mes résultats sur les données. Je construis les rapports moi-même dans Power BI Desktop. Les notes de ce dépôt ont été rédigées avec son aide.

[à compléter : une ou deux phrases sur pourquoi je fais cette formation et ce que j'en attends]

## Le scénario

NordStyle est une chaîne de magasins de vêtements et d'accessoires. Elle compte 10 magasins répartis sur 6 régions françaises, avec des ventes de 2023 à 2025. L'entreprise et les données sont synthétiques, générées pour la formation. Les fichiers Excel ne sont pas dans ce dépôt.

## Où j'en suis

Leçons 1 à 5 terminées. Les leçons 6 à 10 viennent ensuite.

1. Découverte de l'interface : un rapport d'une page avec une carte, un histogramme, une courbe et un segment.
2. Power Query : nettoyer un fichier de ventes volontairement abîmé, ajouter le deuxième trimestre, fusionner avec une table de référence.
3. Modélisation : un schéma en étoile et une table de dates créée en DAX.
4. DAX, les fondamentaux : 10 mesures métier.
5. DAX, Time Intelligence : cumuls, comparaison avec l'année précédente, moyenne mobile.

À venir : visualisations et storytelling, interactivité, publication et sécurité, projet fil rouge, test final.

## Contenu du dépôt

- `rapports/` : un fichier `.pbix` par leçon (L1 à L5).
- `dax/mesures.dax` : toutes les colonnes et mesures DAX écrites jusqu'ici.
- `docs/` : une note par leçon, avec une capture d'écran.

Les données sont déjà chargées dans les fichiers `.pbix`, donc on peut les ouvrir avec Power BI Desktop sans les fichiers Excel. Actualiser les données ne fonctionnera pas : les chemins pointent vers mon ordinateur.

## Ce que j'ai retenu jusqu'ici

Les erreurs m'ont plus appris que les réussites, et elles sont dans les notes. Une apostrophe qui n'était pas la même dans deux tables a fait perdre 1 388 ventes sur 10 329 dans une fusion. Un nombre de commandes calculé avec `COUNTROWS` donnait 47 425 au lieu de 27 117. Une moyenne mobile affichait une valeur en janvier 2023, alors qu'il manquait des mois pour la calculer.
