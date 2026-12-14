# How Does Observation Time Affect Player Playstyle Identification?

Daniel Lee | CSCI 581 Machine Learning | Fall 2026

## Overview

This project uses game telemetry data to examine how observation time affects playstyle identification and how playstyles change within a session.

## Notebooks

**1_data_and_features.ipynb**

Cleans the telemetry data, reconstructs player sessions, and calculates nine behavioral features from five-minute gameplay chunks.

**2_playstyles.ipynb**

Uses PCA to examine behavioral features and converts them into three behavioral shares. Applies K-means, evaluates clustering stability, and compares the results with GMM and DBSCAN.

**3_observation_time.ipynb**

Compares playstyle labels from different observation windows with late-session labels. Tests majority and shuffled baselines, delayed windows, KNN, logistic regression, and different cluster counts.

**4_consistency.ipynb**

Examines playstyle changes within sessions using dominant share, switch rate, and GMM assignment confidence. Compares original and time-shuffled sessions.

## Requirements

Python, NumPy, Pandas, Matplotlib, Scikit-learn, and Jupyter Notebook.

Install the required libraries:

`pip install numpy pandas matplotlib scikit-learn jupyter`

## Dataset

AURA Game Telemetry & Player Archetype Modeling by Pasindu Geevinda (CC BY-SA 4.0).

https://www.kaggle.com/datasets/pasindugeevinda/game-telemetry-and-player-archetype-modeling-aura

Dataset location:

`data/Raw_Data/telemetry_phase_2.telemetries.csv`

## How to Run

1. Download or clone the repository.
2. Install the required libraries.
3. Keep the data folder in the same directory as the notebooks.
4. Open Jupyter Notebook using `jupyter notebook`.
5. Run all cells in notebooks 1, 2, 3, and 4 in order.

Each notebook uses results from earlier notebooks. The `outputs/`, `tables/`, and `figures/` folders are created automatically during execution.

## AI Use

AI was used to help with selected code implementations, graph formatting, and written explanations. Specific uses are noted in the notebook comments and the project report.
