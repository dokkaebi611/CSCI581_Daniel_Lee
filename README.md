# How Does Observation Time Affect Player Playstyle Identification?

## Overview

This project uses game telemetry data to examine how observation time affects playstyle identification and how playstyles change within a session.

## Project Structure

```
AURA_playstyle_project/
├── data/
│   └── Raw_Data/
│       └── telemetry_phase_2.telemetries.csv
├── 1_data_and_features.ipynb
├── 2_playstyles.ipynb
├── 3_observation_time.ipynb
├── 4_consistency.ipynb
└── README.md
```

## Notebooks

**1_data_and_features.ipynb**

Cleans the telemetry data, reconstructs player sessions, and calculates nine behavioral features from five-minute gameplay chunks.

**2_playstyles.ipynb**

Uses PCA to examine behavioral features and converts them into three behavioral shares. Applies K-means, evaluates clustering stability, and compares the results with GMM and DBSCAN.

**3_observation_time.ipynb**

Compares playstyle labels from different observation windows with late-session labels. Tests majority and time-shuffled baselines, delayed windows, KNN, logistic regression, and different cluster counts.

**4_consistency.ipynb**

Examines playstyle changes within sessions using dominant share, switch rate, and GMM assignment confidence. Compares original and time-shuffled sessions.

## Requirements

Python, NumPy, Pandas, Matplotlib, Scikit-learn, and Jupyter Notebook.

Install the required libraries:

```
pip install numpy pandas matplotlib scikit-learn jupyter
```

## Dataset

Game Telemetry & Player Archetype Modeling (AURA) by Pasindu Geevinda, licensed under CC BY-SA 4.0.

https://www.kaggle.com/datasets/pasindugeevinda/game-telemetry-and-player-archetype-modeling-aura

The dataset is included in the `data/Raw_Data/` folder.

## How to Run

1. Download or clone the repository.
2. Open the `AURA_playstyle_project` folder in a terminal.
3. Install the required libraries.
4. Start Jupyter Notebook using `jupyter notebook`.
5. Run all cells in notebooks 1, 2, 3, and 4 in order.

Each notebook uses results saved by earlier notebooks. The `outputs/`, `tables/`, and `figures/` folders are created automatically during execution.

## AI Use

AI was used for session reconstruction, bootstrap clustering stability, time-shuffled experiments, player-grouped cross-validation, temporal consistency analysis, and graph formatting. These parts are marked in the notebook comments.
