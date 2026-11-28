# Leçon 2 : Power Query, nettoyer et combiner

**Objectif.** Transformer un fichier de ventes volontairement abîmé en une table fiable, puis la combiner avec deux autres sources.

## Le fichier de départ

`Lecon02_ventes_sales_brutes.xlsx` : 9 381 lignes. Les anomalies que j'ai trouvées :

- 3 formats de date mélangés (`2024-09-24`, `03/09/2024`, `22-Oct-2024`)
- 19 écritures différentes pour 6 régions (casse, espaces)
- 66 doublons exacts, et beaucoup plus une fois le texte et les dates uniformisés
- 110 prix unitaires négatifs
- des cases vides : 424 régions, 435 catégories, 440 quantités, 426 prix

![Étapes appliquées dans Power Query](images/l2_etapes_power_query.png)

## Les décisions

- **Dates.** Conversion avec *Using Locale* en anglais britannique, pour que le résultat ne dépende pas des réglages de l'ordinateur. Vérifié sur deux commandes connues (le 3 septembre, pas le 9 mars).
- **Prix négatifs.** Valeur absolue. Le montant de ces lignes était positif, donc le signe était une faute de frappe.
- **Régions vides.** Déduites de la ville, qui est toujours renseignée.
- **Catégories vides.** Remplacées par « Non renseignée ». On ne peut pas les déduire : « Pantalons » existe chez Femme et chez Homme.
- **Quantité et prix vides.** Recalculés à partir du montant, avec `Montant = Quantité × Prix × (1 − Remise)`. Il reste 16 lignes où les deux manquent ensemble. Je les garde : elles pèsent 1 423 € de CA réel, et je préfère un vide à une valeur inventée.
- **Doublons.** Supprimés à la fin, sur la clé `ID Commande + ID Produit` : 9 381 lignes avant, 8 686 après.
- **Append.** Le fichier brut contient déjà 1 966 lignes du deuxième trimestre, l'export officiel en a 3 602. J'ai retiré le T2 du brut avant d'ajouter l'export : 6 727 + 3 602 = 10 329 lignes.
- **Merge.** Les ventes n'ont pas d'identifiant client. J'ai fusionné sur la région, avec une table `Clients par Région` de 6 lignes (nombre de clients et âge moyen). C'est surtout un exercice : cela ne relie pas un client à ses achats.

Deux colonnes personnalisées (M) pour reconstituer la quantité et le prix :

```
if [Quantité] = null
then Number.Round([Montant] / ([Prix Unitaire] * (1 - [#"Remise (%)"] / 100)), 0)
else [Quantité]
```

```
if [Prix Unitaire] = null
then Number.Round([Montant] / ([Quantité corrigée] * (1 - [#"Remise (%)"] / 100)), 2)
else [Prix Unitaire]
```

## Les pièges

- *Capitalize Each Word* a écrit `Île-De-France` et `Nordstyle`. J'ai corrigé avec *Replace Values*.
- J'avais écrit « Marsaille » dans ma colonne conditionnelle : une septième région, « Inconnue », est apparue.
- Le message « 8 941 of 10 329 rows » m'a alerté : 1 388 ventes de PACA n'avaient pas de correspondance. Mon apostrophe (`’`) n'était pas la même que dans l'autre table (`'`). Après correction : 10 329 of 10 329.
- Les 435 catégories « vides » étaient du texte vide, pas des `null`. Mon remplacement de `null` ne trouvait rien.
- Le *Fill Down* ne convient pas ici : les lignes ne sont pas groupées, il aurait donné des valeurs au hasard.
