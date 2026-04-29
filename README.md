# The Identification of Distinct Midfielder Archetypes in Modern Football

An unsupervised learning project that uses performance metrics and clustering techniques to identify modern midfield player archetypes beyond traditional positional labels.

---

## Objective
Traditional football analysis classifies midfielders into three roles (CMs, CDMs and CAMs). However, modern tactical systems are far more fluid. This project explores whether data-driven clustering can better represent real player archetypes.

---

## Dataset
The dataset, taken from the 2024/25 season, contains a 456 midfielders playing in Europe's top five leagues. It contains a range of defensive, creative and possession-based metrics, expressed in raw, per 90 and success-rate formats, alongside basic player information such as position, nationality, and preferred foot. 

---

## Methodology
The analysis follows several steps:

1. Data cleaning and filtering:
    - Minimum of 900 minutes played
    - Non-midfielders removed
2. Feature engineering into 5 categories:
    - Progression
    - Creativity
    - Defensive Involvement
    - Goal Threat 
    - Possession
3. Standardisation:
    - Z-score normalisation
5. Exploration of dimensionality reduction techniques:
    - PCA
    - t-SNE
    - UMAP
6. K-Means Clustering
    - Analysis of the limitations of k = 3
7. Model Selection:
    - Tested k-values from 2 to 10
    - Inertia and Silhouette Score to identify optimal k
8. Cluster Interpretation:
    - Detailed analysis for k = 5,6 and 7

---

## Key Findings

- UMAP provides the most interpretable 2D representation of the feature space, preserving both local similarity and global structure effectively.
- The traditional three-role system is overly simplistic and fails to capture variation in modern midfield roles.
- k = 6 provides the best balance between interpretability and cluster separation.
- Player archetypes are not fixed roles but exist on a continuous spectrum.
- Some clusters capture tactical roles (e.g. Controllers, Anchors), while others reflect player quality rather than role.

---

## How to Run

1. Install dependencies
2. Open notebook
3. Run all cells in order.

---

## Conclusion

This project demonstrates that modern midfield roles cannot be accurately described using traditional positional labels. Instead, player profiles exist along overlapping multidimensional continua, better captured using unsupervised learning techniques.