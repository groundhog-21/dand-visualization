# Spotify Tracks data dictionary

This project contains information from the [Spotify Tracks Dataset](https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset), compiled and cleaned by Maharshi Pandya using Python and the Spotify Web API. The database is available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Copyright in individual contents remains with the original authors.

The local file `starter/data/raw/dataset.csv` contains 114,000 rows and 89,741 distinct track IDs. Each row associates a track with a genre. The unnamed first column is a saved row index, excluded from the 20 fields below. Types and observed values come from this CSV. Definitions follow Spotify’s [track metadata](https://developer.spotify.com/documentation/web-api/reference/get-track) and [audio features](https://developer.spotify.com/documentation/web-api/reference/get-audio-features).

## Provenance and file integrity

[Kaggle’s version history](https://www.kaggle.com/api/v1/datasets/view/maharshipandya/-spotify-tracks-dataset) records the initial release (version 1) on October 22, 2022. The exact dates of the Spotify API requests are unknown. The local CSV matches the CSV extracted from Kaggle’s version 1 archive.

SHA-256 of the extracted `dataset.csv` (20,118,244 bytes)

```text
B202FA49909B2D5CEF71A04B1D21243CFEB36414535F2CA9272AA646721177BD
```

## Track and release information

| Field | Type | Observed values or units | Interpretation |
|---|---|---|---|
| `track_id` | Text | Spotify ID | Identifies a track. The same ID can occur in several genres. Different releases of a song can have different IDs. |
| `artists` | Text | Names separated by semicolons | Credited performers. A collaboration can occupy a single field. |
| `album_name` | Text | Release title | Name of the album or release containing the track. |
| `track_name` | Text | Track title | Display name. Titles can repeat across artists and versions. |
| `popularity` | Integer | 0–100 | Spotify’s score at collection. Higher values indicate greater popularity. See [how Spotify scores popularity](#how-spotify-scores-popularity). |
| `duration_ms` | Integer | 0–5,237,295 ms | Track length. Divide by 60,000 for minutes. One distinct track has a recorded duration of zero. It remains in the first interval (0 to under 1 minute). |
| `explicit` | Boolean | True, False | True indicates explicit lyrics. False can include unknown status. |
| `track_genre` | Text | 114 labels | Genre assigned to this row. Categories overlap and each has 1,000 raw rows, so counts cannot establish genre prevalence on Spotify. |

### How Spotify scores popularity

[Spotify’s Web API reference](https://developer.spotify.com/business/documentation/web-api/reference/get-recommendations) identifies two main inputs to the score: total plays and how recently they occurred. Recent listening carries more weight, so a track drawing many listeners now can outrank a past hit. Spotify does not specify the exact weights.

Spotify scores different releases of the same recording independently, such as a single and an album track. The CSV captures a historical score, not a stream count or a current chart position. In *The Anatomy of a Hit*, we investigate whether audio features help explain differences in that score. We cannot infer that Spotify uses those features in its formula.

## Audio scores

All seven scores use a 0–1 scale. The table shows the actual minimum and maximum in this file. The scores describe different properties, so a value of 0.8 does not have the same meaning across columns.

| Field | Type | Observed range | Interpretation |
|---|---|---|---|
| `danceability` | Float | 0–0.985 | Suitability for dancing based on tempo, rhythmic stability, beat strength and regularity. |
| `energy` | Float | 0–1 | Perceived intensity and activity. A slow track can still sound intense. |
| `speechiness` | Float | 0–0.965 | Presence of spoken words. Higher values indicate more speech-like audio. |
| `acousticness` | Float | 0–0.996 | Confidence that the track is acoustic. |
| `instrumentalness` | Float | 0–1 | Estimated likelihood that the track has no vocals. |
| `liveness` | Float | 0–1 | Evidence of an audience in the recording. A high score suggests a live performance. |
| `valence` | Float | 0–0.995 | Musical positivity. Higher scores indicate a more cheerful sound. This does not measure a listener’s emotions. |

## Pitch, dynamics and rhythm

| Field | Type | Observed values or units | Interpretation |
|---|---|---|---|
| `key` | Integer category | 0–11 | Pitch class in chromatic order from C, C♯, D, D♯, E, F, F♯, G, G♯, A, A♯ through B. Zero denotes C. |
| `mode` | Integer category | 0, 1 | Minor = 0 and major = 1. |
| `loudness` | Float | −49.531 to 4.532 dB | Overall track loudness in decibels. Larger values mean louder audio. |
| `tempo` | Float | 0–243.372 BPM | Estimated beats per minute. The correlation analysis retains 157 distinct tracks with a recorded tempo of zero. The file does not establish whether these represent failed estimates. |
| `time_signature` | Integer category | 0, 1, 3, 4, 5 | Estimated beats per bar. Spotify documents 3–7. Treat 0 and 1 as unresolved until checked. The denominator is not supplied. |

## Counting tracks

Overall comparisons keep the first row in CSV order for each `track_id`. For 720 track IDs, popularity varies across rows, so this choice determines the score used. CSV order does not establish which observation was most recent.

Genre comparisons keep the last occurrence of each `track_id` and `track_genre` pair. A track can contribute to several genres but only once within each genre.
