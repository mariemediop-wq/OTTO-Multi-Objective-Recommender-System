# OTTO – Système de Recommandation Multi-Objectifs (Kaggle)

![Graphical Abstract](graphical_abstract.png)

## 📌 Présentation du Projet
Ce dépôt contient un système de recommandation e-commerce basé sur les sessions utilisateurs, développé dans le cadre de la compétition **OTTO – Multi-Objective Recommender System** sur Kaggle.

À partir d'une séquence anonymisée d'interactions passées (`clicks`, `carts`, `orders`), l'objectif est de prédire les **20 produits (`aid`) les plus pertinents** avec lesquels un utilisateur va interagir ensuite pour chacun de ces trois objectifs.

* **Métrique d'évaluation :** `Recall@20` pondéré
  $$\text{Score} = 0.10 \times R_{\text{clicks}} + 0.30 \times R_{\text{carts}} + 0.60 \times R_{\text{orders}}$$

---

## ⚙️ Méthodologie et Architecture du Pipeline
Afin de traiter des millions de sessions e-commerce efficacement sans saturer la mémoire vive (RAM), le pipeline repose sur une architecture en flux par paquets (*chunking*) :

1. **Analyse Exploratoire des Données (EDA) :**
   * Étude de la structure des sessions sur un échantillon de 50 000 visites (moyenne de **52,42 actions par session**).
   * Mise en évidence d'un fort déséquilibre entre les actions : les clics (`clicks`) représentent **91,4 %** des événements, les ajouts au panier (`carts`) **6,9 %**, et les commandes (`orders`) **1,7 %**.
2. **Apprentissage des Caractéristiques et Graphe de Co-visitation :**
   * Traitement de **600 000 sessions d'entraînement** par paquets sécurisés (`chunksize=50 000`).
   * Construction d'une **matrice de co-visitation** indexant **709 840 produits uniques** à partir des articles consultés ensemble dans une même session, combinée au calcul des top-20 produits les plus populaires par type d'action.
3. **Moteur de Classement Hybride à 3 Niveaux :**
   * **Niveau 1 (Historique immédiat et récence) :** Priorise les produits déjà vus dans la session en cours, en pondérant l'intention d'achat (`orders > carts > clicks`) ainsi que la récence de l'action.
   * **Niveau 2 (Voisins par co-visitation) :** Complète les candidats avec les produits les plus fréquemment co-visités à partir des 3 derniers articles consultés.
   * **Niveau 3 (Popularité globale) :** Complète la liste jusqu'à 20 recommandations grâce aux meilleures ventes globales de chaque catégorie.
4. **Inférence sur l'Intégralité du Jeu de Test :**
   * Application du modèle sur **100 % des sessions du jeu de test** (`1 671 803` sessions) par écriture en flux continu pour générer le fichier final `submission.csv` (`5 015 409` lignes de prédictions).

---

## 📊 Résultats de Validation Locale (Cross-Validation)
Évaluation réalisée sur un ensemble de validation local de 10 000 sessions (tronquées à la moitié de leur historique) :

| Objectif Cible | Poids dans la Métrique | Recall@20 Local |
| :--- | :---: | :---: |
| **Clics (`clicks`)** | 10 % | `0.1724` |
| **Paniers (`carts`)** | 30 % | `0.1838` |
| **Commandes (`orders`)** | 60 % | `0.3969` |
| **Score Global Pondéré** | **100 %** | **`0.3105`** |

---

## 📂 Structure du Dépôt
* `otto-recommender-system.ipynb` — Notebook Jupyter complet incluant l'exploration des données, l'entraînement par paquets, la validation locale, l'inférence sur 100 % du test et la génération du schéma récapitulatif.
* `graphical_abstract.png` — Schéma visuel résumant l'architecture complète du pipeline de bout en bout.
* `README.md` — Documentation du projet et synthèse des performances.
