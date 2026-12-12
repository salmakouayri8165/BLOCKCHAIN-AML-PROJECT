# Cadre réglementaire et mécanismes de détection AML sur Bitcoin

En complément de l'étude théorique du blanchiment d'argent et de l'analyse technique de Bitcoin, ce document présente les dispositifs institutionnels, réglementaires et opérationnels mis en œuvre pour détecter et prévenir les flux financiers illicites sur les réseaux blockchain.

---

## 1. Les normes internationales et régionales de lutte contre le blanchiment (LCB-FT)

Face à la nature transfrontalière des crypto-actifs, les régulateurs encadrent désormais strictement les intermédiaires financiers (PSAN / VASP — Prestataires de Services sur Actifs Numériques) :

* **Les recommandations du GAFI (FATF) :** Le Groupe d'Action Financière impose aux plateformes d'échange et de conservation l'application de la **Recommandation 15** (approche par les risques) et de la **Recommandation 16 (*Travel Rule*)**, obligeant les prestataires à collecter et transmettre l'identité de l'expéditeur et du bénéficiaire lors de tout transfert.
* **Le règlement européen MiCA (*Markets in Crypto-Assets*) & TFR :** L'Union Européenne impose un agrément obligatoire aux acteurs crypto et supprime tout seuil d'exemption pour la traçabilité des transferts de fonds (*Transfer of Funds Regulation*).
* **Le cadre national marocain (Loi n° 43-05 et ANRF) :** L'Autorité Nationale du Renseignement Financier (ANRF) supervise le dispositif national de lutte contre le blanchiment et le financement du terrorisme, imposant aux entités assujetties des obligations de vigilance et de déclaration de soupçon.

---

## 2. Les obligations de conformité des plateformes (Points d'entrée et de sortie)

La surveillance s'exerce principalement aux interfaces entre le système bancaire traditionnel (monnaie fiduciaire) et la blockchain (*on-ramps* et *off-ramps*) :

| Mécanisme de contrôle | Rôle dans la prévention du blanchiment |
| :--- | :--- |
| **KYC (*Know Your Customer*)** | Vérification stricte de l'identité des utilisateurs lors de l'ouverture de compte afin de lever le pseudonymat des adresses publiques. |
| **CDD / EDD (*Due Diligence*)** | Évaluation continue du profil de risque du client et vigilance renforcée en cas d'opérations atypiques ou de montants élevés. |
| **Gel des avoirs et listes de sanctions** | Filtrage automatique des adresses associées à des entités sanctionnées (ex. listes OFAC, ONU) avant toute validation de retrait ou dépôt. |
| **Déclaration de soupçon (DS)** | Signalement confidentiel aux autorités compétentes (ANRF, Tracfin) dès qu'un flux présente des indices de blanchiment. |

---

## 3. Méthodologie d'investigation et d'analyse *On-Chain*

Grâce à la transparence et à l'immuabilité du registre Bitcoin, les analystes de conformité et les enquêteurs s'appuient sur des techniques d'analyse de graphes transactionnels (*On-Chain Analytics*) :

1. **Regroupement d'adresses (*Clustering*) :** Identification des adresses appartenant à un même portefeuille ou à une même entité grâce à l'analyse des entrées communes (*Multi-Input Heuristic*) et des adresses de rendu de monnaie (*Change Address*).
2. **Scoring de risque (*KYT — Know Your Transaction*) :** Attribution d'un score de risque en temps réel à chaque transaction selon la provenance des UTXO (ex. exposition directe ou indirecte à des services de mixage, des marchés illicites ou des adresses piratées).
3. **Détection des schémas typiques de blanchiment :**
   * ***Peeling Chains* (chaînes d'épluchage) :** Succession rapide de transactions transférant de petites fractions d'un gros montant vers des plateformes d'échange tout en renvoyant le solde sur une nouvelle adresse.
   * ***Structuring / Smurfing* :** Division d'une somme importante en multiples micro-transactions pour tenter d'éviter les seuils de détection automatique.

---

### Sources & Outils utilisés
* **Sources :** Groupe d'Action Financière (GAFI — Lignes directrices sur les actifs virtuels), Loi marocaine n° 43-05 relative à la lutte contre le blanchiment de capitaux, Règlement européen MiCA.
* **Outils :** GitHub / GitHub Desktop pour la gestion de version collaborative et assistant IA (Gemini) pour la structuration documentaire.
