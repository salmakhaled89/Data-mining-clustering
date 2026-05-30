# Data-mining-clustering
An advanced Data Mining pipeline implementing Genetic Algorithms for Feature Selection, alongside K-Medoids and Fuzzy Clustering to analyze mobile-based sleep and stress datasets.
# Bio-Inspired Optimization & Soft Clustering in Data Mining

An advanced, end-to-end Data Mining pipeline built to analyze behavioral and physiological correlations using the **Sleep Mobile Stress Dataset**. This framework leverages bio-inspired Meta-heuristics (**Genetic Algorithms**) for optimal feature subspace selection and deploys robust hard/soft clustering algorithms (**K-Medoids** & **Fuzzy C-Means**) to map hidden user states, finalized with a dynamic production inference engine.

##  Dataset & Preprocessing Infrastructure
- **Domain Focus:** Analyzing personal biometric attributes such as `Sleep Quality`, `Stress Level`, and mobile interaction footprints.
- **Pipeline:** Implemented thorough Exploratory Data Analysis (EDA), missing value imputations, out-of-bounds removal, and robust feature normalization layers.

---

##  Core Algorithmic Framework

### 1. Evolutionary Feature Selection (Genetic Algorithm)
- **Objective:** Dynamic optimization of the feature space to discover high-impact variables while eliminating multi-collinearity.
- **Approach:** Modeled features as binary chromosomes where fitness functions evaluate individual sub-sets based on mathematical cluster separability indexes. Applied customized mutation and crossover operations to converge onto the optimal slice.

### 2. Advanced Unsupervised Clustering
- **K-Medoids:** Deployed as a partition-based clustering mechanism centered around actual real-world data points (medoids) instead of arbitrary centroids, drastically boosting model resistance against noise and statistical outliers.
- **Fuzzy C-Means (FCM):** Implemented soft clustering logic allowing elements to possess multi-cluster membership degrees (probabilities), providing deeper probabilistic insights into borderline stress/sleep states.

###  Production System Implementation
- Engineered a modular `system_implementation` interface capable of hot-loading the trained clustering architectures.
- The pipeline directly accepts single raw user records in real-time, pipes them through the identical preprocessing and genetic feature masks, and outputs instantaneous behavioral group assignments.

---

##  Tech Stack & Dependencies
- **Language:** Python 3
- **Core Vectorization:** NumPy, Pandas, SciPy
- **Mining & Visualization:** Scikit-Learn, Scikit-Fuzzy, Seaborn, Matplotlib
-
