# Conclusion générale : interprétation, solutions et recommandations

## 1. Interprétation des résultats

L'analyse des 5 transactions TestNet4 montre une grande diversité de comportements, mais aucune preuve de blanchiment. Elle permet surtout de classer les transactions par ordre de priorité de vérification.

- **Transaction 4 (risque élevé)** : 1 entrée et 12 sorties, avec les frais les plus hauts (1755 sat). C'est le meilleur exemple de fragmentation de l'échantillon, un schéma qui peut servir à brouiller la trace des fonds. Elle peut toutefois correspondre à un paiement groupé légitime.
- **Transaction 5 (risque moyen à élevé)** : son montant (0.36454773 tBTC) est environ 44 fois celui de la transaction 2. Sur un testnet, il peut s'agir d'un simple test.
- **Transactions 1 et 2 (risque moyen)** : schémas de regroupement ou de répartition, mais montants faibles et frais normaux. Le comportement reste courant.
- **Transaction 3 (risque faible)** : 2 entrées, 2 sorties, frais les plus bas (216 sat). Elle sert de référence « normale ».

Un indicateur n'est pas une preuve : il signale seulement qu'une transaction mérite une vérification. C'est la combinaison de plusieurs indicateurs qui doit déclencher une alerte.

## 2. Avantages de la blockchain : transparence et traçabilité

- Le registre est public : n'importe qui peut consulter les transactions (par exemple sur mempool.space), comme nous l'avons fait pour notre échantillon.
- Les transactions sont horodatées et pratiquement impossibles à modifier.
- On peut suivre les flux d'une adresse à l'autre, ce qui permet de reconstituer le parcours des fonds.
- Un audit a posteriori est possible, ce qui est plus difficile avec l'argent liquide.

## 3. Limites de Bitcoin face au blanchiment

- **Pseudonymat** : les adresses ne sont pas liées à une identité réelle.
- **Création illimitée d'adresses** : il est facile d'en générer de nouvelles pour chaque opération.
- **Techniques d'obscurcissement** : fragmentation (comme dans la transaction 4), mélangeurs (mixers), changement de cryptomonnaie (chain-hopping).
- **Rapidité et dimension internationale** : les transferts traversent les frontières sans intermédiaire bancaire.
- **Limites de notre analyse** : nous n'avons pas analysé les adresses ni le graphe des flux, et les sorties OP_RETURN, qui ne sont pas de vrais transferts, peuvent fausser le décompte des sorties.

## 4. Solutions et mécanismes de prévention

- **KYC (connaissance du client)** : les plateformes d'échange doivent identifier leurs clients et surveiller leurs opérations.
- **Déclaration de soupçon** : les opérations suspectes sont signalées aux autorités.
- **Travel Rule du GAFI** : les prestataires de services d'actifs virtuels (PSAN / VASP) échangent les informations sur l'émetteur et le bénéficiaire d'un transfert.
- **Encadrement des prestataires** : enregistrement ou licence obligatoire pour les plateformes.
- **Sanctions et listes d'adresses signalées** : blocage des adresses liées à des activités criminelles.

## 5. Rôle des outils de surveillance et des dispositifs AML

- **Outils d'analyse blockchain** (par exemple Chainalysis, Elliptic, TRM Labs) : regroupement d'adresses (clustering), traçage des flux et score de risque.
- **Systèmes d'alerte par indicateurs** : ils fonctionnent comme notre analyse (nombre de sorties, montant, frais), mais à grande échelle et de façon automatisée.
- **Cellules de renseignement financier** (par exemple Tracfin en France) : elles reçoivent les déclarations de soupçon et enquêtent.
- **Cadre international du GAFI/FATF** : il fixe les standards appliqués aux actifs virtuels.

## 6. Recommandations

1. Combiner plusieurs indicateurs plutôt que de s'appuyer sur un seul.
2. Analyser les adresses et le graphe des flux, pas seulement les transactions isolées.
3. Vérifier les sorties OP_RETURN et ne pas les compter comme de vrais transferts.
4. Travailler sur un échantillon plus large et sur des données réelles (mainnet), car 5 transactions de testnet ne sont pas représentatives.
5. Faire relire chaque alerte par un analyste pour limiter les faux positifs, car beaucoup de transactions légitimes (paiements groupés, exchanges) ont plusieurs sorties.
6. Renforcer la coopération entre plateformes, outils d'analyse et autorités.

## Conclusion

La blockchain Bitcoin est à la fois transparente et pseudonyme : elle laisse des traces exploitables, mais ne dit pas qui est derrière une adresse. Notre analyse montre que des indicateurs simples permettent de repérer les transactions à examiner en priorité, comme la transaction 4, sans pouvoir conclure à du blanchiment. La lutte efficace repose donc sur la combinaison de l'analyse technique, de l'identification des clients par les plateformes et de la coopération entre acteurs, dans le cadre fixé par le GAFI.

## Sources

- GAFI/FATF, *Updated Guidance for a Risk-Based Approach to Virtual Assets and Virtual Asset Service Providers* : [lien à ajouter depuis fatf-gafi.org]
- GAFI/FATF, Recommandation 15 et Travel Rule : [lien à ajouter]
- `analyse_aml.md` (étudiant 4)
- `transactions.md` (étudiante 3)
