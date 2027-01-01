# The Anatomy of a Hit

**To what extent can a track’s popularity be explained by its musical and acoustic characteristics?**

Udacity · Communicate Data Findings · Course deadline January 9, 2027

**Next up — Part I, Question 6.** Six figures are complete across five questions. The two remaining figures cover the multivariate requirements.

## Part I · Finish the exploration

- [ ] **6. Does the relationship between danceability and popularity vary across genres?** State an expectation and select a small set of genres with a brief rationale. Start from `df` and count each `track_id` once per `track_genre`. Using `df_uniq` here would discard valid genre labels. Use common axes, transparent points and a short comparison of the panels.
- [ ] **7. How do energy and valence relate to popularity?** Use `df_uniq` for a scatter plot with energy and valence on the axes and popularity encoded by color. State an expectation, label the color scale and manage overplotting. Document any sampling and describe the observed pattern.
- [ ] Complete the multivariate review. Which relationships changed when a third variable was introduced? What surprised you?
- [ ] Write the conclusions. Answer the main question, distinguish association from causation and reflect on how the duration box plots clarified the scatter plot.

## Part II · Tell the story

- [x] Set up the [explanatory notebook](starter/Part_II_explanatory.ipynb) with the title, guiding question, attribution, fonts and stylesheet.
- [ ] Add the byline and dataset overview. Reproduce the preparation so Part II runs independently.
- [ ] Choose 3–5 questions and matching figures from Part I. A possible thread is how much popularity varies even among tracks with similar characteristics. Start with the popularity distribution, then consider duration and the strongest multivariate finding.
- [ ] Polish each figure with a takeaway title, readable labels, units, annotations, caption and legend where needed. Check claims against Part I and write the closing takeaway.

## Final checks and submission

- [ ] Check the dataset version and collection date if documented. Record any unknowns. Mention the equal raw genre counts, overlapping labels and first-row rule for conflicting scores. Explain the treatment of zero durations and tempos where relevant.
- [ ] Update the [root README](README.md) with a short summary of preparation, findings, presentation choices and setup. Keep detailed observations in the notebooks.
- [ ] Remove template prompts and setup diagnostics. Restart each kernel and run all cells independently. Check counts, captions, chart readability and relative paths.
- [ ] Export both notebooks to HTML beside their sources and inspect each export.
- [ ] Review the rubric and verification checklist. Optionally collect feedback and note any resulting design changes.
- [ ] Verify the Git remote and review the final commit before pushing. Include both notebooks and HTML exports, README, dictionary, stylesheet, fonts and license. Keep the CSV and virtual environment out of Git.
- [ ] Check the public repository from a fresh clone using the README instructions. Verify that both HTML files can be downloaded and opened.
- [ ] Submit [the GitHub repository link](https://github.com/groundhog-21/dand-visualization) through Udacity and confirm receipt.

## Completed work

- [x] Select the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data). Keep the original CSV in `starter/data/raw/` outside Git. Credit the source and document all 20 fields in the [data dictionary](DATA_DICTIONARY.md).
- [x] Review the official templates and rubric. Configure Python 3.12.10, Inter, the shared stylesheet and the Part I formatting function.
- [x] Inspect missing values, types and duplicate rows in [Part I](starter/Part_I_exploration.ipynb). Retain the first row per track ID for overall analysis (89,741 tracks from 114,000 rows). Preserve the original genre assignments in `df`.
- [x] **1. Popularity histogram.** Investigate the peak at zero and explain why those tracks remain.
- [x] **2. Explicit content count plot.** Show the proportion labeled explicit.
- [x] **3. Violin plot.** Compare popularity distributions by explicit label.
- [x] **4. Scatter plot and box plots.** Examine the full duration range and compare popularity across 13 intervals. These facets show two variables, so Question 6 still needs a multivariate facet plot.
- [x] **5. Correlation heatmap.** Compare nine audio features with popularity and complete the bivariate review.
