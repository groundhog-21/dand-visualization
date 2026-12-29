# Spotify Tracks · Communicate Data Findings

## Preparation

- [x] Select the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset/data) and save starter/data/raw/dataset.csv.
- [x] Download the classroom ZIP, check both notebooks and compare their prompts with the working outlines. Originals are in Project Documentation/Udacity Templates.
- [x] Credit the dataset in the README and both notebooks. Document all 20 fields in DATA_DICTIONARY.md.
- [ ] Verify the dataset version and collection date if available. Keep the CSV out of Git.
- [ ] Add the final title and byline to Part II. In Part I describe the structure, features of interest and supporting variables.
- [ ] Reproduce the initial checks. Distinguish 450 duplicate rows from 16,299 track IDs with multiple genres. Count each track once for overall audio features and once per genre for comparisons. Investigate conflicting popularity values before using that score.
- [ ] Check the incomplete record, zero tempo or duration and long tracks. Document decisions. Equal raw counts per genre cannot measure Spotify-wide genre prevalence.
- [x] Choose the central research question for *The Anatomy of a Hit*.

### The Anatomy of a Hit

**To what extent can a track’s popularity be explained by its musical and acoustic characteristics?**

Use Spotify’s popularity score at collection as the outcome. Compare patterns across all tracks and within genres. Explore whether energy, danceability and valence vary by genre and how those differences relate to popularity.

## Part I

- [ ] Inspect missing values, duplicates, types, category order and outliers. Document exclusions and save any cleaned data in starter/data/processed.
- [ ] State assumptions before each section. Pair each chart with a question and observations.
- [ ] Explore distributions with a histogram and count plot.
- [ ] Compare pairs with a scatter plot, box plot and heatmap.
- [ ] Explore multiple features with a facet plot and a scatter plot using multiple encodings.
- [ ] Answer the template questions about unusual distributions, transformations, relationships among supporting features and surprising interactions. Reflect on the exploration and summarize findings.

## Part II and submission

- [ ] Select 3â€“5 questions and matching figures from Part I. Organize them around one theme.
- [ ] Polish the charts, explain the findings in plain language and check every claim against Part I.
- [ ] Complete the README with source, wrangling, all findings, presentation insights and design changes.
- [ ] Restart and run both notebooks independently. Export both to HTML beside the notebooks and inspect the results.
- [ ] Check the rubric and verification list, seek optional feedback and assemble a tested ZIP in submission/.
