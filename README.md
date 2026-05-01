# 🌿 Prédiction du rendement agricole (Réseau Bayésien)

Projet académique : M1 AI, Data, Agentics - Dauphine Tunis  
Cours : Théorie dans l'incertain

**Analyses et interprétations rédigées en français**

## Contexte

Ce projet modélise le **rendement d'une culture agricole** sous incertitude à l'aide d'un réseau bayésien multiply-connected implémenté avec pyAgrum.

Le rendement agricole est un phénomène multi-causal influencé par des facteurs climatiques, hydriques, pédologiques et biotiques. Un réseau bayésien est particulièrement adapté à ce type de domaine car il permet de **quantifier les incertitudes**, de **propager des observations partielles** et de **raisonner en présence de données incomplètes**.

Le rapport complet est disponible dans `Rapport_RB.pdf`.

## Structure du réseau

Le réseau comporte **10 variables** et **15 arcs causaux** :

| Variable | Type | Rôle |
|----------|------|------|
| `Pluie` | Ternaire | Racine climatique |
| `Temperature` | Ternaire | Racine climatique |
| `Irrigation` | Binaire | Racine décisionnelle |
| `Fertilisation` | Binaire | Racine décisionnelle |
| `HumiditeSol` | Ternaire | Intermédiaire hydrique |
| `QualiteSol` | Binaire | Intermédiaire pédologique |
| `StressHydrique` | Binaire | Intermédiaire hydrique |
| `Maladies` | Binaire | Intermédiaire biotique |
| `Ravageurs` | Binaire | Intermédiaire biotique |
| `Rendement` | Ternaire | **Variable cible** |

### Pourquoi multiply-connected ?

Le nœud `HumiditeSol` possède deux parents sans ancêtre commun (`Pluie` et `Irrigation`), formant un cycle non orienté. Cette structure nécessite l'algorithme de **l'arbre de jonction** pour garantir une inférence exacte.

## Tables de probabilités (CPT)

Les probabilités conditionnelles sont justifiées par des sources agronomiques de référence :

- **Allen et al. (1998)** : FAO Irrigation Paper 56 (stress hydrique)
- **Agrios (2005)** : Plant Pathology, 5e éd. (maladies)
- **Oerke (2006)** : Crop losses to pests (ravageurs)
- **FAO Statistical Yearbook (2022)** (irrigation, données climatiques)
- **Fischer et al. (2014)** : Crop yields and global food security (rendement)

La CPT de `Rendement` (32 combinaisons) est calculée par un **score pondéré** reflétant l'importance agronomique de chaque facteur, le stress hydrique recevant le poids le plus fort (x2) car il constitue le facteur limitant principal de la photosynthèse.

## Scénario d'inférence analysé

**Saison sèche défavorable :**

| Variable observée | Valeur | Justification |
|-------------------|--------|---------------|
| `Pluie` | faible | Déficit pluviométrique |
| `Temperature` | élevée | Épisode caniculaire |
| `Irrigation` | non | Pas d'accès à l'eau d'irrigation |

**Algorithme :** `LazyPropagation` (Junction Tree) : inférence exacte sur réseau multiply-connected.

### Résultats clés : Avant vs Après évidence

| Variable | État | P(avant) | P(après) | Δ |
|----------|------|----------|----------|---|
| HumiditéSol | faible | 0.285 | 0.716 | **+0.431 ↑↑** |
| StressHydrique | oui | 0.330 | 0.785 | **+0.455 ↑↑** |
| Maladies | oui | 0.434 | 0.573 | +0.139 ↑ |
| Ravageurs | oui | 0.389 | 0.413 | ≈ |
| **Rendement** | **élevé** | **0.610** | **0.450** | **−0.160 ↓↓** |

La probabilité d'un rendement élevé chute de **61% à 45%** sous l'effet de la sécheresse.

### Évidences contradictoires

Test avec `Pluie = élevée + Irrigation = oui + HumiditéSol = faible` : le réseau propage la contradiction selon la règle de Bayes sans la rejeter. L'évidence directe sur `HumiditéSol` est prioritaire et fait chuter le rendement élevé à **0.348**, en dessous même du scénario de sécheresse classique.

## Stack technique

- **Langage :** Python
- **Réseau bayésien :** `pyAgrum`
- **Visualisation :** `matplotlib`, `pyAgrum.lib.notebook`
- **Numérique :** `numpy`
- **Environnement :** Jupyter Notebook
