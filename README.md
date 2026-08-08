# Creating Cohorts of Songs — Rolling Stones on Spotify

**Applied Data Science with Python — Course-End Project**

## Problem Statement

Spotify wants to improve song recommendations by grouping similar songs into cohorts based on their audio characteristics. As a data scientist, the goal is to perform exploratory data analysis and cluster analysis on Spotify's audio-feature data for the Rolling Stones catalog to understand what factors define a cohort of songs.

## Data

`rolling_stones_spotify.csv` — 1,610 tracks across 90 Rolling Stones albums pulled from Spotify's API, with audio features (acousticness, danceability, energy, instrumentalness, liveness, loudness, speechiness, tempo, valence), popularity, duration, and metadata (name, album, release date, track number, Spotify ID/URI). Data dictionary included as `Data Dictionary - Creating cohorts of songs.xlsx`.

## Approach

The notebook (`Cohorts_of_Songs.ipynb`) follows the required steps:

1. **Initial inspection & cleaning** — confirmed no missing values or fully-duplicate rows; found and removed ~100 duplicate song entries (same track/album under different Spotify IDs), keeping the higher-popularity instance of each; checked audio features and duration for outliers.
2. **Data refinement** — dropped a stray index column, parsed `release_date`, derived `release_year`.
3. **EDA & feature engineering**:
   - Identified the top 2 albums by count of popular songs (popularity >= 40) as the strongest general recommendations
   - Explored distributions of all 9 audio features to surface catalog-wide patterns
   - Examined popularity's relationship with other features, including how that relationship shifts across eras
   - Explained why dimensionality reduction (PCA) matters for this feature set, given correlated audio features
4. **Cluster analysis**:
   - Used the elbow method and silhouette score to select the number of clusters
   - Fit K-Means and cross-validated against Agglomerative (hierarchical) clustering
   - Visualized clusters via PCA projection
   - Defined each cluster by its audio-feature profile

## Key Findings

- **Exile On Main Street (2010 Re-Mastered)** and **Sticky Fingers (Remastered)** have the highest concentration of popular tracks and are the strongest picks to recommend broadly.
- No single audio feature strongly predicts popularity in isolation, and the relationship shifts across eras of the catalog.
- Four musically coherent cohorts emerged from clustering: **Acoustic/Mellow**, **High-Energy Electric/Live**, **Upbeat/Danceable**, and **Instrumental-Leaning**.

## Files

| File | Description |
|---|---|
| `Cohorts_of_Songs.ipynb` | Full Jupyter notebook (code + markdown + charts) |
| `Cohorts_of_Songs.html` | Static HTML export of the notebook |
| `Cohorts_of_Songs.pdf` | PDF export of the notebook |
| `rolling_stones_spotify.csv` | Source dataset |
| `Data Dictionary - Creating cohorts of songs.xlsx` | Variable definitions |

## Tools

Python, Pandas, NumPy, Scikit-learn (KMeans, AgglomerativeClustering, PCA, StandardScaler), Matplotlib, Seaborn, JupyterLab.
