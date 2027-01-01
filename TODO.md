# The Anatomy of a Hit

**To what extent can a track’s popularity be explained by its musical and acoustic characteristics?**

Udacity · Communicate Data Findings · Course deadline January 9, 2027

Both analyses are complete. **Next up — complete the final submission checklist and verify the Git remote.**

## Final checks and submission

- [x] Restart each notebook in a fresh kernel and run all cells independently from the starter folder. Check indentation, relative paths, results, captions and readability. Save both notebooks with outputs.
- [x] Export Part I to HTML and refresh Part II’s HTML after the final run. Keep both exports beside the notebooks and hide code in the Part II presentation. Open both exports and check the figures, links and layout.
- [ ] Complete the final submission checklist. Optionally gather feedback and record any design changes.
- [ ] Verify that the Git remote points to [groundhog-21/dand-visualization](https://github.com/groundhog-21/dand-visualization). The local origin still uses the original repository name.
- [ ] Review, commit and push the final files. Include both notebooks and HTML exports, the README, data dictionary, requirements, stylesheet, fonts and font license. Exclude the CSV and virtual environment.
- [ ] Verify the public repository from a fresh clone using the README instructions. Download and open both HTML exports.
- [ ] Submit the GitHub repository link through Udacity and confirm receipt.

## Completed work

### Preparation

- [x] Verify Kaggle version 1 and the extracted CSV checksum. Record the publication date, unknown collection date and treatment of zero durations and tempos in the [data dictionary](DATA_DICTIONARY.md).
- [x] Update the [README](README.md) with findings, design decisions, attribution and reproduction instructions.
- [x] Credit the Spotify Tracks Dataset and document all 20 fields in the [data dictionary](DATA_DICTIONARY.md).
- [x] Configure Python 3.12.10, the virtual environment, Inter fonts, shared stylesheet and chart formatting function.

### [Part I · Exploratory analysis](starter/Part_I_exploration.ipynb)

- [x] Inspect missing values, types and duplicates. Document equal genre counts, overlapping labels and the first-row rule for conflicting popularity scores.
- [x] Explore popularity and explicit content with a histogram and count plot. Investigate zero popularity scores.
- [x] Compare popularity by explicit label and duration using violin, scatter and box plots. Examine nine audio features in a correlation heatmap.
- [x] Compare danceability and popularity across six genres using faceted scatter plots. Count each track once per genre.
- [x] Plot popularity against energy with valence encoded by color. Retain all unique tracks and address overplotting with transparency.
- [x] Complete all three section reviews, conclusions and reflection on the exploratory process.

### [Part II · Explanatory analysis](starter/Part_II_explanatory.ipynb)

- [x] Add the byline, two-song opening, dataset context and independent data preparation.
- [x] Present three findings on duration, audio features and danceability across genres. Match Part I’s styling and add takeaway titles and supporting captions.
- [x] Return to the opening question in the conclusion, outline future research and proofread the narrative.
- [x] Generate the [Part II HTML presentation](starter/Part_II_explanatory.html).

### Rubric review

- [x] Review both notebooks against the Udacity rubric. Part I contains eight figures covering all required chart types. Part II presents three findings from Part I.
