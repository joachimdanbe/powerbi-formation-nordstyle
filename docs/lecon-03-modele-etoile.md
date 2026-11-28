# Leçon 3 : modélisation, le schéma en étoile

**Objectif.** Passer d'une table à plat à un modèle avec une table de faits, des dimensions et une table de dates.

## Le modèle

| Table | Rôle | Lignes |
|---|---|---|
| Ventes | faits | 47 425 |
| Produits | dimension | 189 |
| Clients | dimension | 600 |
| Magasins | dimension | 10 |
| Dates | dimension (créée en DAX) | 1 096 |

Les quatre relations vont de la dimension vers Ventes, en un à plusieurs, avec un filtre dans un seul sens. J'ai désactivé la détection automatique des relations et la date/heure automatique dans les options du fichier, pour garder la main.

![Modèle en étoile](images/l3_modele_etoile.png)

La table de dates est créée avec `CALENDAR(DATE(2023, 1, 1), DATE(2025, 12, 31))`. Je l'ai marquée comme table de dates et reliée à `Ventes[Date]`. Le détail des colonnes est dans `dax/mesures.dax`.

## Ce que j'ai vérifié

- Le CA 2024 du nouveau modèle vaut 1 628 615,72 €, exactement le chiffre de la leçon 1. C'est mon contrôle que les relations sont bonnes.
- Le CA total sur 3 ans est de 4 886 577 €, et le total ne change pas quand je le découpe par région du magasin ou par région du client.
- Les deux découpages donnent des résultats très différents. Seules 17 % des ventes se font dans la région du client. Les Hauts-de-France font 478 K€ de CA par magasin et 897 K€ par client. J'ai donc renommé les colonnes `Région Magasin` et `Région Client`, pour ne pas les confondre.

## Les pièges

- Dans mon premier graphique, les mois s'affichaient dans l'ordre alphabétique (août en premier). `Mois` est du texte : il faut le trier avec la colonne `N° Mois` (*Sort by column*).
- `Année` porte un Σ, donc Power BI peut additionner les années (2023 + 2024 = 4 047). La parade est de la passer en *Don't summarize*.
- J'ai masqué les clés techniques de `Ventes` et laissé visibles celles des dimensions. On filtre toujours à partir des dimensions : une clé de la table de faits ne filtre pas la dimension.
