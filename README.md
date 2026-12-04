## Study title

The Rise and Fall of Positive Emotion in Western Classical Music (1600–1920)

![Historical trajectory](Figures/main/Figure%203.YCAC_FINAL.png)

## Summary

This repository contains the data, code and figures used in the study *The Rise and Fall of Positive Emotion in Western Classical Music (1600–1920)*.

We first confirmed through sentiment analysis of vocal lyrics that the musical mode is robustly associated with emotional valence (major with positive valence, minor with negative), with the proportion of major-mode slices within a piece emerging as the strongest musical predictor of emotional valence. We then traced the historical evolution of mode and uncovered an inverted U-shaped trajectory characterized by a rise in the proportion of major-mode slices, peaking around 1790, followed by a marked and sustained decline thereafter. This historical pattern remained robust after accounting for composer-level differences, listening context and musical genre, and was replicated in a newly constructed corpus of opera arias spanning the period 1600–1950.

## Repository structure

## data/

### Raw YCAC data

The raw YCAC slice files (`YCAC_all`) are not redistributed in this repository because several files exceed GitHub's file size limit.

They can be downloaded from the Yale Classical Archives (YCAC):

https://ycac.yale.edu/

After downloading, place the folder as:

data/raw/YCAC_all/

The construction notebooks in `data/construction/` assume this directory structure.

### Processed datasets:

**YCAC**

`ycac_metadata_w_date_mode.csv` — Date and Mode

`with_cues.csv` — Musical Features

`ycac_lyrics_emotional_valence_final_704.csv` — Musical Features, Lyrics and Emotional Valence Scores (final cleaned dataset of 704 works)

**Opera Aria Corpus** (Replication corpus)

`Opera_Aria_Corpus_1600_1950.csv` — Date, Mode, Lyrics and Emotional Valence Scores

`Opera_Aria_Corpus_1600_1950_Cues.csv` — Musical Features and Emotional Valence Scores (468 works)


## analyses/

Contains all notebooks and scripts used to reproduce the analyses.

## figures/

Contains all main and supplementary figures.

## Workflow

1. See `data_construction/` for details on dataset construction and cleaning.

2. Load the processed datasets from `data/processed`.

3. Run the analysis notebooks in the following order:

**YCAC:** `ycac_metadata` → `mode_evolution` → `emotional_valence` → `musical_features` → `listening_context`

**Opera Aria Corpus:** `opera_replication`

See the README file in the `opera_replication` folder for detailed instructions.

4. The notebooks reproduce all figures and statistical analyses reported in the manuscript.


