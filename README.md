# OTTO – Multi-Objective Recommender System (Kaggle)

![Graphical Abstract](graphical_abstract.png)

## 📌 Project Overview
This repository contains an end-to-end session-based recommender system developed for the **OTTO – Multi-Objective Recommender System** challenge on Kaggle. 

Given an anonymized sequence of user interactions (`clicks`, `carts`, `orders`), the objective is to predict the top-20 most relevant product IDs (`aid`) a user will interact with next for each action type.

* **Evaluation Metric:** Weighted `Recall@20`
  $$\text{Score} = 0.10 \times R_{\text{clicks}} + 0.30 \times R_{\text{carts}} + 0.60 \times R_{\text{orders}}$$

---

## ⚙️ Methodology & Pipeline Architecture
To process millions of e-commerce sessions efficiently without exceeding memory limits (OOM), the pipeline follows a streaming, chunk-based architecture:

1. **Exploratory Data Analysis (EDA):**
   * Analyzed session structures on a 50,000-session sample (average of **52.42 events per session**).
   * Identified heavy class imbalance: `clicks` represent **91.4%** of interactions, `carts` **6.9%**, and `orders` **1.7%**.
2. **Feature & Co-Visitation Graph Learning:**
   * Processed **600,000 training sessions** in memory-safe chunks (`chunksize=50,000`).
   * Built an item-to-item **co-visitation dictionary** indexing **709,840 unique products** based on recent session windows, alongside global top-20 popularity counters per action type.
3. **3-Tier Hybrid Ranking Engine:**
   * **Tier 1 (Session History & Recency):** Prioritizes products already interacted with in the current session, weighting strong purchase intent (`orders > carts > clicks`) combined with a recency boost.
   * **Tier 2 (Co-Visitation Neighbors):** Expands candidates using top co-visited items from the user's last 3 viewed products.
   * **Tier 3 (Global Popularity Fallback):** Completes the recommendation list up to 20 items using global action-specific bestsellers.
4. **Full Test Set Inference:**
   * Applied the trained model across **100% of the test set** (`1,671,803` sessions) via streaming batch writing to generate `submission.csv` (`5,015,409` prediction rows).

---

## 📊 Local Cross-Validation Results
Evaluated on a 10,000-session hold-out validation split (sessions truncated at 50% of their timeline):

| Target Action | Metric Weight | Local Recall@20 |
| :--- | :---: | :---: |
| **Clicks** | 10% | `0.1724` |
| **Carts** | 30% | `0.1838` |
| **Orders** | 60% | `0.3969` |
| **Overall Weighted Score** | **100%** | **`0.3105`** |

---

## 📂 Repository Structure
* `otto-recommender-system.ipynb` — Complete Jupyter Notebook containing EDA, chunked training, local cross-validation, full test inference, and graphical abstract generation.
* `graphical_abstract.png` — High-resolution visual summary of the end-to-end recommendation pipeline.
* `README.md` — Project documentation and evaluation summary.
