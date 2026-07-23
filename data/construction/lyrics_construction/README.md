# Lyrics Construction (from the Lieder.net lyrics database)

### Summary

This folder contains the notebooks used to collect, clean, and match lyrics with the vocal works contained in the Yale Classical Archives Corpus (YCAC).

Among the 1,175 vocal pieces in the YCAC, we collected lyrics for 893 works. Of these, 219 texts were obtained from the LiederNet lyrics database, while the remaining lyrics were collected through additional web scraping and data cleaning procedures.

Importantly, the texts collected from the LiederNet database are not only Lieder, but also include texts associated with overtures, concertos, symphonies, and other musical works.

### Worklow

Users do not need to run these notebooks to reproduce the analyses presented in the paper. The final processed datasets are already provided in the processed folder.

To read these notebooks, follow the order indicated by the numbering in their filenames (_1, _2, and _3).

### Datasets

`ycac_lieder_FULL_with_sadness_gpt_FINAL.csv`

This dataset contains the 893 YCAC musical works matched with their lyrics and annotated with emotional valence scores by an LLM. This is the main dataset.

`ycac_lieder_FULL_acoustic_cues_plus_sadness_FINAL_884.csv`

This dataset contains the 884 pieces from the YCAC with their lyrics and all the musical features we computed such as the proportion of major-mode slices within a piece.





