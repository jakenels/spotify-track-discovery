# Spotify Track Discovery Project

## Research question

How can Spotify use track audio features and genre information to identify high-potential tracks for discovery and playlist promotion?

## Target variable

`high_potential = 1` when a track's popularity score is 60 or higher; otherwise, `high_potential = 0`.

## Planned models

1. Logistic Regression
2. Classification Tree
3. Support Vector Machine

## Project folders

- `data/raw/`: Store the downloaded Kaggle CSV here as `dataset.csv`.
- `data/processed/`: Store any cleaned data created by the notebook.
- `notebooks/`: Store the primary analysis notebook.
- `outputs/figures/`: Store final presentation-ready charts.

## Local setup

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Open `notebooks/spotify_track_discovery.ipynb` in VS Code after placing the dataset in `data/raw/`.
