# The Anatomy of a Hit

Andrew Gordon Browne · Udacity Data Analyst Nanodegree · Communicate Data Findings

## Project overview

Imagine two songs on your favorite playlist. One lasts just under four minutes, the other just over. Which is more likely to become a hit?

[Part II · Explanatory analysis](starter/Part_II_explanatory.ipynb) follows that question through three charts. [Part I · Exploratory analysis](starter/Part_I_exploration.ipynb) documents the preparation, seven questions and eight visualizations behind the findings.

## Research question

**To what extent can a track’s popularity be explained by its musical and acoustic characteristics?**

Spotify’s popularity score ranges from 0 to 100 and reflects mainly the number and recency of plays. We compare scores at the time of collection across the full range without setting a cutoff for a hit.

## Dataset and provenance

Kaggle published version 1 of the Spotify Tracks Dataset on October 22, 2022. The exact collection date is unknown. The [data dictionary](DATA_DICTIONARY.md) documents all 20 fields and the verified SHA-256 checksum.

## Data preparation

The file contains 114,000 rows, exactly 1,000 per genre. This sampling pattern limits what we can infer about the mix of music on Spotify.

A track can have multiple genre labels. We keep the first row per track ID for overall comparisons, giving each of 89,741 distinct tracks equal weight. For 720 IDs, popularity varies across rows. We retain zero scores and count each track once per applicable genre when comparing genres.

## Key findings

- **Duration.** Median popularity peaks at 36 for tracks lasting 3–4 minutes. The next group (4–5-minute tracks) scores 35, and the middle 50% of the two distributions overlap substantially.
- **Audio features.** All nine features have weak linear correlations with popularity. Instrumentalness has the strongest association in absolute terms (*r* = −0.13).
- **Genre.** Danceability correlates positively with popularity in Classical music (*r* = 0.21) and negatively in Rockabilly (*r* = −0.20). The relationship remains weak across all six selected genres.

The analysis offers little reason to favor either song on duration alone. It leaves open whether combinations of features could improve predictions for new tracks.

## Visualization and presentation decisions

Grouping durations into box plots made the overlap easier to see than in the original scatter plot. A dark outline directs attention to the popularity row in the correlation heatmap. Shared axes let readers compare genre trends directly, with dashed orange medians distinct from burgundy regression lines.

## Repository structure

- [starter/](starter/) contains both notebooks and the [shared Matplotlib style](starter/my_charts.mplstyle). Download the [HTML presentation](starter/Part_II_explanatory.html) and open it locally to read Part II without code.
- [fonts/](fonts/) contains Inter and its [license](fonts/OFL.txt).
- [requirements.txt](requirements.txt) lists the pinned Python dependencies.

## Reproducing the analysis

1. Download version 1 from [Kaggle](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset). Extract `dataset.csv` to `starter/data/raw/dataset.csv`. The repository excludes the raw data.
2. From the repository root in PowerShell, create the environment and check the file hash against the data dictionary. The project used Python 3.12.10.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Get-FileHash .\starter\data\raw\dataset.csv -Algorithm SHA256
```

3. Open each notebook in VS Code with the Jupyter extension. Select the project’s `.venv` kernel, use `starter/` as the working directory, run all cells and save. Each notebook loads its own data and registers Inter.
4. To regenerate the HTML files, run these commands from the repository root.

```powershell
.\.venv\Scripts\python.exe -m nbconvert --to html starter/Part_I_exploration.ipynb
.\.venv\Scripts\python.exe -m nbconvert --to html --no-input starter/Part_II_explanatory.ipynb
```

## Data attribution and license

This project contains information from the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset), compiled and cleaned by Maharshi Pandya using Python and the Spotify Web API. The database is available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Copyright in individual contents remains with the original authors.
