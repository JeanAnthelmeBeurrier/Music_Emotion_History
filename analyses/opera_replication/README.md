## Opera Aria Corpus — Replication analysis (1600–1950)

## Summary

The Opera Aria Corpus was constructed to assess the robustness of the findings obtained in the Yale Classical Archives Corpus (YCAC) in the study *The Rise and Fall of Positive Emotion in Western Classical Music (1600–1920)*.

The corpus covers the period 1600–1950 and is used to replicate both the association between musical mode and lyrical emotional valence and the historical evolution of major-mode usage.

This directory contains the data, code and figures associated with these replication analyses.

## Repository structure

### Data construction

The notebooks used to construct the Opera Aria Corpus are located in `data/construction/opera_arias_construction/`.

Musical scores were manually collected from the International Music Score Library Project (IMSLP). Each score was individually assessed for readability and image quality before conversion into MusicXML using Audiveris.

`OPERA Slices.1600-1950.ipynb` contains the code used to compute musical features from MusicXML scores, following a slice-based tonal analysis designed to approximate the original YCAC methodology.

The main functions are:

- `build_ycac_slices()` — Segmentation of musical scores into slices.
- `compute_window_key_results()` — Local key estimation using overlapping windows of eight slices and the Bellman–Budge key profiles.
- `assign_local_keys_from_windows()` — Assignment of local keys and identification of ambiguous cases.
- `percentage_minor_from_slices()` — Computation of the proportion of minor-mode slices among slices with valid local mode assignments.

The proportion of major-mode slices is calculated as the complement of the proportion of minor-mode slices.

### analyses/

`Opera 2.ipynb` contains the analyses conducted on the 1600–1750 subset of the Opera Aria Corpus, including LLM-based emotional valence annotation, validation against human ratings and comparisons with the YCAC results.

`Opera 3.ipynb` contains the analyses conducted on the full Opera Aria Corpus (1600–1950), including the historical evolution of emotional valence and musical mode.

`Opera Slices.ipynb` is the main analysis notebook. It contains the validation of musical indicators against lyrical emotional valence, the historical evolution of global mode and the proportion of major-mode slices, and the supplementary robustness analyses.

These robustness analyses include:

- Exclusion of the most represented composers.
- Estimation of historical peak years and confidence intervals.
- Separate analyses of the initial rise and subsequent decline.
- Sensitivity analysis excluding works composed before 1650.
- Sensitivity analysis addressing the overrepresentation of arias between 1721 and 1735.
- Sensitivity analysis excluding potentially overlapping works with the YCAC and identified non-operatic works.

### data/

Main analytical dataset:

`Opera_Aria_Corpus_1600_1950_Cues.csv`

The main analytical sample contains 468 works by 67 composers, with musical features, lyrics and emotional valence scores.
