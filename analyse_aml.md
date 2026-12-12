# Analyse des transactions et indicateurs AML

## 1. Introduction et méthode

Cette analyse porte sur les 5 transactions Bitcoin (réseau TestNet4) collectées par l'étudiante 3 et présentées dans le fichier transactions.md.

Pour chaque transaction, nous observons le nombre d'entrées, le nombre de sorties, le montant et les frais. Nous les comparons à des indicateurs AML (Anti-Money Laundering), c'est-à-dire des signaux d'alerte utilisés pour repérer des comportements pouvant être liés au blanchiment d'argent.

Attention : un indicateur n'est pas une preuve. Il signale seulement qu'une transaction mérite une vérification.## 2. Indicateurs AML utilisés


| Indicateur | Ce que cela signifie |
|---|---|
| Nombre de sorties élevé | Les fonds sont répartis en plusieurs parties, ce qui peut servir à brouiller la trace (fragmentation). |
| Plusieurs entrées | Plusieurs sources de fonds sont regroupées dans une seule transaction (consolidation). |
| Montant élevé ou atypique | Le montant est nettement plus grand que dans les autres transactions de l'échantillon. |
| Frais élevés | Des frais importants peuvent indiquer l'urgence ou la volonté de faire passer la transaction vite. |
| Sortie OP_RETURN | Des données sont ajoutées à la transaction, ce qui est un usage atypique. |
| 1 entrée vers plusieurs sorties | Schéma de répartition des fonds. |## 3. Tableau d'analyse des transactions

| N | Entrées | Sorties | Montant (tBTC) | Frais (sat) | Indicateurs observés | Niveau de risque |
|---|---|---|---|---|---|---|
| 1 | 2 | 4 | 0.00045449 | 578 | Plusieurs entrées, plusieurs sorties | Moyen |
| 2 | 1 | 4 | 0.00830323 | 651 | 1 entrée vers plusieurs sorties | Moyen |
| 3 | 2 | 2 | 0.00353997 | 216 | Aucun indicateur marquant | Faible |
| 4 | 1 | 12 | 0.01057663 | 1755 | Nombre de sorties très élevé, frais les plus hauts | Élevé |
| 5 | 1 | 4 | 0.36454773 | 1302 | Montant très atypique (le plus élevé) | Moyen à élevé |## 4. Analyse argumentée

### Transaction 1
Cette transaction a 2 entrées et 4 sorties pour un très petit montant (0.00045449 tBTC). Le regroupement de plusieurs entrées suivi d'une répartition en plusieurs sorties est un schéma qui peut apparaître dans des opérations de mélange de fonds. Mais le montant est faible et les frais (578 sat) sont normaux. Une des sorties peut être de type OP_RETURN (donnée, montant nul), ce qui expliquerait le nombre de sorties. Niveau de risque : moyen, à confirmer.

### Transaction 2
Cette transaction a 1 entrée et 4 sorties (0.00830323 tBTC). Un seul expéditeur qui répartit ses fonds vers plusieurs destinataires est un schéma classique de répartition. Il peut s'agir d'un paiement groupé tout à fait légitime. Les frais (651 sat) sont normaux. Niveau de risque : moyen, car l'indicateur est présent mais le comportement reste courant.

### Transaction 3
Cette transaction est simple : 2 entrées, 2 sorties, un montant modeste (0.00353997 tBTC) et les frais les plus bas de l'échantillon (216 sat). Elle ressemble à un paiement ordinaire avec une sortie de change. Aucun indicateur marquant n'est déclenché. Niveau de risque : faible.
### Transaction 4
Cette transaction est la plus remarquable de l'échantillon : 1 entrée et 12 sorties pour 0.01057663 tBTC, avec les frais les plus élevés (1755 sat). Une seule source de fonds répartie vers 12 sorties est un schéma de fragmentation, qui peut servir à brouiller la trace de l'argent. Les frais plus hauts s'expliquent en partie par la taille de la transaction, car plus il y a de sorties, plus elle est lourde. Cela peut aussi être un paiement groupé légitime (par exemple un service qui paie plusieurs personnes). Niveau de risque : élevé, car c'est la transaction qui cumule le plus d'indicateurs.

### Transaction 5
Cette transaction a 1 entrée et 4 sorties, avec un montant de 0.36454773 tBTC, bien plus élevé que toutes les autres (environ 44 fois la transaction 2). Ce montant atypique attire l'attention. Les frais (1302 sat) restent dans la moyenne. Comme le réseau est un testnet, ce montant n'a aucune valeur réelle et peut venir d'un simple test. Niveau de risque : moyen à élevé, surtout à cause du montant.## 5. Limites de l'analyse
## 6. Constats à transmettre à l'Étudiant 5

- La transaction 4 (1 entrée, 12 sorties) est la plus à surveiller : c'est le meilleur exemple de fragmentation dans l'échantillon.
- La transaction 5 se distingue par son montant très élevé par rapport aux autres.
- La transaction 3 est la plus simple et sert de point de comparaison "normal".
- Aucun indicateur ne suffit seul : c'est la combinaison de plusieurs indicateurs qui doit déclencher une vérification.
- Pour confirmer ces lectures, il faudrait vérifier les sorties OP_RETURN sur mempool.space et analyser les adresses.
- L'échantillon est très petit (5 transactions) et non représentatif.
- Le réseau est un testnet : les montants n'ont aucune valeur réelle, donc les comportements observés peuvent être des tests.
- Un indicateur n'est pas une preuve de blanchiment. Beaucoup de transactions légitimes ont plusieurs sorties (paiements groupés, exchanges, etc.).
- Nous n'avons pas analysé les adresses ni le graphe des flux (d'où viennent les fonds et où ils vont), ce qui serait nécessaire pour une vraie enquête.
- Le nombre de sorties inclut les sorties OP_RETURN, qui ne sont pas de vrais transferts de fonds. Cela peut fausser notre lecture du nombre de sorties.
