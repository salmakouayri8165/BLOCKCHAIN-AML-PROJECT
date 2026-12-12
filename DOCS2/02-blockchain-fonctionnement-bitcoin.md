# 2. Blockchain et fonctionnement de Bitcoin — Explication technique

**Auteur : Karroum Mouad (Étudiant 2)** — GitHub : [mkarroum2368-ux](https://github.com/mkarroum2368-ux)
**Projet :** Blanchiment d'argent et analyse de transactions Bitcoin (indicateurs AML)
**Livrable :** Explication technique

---

## 2.1 Qu'est-ce qu'une blockchain ?

Une blockchain est un **registre distribué, append-only** (on ajoute, on ne modifie pas), partagé par un réseau de nœuds sans autorité centrale. Les données sont regroupées en **blocs**, chaque bloc étant lié au précédent par une **empreinte cryptographique (hash)**. Modifier un ancien bloc change son hash, ce qui casse tous les blocs suivants : c'est ce qui rend l'historique pratiquement **infalsifiable**.

| Public (Bitcoin) | Permissionné | Base de données classique |
|---|---|---|
| Ouvert à tous | Participants autorisés | Administrateur central |
| Consensus par Proof of Work | Consensus entre membres connus | Pas de consensus nécessaire |
| Très résistant à la censure | Gouvernance de consortium | Rapide, modifiable, centralisé |

## 2.2 Structure d'un bloc Bitcoin

Un bloc se compose d'un **en-tête (80 octets)** et d'une liste de transactions.

| Champ de l'en-tête | Rôle |
|---|---|
| `version` | Version des règles du protocole |
| `previous_block_hash` | Hash du bloc précédent (le « chaînage ») |
| `merkle_root` | Résumé de toutes les transactions du bloc |
| `timestamp` | Horodatage |
| `bits` | Cible de difficulté encodée |
| `nonce` | Nombre que les mineurs font varier |

### Arbre de Merkle
Les transactions sont hachées deux à deux (SHA-256 double) jusqu'à obtenir une racine unique, la **Merkle root**. Elle permet de vérifier qu'une transaction appartient à un bloc sans télécharger tout le bloc (principe des clients SPV).

## 2.3 Fonctions de hachage

Bitcoin utilise **SHA-256** (appliqué deux fois pour les blocs et les identifiants de transaction). Propriétés essentielles :
- **Déterministe** : même entrée, même sortie.
- **Effet avalanche** : un bit modifié change totalement le hash.
- **Irréversible** : on ne peut pas retrouver l'entrée à partir du hash.
- **Résistant aux collisions**.

## 2.4 Consensus : Proof of Work et minage

1. Les mineurs rassemblent des transactions valides depuis le **mempool**.
2. Ils font varier le `nonce` et calculent le hash de l'en-tête.
3. Le bloc est valide si `hash(en-tête) < cible`. Le premier mineur qui trouve une solution diffuse son bloc.
4. Les nœuds vérifient le bloc ; s'il est valide, ils l'ajoutent à leur chaîne.

- **Difficulté** : ajustée tous les **2016 blocs** pour maintenir un bloc toutes les **~10 minutes**.
- **Récompense** : subvention de bloc (divisée par deux tous les 210 000 blocs, le *halving*) + frais de transaction.
- **Règle de la chaîne la plus longue** (en réalité, celle avec le plus de travail cumulé) : en cas de fork temporaire, les nœuds suivent la chaîne portant le plus de travail.
- **Sécurité** : réécrire l'historique exigerait de refaire le travail de tous les blocs suivants et de dépasser la puissance du reste du réseau (attaque des 51 %).

## 2.5 Le modèle UTXO

Bitcoin n'a pas de « soldes de comptes » : il suit des **UTXO** (*Unspent Transaction Outputs*, sorties non dépensées).

- Un **solde** = la somme des UTXO que contrôlent vos clés.
- Une transaction **consomme** des UTXO (entrées/*inputs*) et en **crée** de nouveaux (sorties/*outputs*).
- Un UTXO est dépensé **en entier** : on crée donc une sortie de **monnaie rendue** (*change output*) vers une adresse du payeur.
- **Frais** = somme des entrées − somme des sorties (aucun champ « frais » explicite).

### Exemple
Alice possède un UTXO de 0,50 BTC et paie 0,30 BTC à Bob, avec 0,0001 BTC de frais :

```
Entrée  : 0,5000 BTC  (UTXO d'Alice)
Sortie 1: 0,3000 BTC  → Bob
Sortie 2: 0,1999 BTC  → Alice (monnaie rendue)
Frais   : 0,0001 BTC  → mineur
```

## 2.6 Anatomie d'une transaction

| Élément | Description |
|---|---|
| `txid` | Identifiant = hash de la transaction |
| `inputs` (vin) | Référence à un UTXO précédent (`txid` + `vout`) + script de déverrouillage / signature |
| `outputs` (vout) | Montant + script de verrouillage (adresse destinataire) |
| `locktime` | Date/bloc avant lequel la transaction n'est pas valide |

**Signature :** Bitcoin utilise la cryptographie à courbe elliptique (**ECDSA / Schnorr sur secp256k1**). La clé privée signe ; la clé publique permet de vérifier. L'adresse est dérivée de la clé publique (hash).

**Types d'adresses :** P2PKH (`1...`), P2SH (`3...`), SegWit Bech32 (`bc1q...`), Taproot (`bc1p...`). Sur TestNet : préfixes `tb1...`, `m/n...`.

## 2.7 Cycle de vie d'une transaction

1. Création et signature avec la clé privée.
2. Diffusion aux nœuds, qui la valident (signatures, UTXO non dépensé, pas de double dépense).
3. Entrée dans le **mempool** (ordre de priorité selon les frais par octet virtuel, sat/vB).
4. Inclusion dans un bloc par un mineur : **1 confirmation**.
5. Chaque bloc suivant ajoute une confirmation. Par convention, **6 confirmations** (~1 heure) sont considérées comme sûres pour de gros montants.

## 2.8 Nœuds et réseau

- **Full nodes** : stockent et valident toute la chaîne, appliquent les règles de consensus.
- **Mineurs** : produisent les blocs.
- **Clients légers (SPV)** : ne vérifient que les en-têtes et des preuves de Merkle.
- Réseau pair-à-pair : transactions et blocs se propagent par *gossip*.

## 2.9 Mini-simulation : chaînage par empreintes (Python)

```python
import hashlib, json, time

def sha256(s: str) -> str:
    return hashlib.sha256(s.encode()).hexdigest()

def mine(index, prev_hash, data, difficulty=4):
    nonce = 0
    while True:
        header = f"{index}{prev_hash}{json.dumps(data)}{nonce}"
        h = sha256(header)
        if h.startswith("0" * difficulty):
            return {"index": index, "prev": prev_hash, "data": data,
                    "nonce": nonce, "hash": h}
        nonce += 1

chain = [mine(0, "0" * 64, ["genesis"])]
for i, tx in enumerate([["A->B 0.3"], ["B->C 0.1"]], start=1):
    chain.append(mine(i, chain[-1]["hash"], tx))

for b in chain:
    print(b["index"], b["hash"][:16], "nonce =", b["nonce"])

# Falsification : modifier un bloc invalide toute la suite
chain[1]["data"] = ["A->B 30"]
recalc = sha256(f'{chain[1]["index"]}{chain[1]["prev"]}{json.dumps(chain[1]["data"])}{chain[1]["nonce"]}')
print("Hash recalculé du bloc 1 :", recalc[:16], "≠", chain[1]["hash"][:16])
```

## 2.10 Lien avec l'analyse AML (pour les membres suivants)

Les caractéristiques techniques ci-dessus expliquent **pourquoi Bitcoin intéresse la lutte anti-blanchiment** :

- **Pseudonymat, pas anonymat** : les adresses ne contiennent pas d'identité, mais **toutes les transactions sont publiques et traçables**.
- **Traçabilité via les UTXO** : on peut suivre le flux de fonds d'entrée en sortie (analyse de graphe).
- **Heuristiques classiques** : *common-input-ownership* (les entrées d'une même transaction appartiennent souvent à la même entité) et détection de l'adresse de monnaie rendue.
- **Schémas suspects** (utilisés par la suite du projet) : fractionnement (*structuring/smurfing*), chaînes de transactions rapides (*peeling chain*), mélangeurs (*mixers*, CoinJoin), réutilisation faible des adresses, passage rapide par plusieurs adresses.

## 2.11 Sources et usage de l'IA

- Nakamoto, S. (2008), *Bitcoin: A Peer-to-Peer Electronic Cash System* — https://bitcoin.org/bitcoin.pdf
- Documentation développeur Bitcoin — https://developer.bitcoin.org
- Antonopoulos, A., *Mastering Bitcoin*, O'Reilly — https://github.com/bitcoinbook/bitcoinbook
- Explorateur TestNet4 (mempool.space) — https://mempool.space/testnet4

> **Usage de l'IA :** Claude (Anthropic) a été utilisé comme aide à la rédaction et à la structuration de ce document ; le contenu a été relu et peut être expliqué par l'auteur.
