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

Using Python and K-Means clustering, countries are grouped based on similarities across these indicators. The variables are standardized before implementing the model to prevent differences in numerical scales from disproportionately influencing cluster assignments. Before implementing the model, the six indicators are standardized to prevent variables with larger numerical scales from disproportionately influencing cluster assignments. The baseline model separates countries into three clusters, while the modified model separates countries into four clusters. Additional validation methods are used to evaluate the reliability and sensitivity of these results. The analysis assumes that the six standardized indicators are relevant measures of country-level well-being and assigns them equal weighting in the distance calculation. The purpose of this investigation is to identify descriptive patterns rather than establish causal relationships.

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

Overall, the baseline model demonstrates how countries can be grouped based on similarities in their economic and social conditions rather than exclusively through their happiness rankings, demonstrating differences in GDP per capita, social support, and healthy life expectancy. Unlike predictive models, K-means clustering focuses on identifying underlying patterns and similarities within the dataset. 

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

The three-cluster model achieved the highest silhouette score among the seven specifications examined and produced identical country groupings across the five tested random states. Although the four-cluster model provides additional economic detail, the three-cluster model demonstrates stronger overall separation and initialization stability. Nevertheless, the four-cluster model remains economically useful because it identifies additional differences in freedom and generosity that are less apparent in the baseline model. These findings establish internal consistency and initialization stability within the selected dataset but don't establish causal relationships or guarantee that the results would remain unchanged using alternative indicators or data from different years.

## Conclusions and Economic Implications

The results show that K-Means clustering can be used to identify meaningful similarities and differences among countries based on multiple economic and social indicators. While the baseline model identified three broad groups differentiated by GDP per capita, social support, and healthy life expectancy, the four-cluster model revealed additional patterns that were less apparent in the baseline analysis. Specifically, the modified model identified a group of 27 countries characterized by relatively moderate GDP per capita and healthy life expectancy indicators but comparatively higher freedom and generosity indicators than another group with stronger economic indicators. These findings suggest that economic development is multidimensional and that stronger economic performance does not necessarily correspond to stronger outcomes across every dimension of well-being.

From a development economics perspective, the results demonstrate the limitations of evaluating countries exclusively through GDP per capita. Countries with similar levels of economic development might experience different institutional and social conditions, while countries with different economic conditions might share similarities across other sectors of well-being. Therefore, clustering may provide a useful preliminary method for identifying groups of countries that experience similar development challenges. Such comparisons could help researchers investigate why certain countries demonstrate relatively stronger social outcomes despite comparatively lower economic indicators.

Ultimately, the results demonstrate a trade-off between computational reliability and economic detail. Although increasing the number of clusters from three to four revealed additional patterns in freedom and generosity, the validation results indicate that the three-cluster model provides stronger overall separation and greater initialization stability. Because of this, the three-cluster model is preferred for broadly classifying countries based on their economic and social characteristics, while the four-cluster model remains a useful exploratory extension for examining more specific dimensions of well-being. Increasing model complexity does not necessarily improve statistical performance, even when it provides additional economic insights.

## Limitations and Future Research

One important limitation is that the analysis considers only six indicators. Other factors, such as income inequality, educational attainment, employment opportunities, and political stability, may also influence country-level development and individual well-being. Additionally, standardization gives each indicator equal weighting in the distance calculation, which may not accurately reflect its relative economic or social importance. K-Means clustering is also sensitive to the selected number of clusters, potential outliers, and the characteristics of the underlying data. The use of country-level observations may conceal substantial inequalities and differences among individuals within each country.

The analysis relies on data from the 2019 World Happiness Report and, in return, does not capture subsequent economic and social changes. Furthermore, the results are descriptive rather than causal and shouldn’t be interpreted as evidence that any individual indicator directly causes improvements in happiness or economic development. Future research could expand the analysis by incorporating additional indicators related to educational access, income inequality, institutional quality, and poverty. Examining data across multiple years could also help determine whether countries remain in similar groups over time or experience changes in their economic and social characteristics. Overall, this project demonstrates how computational methods can complement traditional economic analysis by identifying multidimensional patterns that may not be apparent when examining individual indicators independently.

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

Generative AI was used to assist with debugging, and written analysis. Additional details are provided in the AI Use Log within the final Jupyter Notebook.

---

*Layla Wolfe | Undergraduate Economics Research | 2026*
