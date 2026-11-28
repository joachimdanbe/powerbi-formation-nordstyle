# Leçon 4 : DAX, les fondamentaux

**Objectif.** Écrire 10 mesures métier et comprendre le contexte de filtre.

## Les mesures

Chiffre d'affaires, quantité vendue, nombre de commandes, nombre de clients uniques, panier moyen, coût total, marge totale, taux de marge, CA moyen par client, prix moyen, nombre de produits vendus. Elles sont toutes dans `dax/mesures.dax`, rangées dans un dossier d'affichage « Mesures Clés ».

![Les mesures dans une matrice par catégorie](images/l4_mesures.png)

Les totaux : CA de 4 886 577 €, marge de 2 796 085 €, taux de marge de 57,2 %, panier moyen de 180,20 €, 27 117 commandes, 600 clients, 189 produits vendus.

## Ce que j'ai compris

**Une mesure change de résultat selon les filtres, sans changer de formule.** Dans une matrice par catégorie, chaque ligne est un contexte de filtre. Le même `CA Total` donne 1 084 079 € pour Chaussures et 4 886 577 € au total.

**Commandes et lignes ne sont pas la même chose.** Une commande contient plusieurs lignes, une par produit. Dans mon programme, la mesure `Nombre de Commandes` était écrite avec `COUNTROWS(Ventes)`. Elle donnait 47 425 au lieu de 27 117, et elle faussait le panier moyen (103 € au lieu de 180 €). Je l'ai corrigée avec `DISTINCTCOUNT(Ventes[ID Commande])`.

**Un `DISTINCTCOUNT` ne s'additionne pas.** La somme des commandes par catégorie fait 41 987, pas 27 117. Une commande qui contient des produits de deux catégories est comptée dans chacune.

**`CALCULATE` remplace un filtre sur la même colonne et ajoute un filtre sur une autre colonne.** Ma mesure `CA Chaussures` donnait 1 084 079 € sur toutes les lignes du tableau, parce qu'elle écrasait le filtre de catégorie. `CA Grosses Ventes` (lignes de plus de 200 €) se combinait au contraire avec l'année et la catégorie.

**`DIVIDE` plutôt que `/`.** Avec `/`, une division par 0 affiche « Infinity ». `DIVIDE` renvoie un vide, ou la valeur qu'on lui donne en troisième argument.

**Un taux se calcule en divisant les totaux.** Le taux de marge du total est `Marge Totale / CA Total`, pas la moyenne des taux des catégories.
