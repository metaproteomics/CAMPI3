# CAMPI3 — synthetic communities

Data and analysis for the synthetic community arm of CAMPI3.

Four communities (Mix A to Mix D) were built from a panel of 25 bacterial strains. Cells were
grown separately, proteins extracted and digested, and the peptides quantified and mixed in
defined proportions, so the ground truth is a peptide mass composition. Participants received
the raw MS files and a sequence database covering the 25 candidate strains, without being told
which strains were present in which mix or at what abundance.

Three features of the design matter for interpreting the results. Nine of the 25 organisms are
in the database but in none of the mixes, so any signal on them is misassignment. Three groups
of strains were chosen for near-identical proteomes and are expected to be hard or impossible to
resolve. And only Mix B is graded: A, C and D are equimolar, so an even split within an
unresolvable group scores perfectly there without resolving anything.

23 submissions are included. Submissions are pseudonymised (S101, S102A, ...) and organisms are
numbered Organism01 to Organism25; names and full lineage are in `data/Taxa_Lineage.txt`.

## Contents

```
data/          tables used by the analyses
analysis/      R Markdown sources
HTML_Report/   rendered reports
METHODS.md     data provenance, inclusion rules, curation decisions
```

`CAMPI3_Synthetic_Report.Rmd` scores the submissions against the design: mass accounting,
specificity, accuracy at strain and genus rank, detection, and the three close groups.

`CAMPI3_Synthetic_Exploration.Rmd` compares submissions to each other rather than to the truth:
abundance profiles, PCA, hierarchical clustering, Procrustes and Mantel.

## Reproducing

Knit either file from `analysis/`. The data path resolves to `../data` automatically.

Requires `tidyverse`, `knitr`, `kableExtra`, `ggrepel`, `cowplot` and `RColorBrewer`, plus
`vegan`, `pheatmap` and `dendextend` for the exploration document.

## Status

Work in progress, not yet published. Some curation decisions are still to be confirmed with the
participants, and one submission column (S120, Mix D) is known to be wrong and has been left
uncorrected. `METHODS.md` lists these.
