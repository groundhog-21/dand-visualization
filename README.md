# Data Analysis - Visualization

## Data source and license

This project contains information from the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset), compiled and cleaned by Maharshi Pandya using Python and the Spotify Web API. The database is available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Copyright in individual contents remains with the original authors.

See the [data dictionary](DATA_DICTIONARY.md) for all 20 fields, units and interpretation notes.

## Getting started

Start with [the project checklist](TODO.md). Keep cleaned files in starter/data/processed and optional chart exports in starter/figures.

Open the project folder in VS Code. For both notebooks select Python Environments and choose the project .venv (Python 3.12.10). Run each notebook from the top with starter as the working directory.

The official templates are stored locally in Project Documentation/Udacity Templates. The classroom calls Part II a slide deck. Use starter/Part_II_explanatory.ipynb as the working copy for the explanatory analysis.

1. Download [Spotify Tracks](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data) and place dataset.csv in starter/data/raw without modifying it.
2. In Part I, complete all seven visualizations. State assumptions, ask a question before each chart and record observations afterward. Preserve ordinal order, address overplotting and annotate useful values.
3. In Part II, develop one story with 3–5 questions and polished figures from Part I. Duplicate a finding section if needed. Include titles, units, labels, ticks, scales and legends. Remove prompts and review against the rubric.
4. Restart each kernel, run all cells and save outputs. Use meaningful names, four spaces, comments and documented functions for repeated work. Record any feedback and revisions.
5. From the project root in PowerShell, export the saved notebooks alongside their sources.

    .\.venv\Scripts\python.exe -m nbconvert --to html starter/Part_I_exploration.ipynb starter/Part_II_explanatory.ipynb

Review both HTML exports locally. Include them alongside their notebooks in the [GitHub repository](https://github.com/groundhog-21/dand-visualization). Use the Kaggle download instructions above to reproduce the analysis.

## Environment and typography

Recreate the environment with Python 3.12.10 and install the pinned packages from the project root.

    py -3.12 -m venv .venv
    .\.venv\Scripts\python.exe -m pip install -r requirements.txt

Both notebooks register Inter locally on each kernel restart. Keep fonts/ beside starter/ and include the font files and OFL.txt when sharing the notebooks. The fonts are also available from the previous Pandas and NumPy project.

