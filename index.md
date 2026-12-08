---
layout: default
title: World Happiness Clustering
---


# Identifying Economic and Social Similarities Across Countries Using K-Means Clustering

**Layla Wolfe**

California Polytechnic State University, San Luis Obispo

ECON 3015A | December 2026

---

## Project Overview and Motivation

Economic development and individual well-being are influenced by a variety of economic, social, institutional, and health-related factors. Although GDP per capita is frequently used to compare levels of development across countries, it does not necessarily capture the broader conditions that contribute to individual well-being.

**Research Question:** How can countries be grouped based on their economic and social characteristics, and to what extent does modifying the number of clusters improve our understanding of similarities and differences in global development and well-being?

## Data and Computational Approach

This investigation uses data from the 2019 World Happiness Report, containing 156 countries and six economic and social indicators:

- GDP per capita
- Social support
- Healthy life expectancy
- Freedom to make life choices
- Generosity
- Perceptions of corruption

Using Python and K-Means clustering, countries are grouped based on similarities across these indicators. The variables are standardized before implementing the model to prevent differences in numerical scales from disproportionately influencing cluster assignments.

The baseline model contains three clusters, while the modified model contains four. Additional model specifications containing between two and eight clusters are examined to evaluate the sensitivity and reliability of the results.

## My Contributions

Building upon an existing open-source computational project and classroom starter code, my investigation extends the baseline analysis through:

- Developing and evaluating a four-cluster model.
- Examining changes in country assignments across models.
- Investigating the economic and social characteristics of each cluster.
- Implementing silhouette score analysis and sensitivity testing.
- Evaluating model stability using the Adjusted Rand Index.
- Developing visualizations to communicate computational and economic findings.

## Principal Findings

### Baseline Analysis

The baseline model divided 156 countries into three groups containing 82, 46, and 28 countries, respectively.

| Cluster | Number of Countries |
|---|---:|
| Cluster 0 | 82 |
| Cluster 1 | 46 |
| Cluster 2 | 28 |
| Total | 156 |

![Baseline Cluster Distribution](baseline_clusters.png)

These groups demonstrate differences in GDP per capita, social support, and healthy life expectancy.

### Four-Cluster Extension

Increasing the number of clusters from three to four revealed additional differences in economic and social characteristics.

The modified model identified a group of 27 countries that demonstrated comparatively stronger freedom and generosity indicators than another group with higher GDP per capita and healthy life expectancy indicators.

![Economic and Social Characteristics by Cluster](cluster_profiles.png)

These findings suggest that economic development is multidimensional and cannot be fully understood through GDP per capita alone.

### Model Validation

Several validation methods were implemented to evaluate the reliability of the clustering models, including standardization checks, silhouette score analysis, the elbow method, and model stability testing.

| Validation Metric | Three Clusters | Four Clusters |
|---|---:|---:|
| Silhouette Score | 0.3436 | 0.2801 |
| Inertia | 440.5788 | 381.8182 |
| Average Adjusted Rand Index | 1.0000 | 0.9397 |

![Silhouette Scores by Number of Clusters](silhouette_scores.png)

The three-cluster model achieved the highest silhouette score among the seven specifications examined and produced identical country groupings across the five tested random states.

Although the four-cluster model provides additional economic detail, the three-cluster model demonstrates stronger overall separation and initialization stability.

## Conclusions and Economic Implications

The results demonstrate a trade-off between computational reliability and economic detail. Increasing model complexity does not necessarily improve clustering performance, even when it reveals additional economic insights.

From a development economics perspective, this investigation highlights the importance of considering multiple dimensions of well-being rather than relying exclusively on traditional economic indicators.

The three-cluster model is preferred for broadly classifying countries based on their economic and social characteristics, while the four-cluster model remains a useful exploratory extension.

## Limitations and Future Research

The analysis is limited to six country-level indicators and does not account for differences in income inequality, educational access, employment opportunities, or other factors that may influence development.

Additionally, the analysis relies on data from the 2019 World Happiness Report and does not capture subsequent economic and social changes.

The results are descriptive rather than causal. Future research could incorporate additional indicators and examine country groupings across multiple years to better understand changes in global development.

## Original Research and Data Sources

This project builds upon Khadija Faisal's open-source World Happiness Segmentation project and classroom materials provided through ECON 3015A.

- [Original World Happiness Segmentation Project](https://github.com/khadijja1/world-happiness-segmentation)
- [2019 World Happiness Report](https://worldhappiness.report/ed/2019/)
- ECON 3015A Classroom Starter Notebook and Combined Milestones 3 & 4.

## Project Materials and Reproducibility

- [Final Jupyter Notebook and Project Repository](https://github.com/LaylaWolfe/World-Happiness-Clustering)
- [World Happiness Dataset](world_happiness_data.csv)

**Programming Language:** Python

**Tools and Libraries:** Jupyter Notebook, Pandas, NumPy, Matplotlib, and Scikit-learn.

Generative AI was used to assist with code development, debugging, validation methods, and written analysis. Additional details are provided in the AI Use Log within the final Jupyter Notebook.

---

*Layla Wolfe | Undergraduate Economics Research | 2026*
