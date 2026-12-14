Notebook 1: 1_data_and_features.ipynb
Loads and cleans the raw telemetry data, reconstructs player sessions using
timestamp gaps, and divides gameplay into five-minute chunks. It calculates
nine behavioral features related to combat, collection, and exploration.
The processed data is saved for the following notebooks.

Notebook 2: 2_playstyles.ipynb
Loads the processed features and uses PCA to examine relationships among them.
The features are converted into three behavioral shares before clustering.
K-means is evaluated using the elbow method, silhouette score, and bootstrap
stability. GMM and DBSCAN are used for comparison. The selected cluster
centroids are saved for labeling gameplay in the later notebooks.

Notebook 3: 3_observation_time.ipynb
Uses the processed sessions and cluster centroids to assign playstyle labels
to observation windows of different lengths. It compares early gameplay
with the later part of each session using majority and time-shuffled
baselines. It also tests delayed windows, KNN, logistic regression, and
different numbers of clusters.

Notebook 4: 4_consistency.ipynb
Assigns playstyle labels to consecutive five-minute chunks within each
session. It calculates the dominant-style share and switch rate, compares
original and shuffled sessions, and uses GMM probabilities to examine
assignment confidence.
