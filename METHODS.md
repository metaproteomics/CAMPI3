# CAMPI3 — synthetic community arm

Benchmarking analysis for the third Critical Assessment of Metaproteome Investigation (CAMPI3).
This folder holds the curated submission data, the community design, and the analysis that
scores submissions against it.

Maintainer: Benoit Kunath (LIH, BioInformatics and AI).

---

## 1. What the benchmark is

Four synthetic microbial communities (Mix A to Mix D) were assembled from a panel of 25
bacterial strains. Bacteria were grown separately, proteins extracted and digested, and the
resulting **peptides** were quantified and mixed in defined proportions. Ground truth is
therefore a peptide-mass composition, which is the same currency that LFQ measures.

Participants received the raw mass spectrometry files and a protein sequence database
covering the 25 candidate strains. They were not told which strains were present in which
mix, nor in what proportion. Each submission reports, per mix, a relative abundance for each
taxon it called, plus optionally an explicitly unresolved fraction.

Participants also returned a description of their search and quantification parameters,
which is what allows the analysis to ask *which methodological choices drive the differences*.

## 2. Community design

`Design_Synthethic.txt` gives ground truth as percentages. `Taxa_Lineage.txt` gives the same
design as integer parts, plus the full NCBI lineage per organism and a `CloseGroup` label.

| | Mix A | Mix B | Mix C | Mix D |
|---|---|---|---|---|
| Organisms present | 16 | 16 | 15 | 15 |
| Design | equimolar (6.25% each) | graded, parts out of 27 (3.70 to 18.52%) | equimolar (6.67% each) | equimolar (6.67% each) |
| Distinguishing feature | — | only graded mix | Organism24 absent | Organism15 absent |

Three features of the design drive the whole analysis and are easy to miss.

**Nine organisms are never present in any mix** (01, 06, 07, 09, 13, 14, 16, 17, 19). They are
36% of the database, included as designed decoys. Five of them have a close relative that *is*
present, so they test cross-mapping specifically: Organism16 shares a genus with the present
Organism03, and Organism01, Organism14, Organism17 and Organism19 share a family with a
present organism. The remaining four (06, 07, 09, 13) have no close present relative and
therefore test unspecific false positives.

**Three groups of strains were chosen deliberately for near-identical proteomes** and are
expected to be hard or impossible to resolve:

- `Burkholderia_pair` — Organism04 / Organism05, always 1:1 in all four mixes.
- `Novosphingobium_pair` — Organism11 / Organism12, 1:1 in A, C, D but **1:5 in Mix B**.
- `Mycolicibacterium_triplet` — Organism23 / 24 / 25, 1:1:1 in A and D, **3:1:1 in B**, **1:0:1 in C**.

So Mix B is the only test of whether a pipeline can recover a genuine abundance *ratio*
between near-identical strains, and Mix C is the only test of whether one member of an
indistinguishable group can correctly be called absent.

**Mixes A, C and D are near-replicates** of one equimolar design and differ only by which
single organism is dropped. They are not four independent replicates, and in the equimolar
mixes the ground truth takes only two values, so correlation-based metrics computed there
are detection metrics rather than quantification metrics. Quantification accuracy is only
meaningfully testable on Mix B.

## 3. Taxonomic ranks

Twenty-two of the twenty-five organisms are unnamed species written as `Genus sp. STRAIN`,
so the species rank already contains the strain and carries no additional information.
The two informative ranks are therefore **strain** and **genus**, not three.

Collapsing to genus merges exactly the three close groups and nothing else, taking 25 taxa
to 20 genera. That makes the *strain-to-genus accuracy gain* a clean diagnostic: a large gain
means a pipeline was defeated only by the deliberately unresolvable groups, a small gain
means it is making genuine cross-genus errors.

One caveat for the methods text: Organism16 is the same genus as the present Organism03, so
it is the single decoy whose misassignment becomes invisible at genus level. Organism17 and
Organism19 remain visible at genus because they are different genera from their present
relatives, which is why genus is the right ceiling and family is too permissive to claim.

## 4. Submissions and inclusion rules

26 submission IDs were expected. **S116 is excluded** from all files and analyses: it returned
non-compositional values (columns summing to 127 to 136%) with taxon assignments that could
not be reconciled to the reference identifiers. Clarification was requested from the
submitters without response.

**S122A and S122B were withdrawn** after the analysis had begun. Files that still contain
them are archived unchanged under `with_S122/`; the working files in this folder do not.

That leaves **23 submissions** in the full set.

### GoodDB subset (19 submissions)

A submission is classified as GoodDB when its **final taxonomic assignments are reported
against the provided reference taxonomy**. The criterion is about the endpoint, not the tool.

Included: S101, S102A, S102B, S103, S104, S105, S106, S107, S108, S109, S110, S111, S112,
S113, S114, S115, S117, S118, S121A.

Excluded, with reasons:

- **S119A, S119B, S120** used Unipept with lowest-common-ancestor resolution against the full
  Unipept taxonomy rather than the provided list.
- **S121B** searched an unrelated database (NCBI Bacteria).
- S101 and S107 also used Unipept for peptide-level inference but mapped the result back onto
  the provided taxonomy with Meta4P, so they are retained.

This split is visible in the data, not only in the metadata: the 19 GoodDB submissions are
exactly those whose `Other` row is zero in all four mixes, whereas all four excluded
submissions reported taxa outside the reference set (13 to 33% of their signal).

## 5. File inventory

| File | Contents |
|---|---|
| `Design_Synthethic.txt` | Ground truth as percentages, 25 organisms x 4 mixes |
| `Taxa_Lineage.txt` | Design as parts, full NCBI lineage, `CloseGroup` label. Transcribed from `Abundance_Mixes.xlsx` |
| `Mix{A,B,C,D}_Ext.txt` | Source tables: 25 organisms, `Ambiguous`, and every additional taxon any participant named, one row each. **Comma decimal separator** |
| `Results_Mix{A,B,C,D}_Consolidated.txt` | 23 submissions. 25 organisms, `Ambiguous`, and all additional taxa rolled into a single `Other` row. Dot decimals |
| `Results_Mix{A,B,C,D}_GoodDB.txt` | Same structure, 19 GoodDB submissions. `Other` is zero throughout by construction |
| `CAMPI3_Synth_ParametersTable_Consolidated.txt` | Participant-reported parameters, verbose free-text vocabulary, 23 rows |
| `CAMPI3_Synth_ParametersTable_Final.txt` | Same, harmonised controlled vocabulary, 23 rows. **Use this one for analysis** |
| `CAMPI3_ParametersTable_GoodDB.txt` | Harmonised parameters, 19 GoodDB rows |
| `CAMPI3_Synthetic_Benchmark.Rmd` | Current analysis |
| `with_S122/` | Archive of every file above as it stood before S122A/S122B were withdrawn |

Row structure of the `_Consolidated` and `_GoodDB` files: `Organism01` to `Organism25`, then
`Ambiguous` (signal the participant explicitly declined to assign) and `Other` (signal
assigned to taxa outside the reference set).

### Conventions

- `Results_*` files use **dot** decimals; `Mix*_Ext.txt` use **commas**.
- Organism labels are `Organism01` in the results files but `Organism_01` in
  `Design_Synthethic.txt`. The analysis normalises by stripping underscores.
- `Ambiguous` and `Other` are kept as rows rather than dropped, because the unresolved
  fraction is a property of the pipeline and is analysed in its own right.

## 6. Analysis approach

Two decisions frame everything and are worth stating explicitly.

**Declaring signal unresolvable is treated as a valid strategy, not as error.** Some pipelines
assign 40 to 50% of signal to `Ambiguous` rather than guessing between indistinguishable
strains. Scoring that as misassignment punishes exactly the behaviour the benchmark should
reward. The analysis therefore uses the framework of classification with a reject option:
every submission gets a **coverage** (the fraction of signal it commits to) and a
**conditional accuracy** (computed on the committed mass, renormalised to 100%). The two are
reported together and never averaged.

**No single composite score is reported.** Accuracy here has at least four independent axes
which trade off against one another, and collapsing them into one number both hides the
trade-off and makes the result depend on arbitrary normalisation choices. The axes are:

1. **Quantification** — compositional distance to the reference, at strain and genus rank.
2. **Detection** — presence/absence performance, reported across a threshold sweep because
   pipelines differ in whether they write `0.00` or `0.01` for a non-detection.
3. **Specificity** — signal misassigned to never-present organisms, split into cross-mapping
   to a close relative and unspecific false positives.
4. **Abstention** — the unresolved fraction.

### Open methodological question: which reference to score against

Several per-organism deviations from the design are essentially universal across all
submissions. In Mix A, against an expected 6.25%, Paenibacillus OV219 and Lysinibacillus
BK089 are reported at roughly 1.7% by every pipeline, while Bacteroides ovatus comes in
around 1.6x and Mitsuaria BK041 around 1.8x expected.

When independently built pipelines agree with each other to within about 1.2x and all
disagree with the design by 4x, the parsimonious reading is that the consensus is right
about the sample and the nominal design is not the composition that reached the instrument.
Peptide-level mixing rules out genome size and lysis efficiency, leaving a
composition-sensitive peptide assay or organism-specific identification efficiency as the
candidates.

The analysis therefore scores everything **twice**, against the nominal design and against a
consensus reference (the per-taxon median across GoodDB submissions), and checks whether the
submission ranking is stable. If it is, the design-based scoring stands with a documented
caveat. If it moves, that is itself a result about the adequacy of nominal designs as ground
truth in metaproteomics benchmarking.

## 7. Curation decisions that need validating with participants

### S121B closure, adjusted via the Ambiguous row

**Needs confirming with the participants before publication.**

S121B's columns originally summed to 84.00, 87.23, 79.30 and 86.55 for Mixes A to D rather
than 100. This was traced back through the curation chain and is inherited from the
submission, not introduced here: the genus-level table received from the participants sums to
83.985 for Mix A, and the species-level table they also provided sums to only 68.9%.

The working hypothesis is that MiCId reports only taxa passing a confidence threshold and
emits no row for signal it could not confidently assign, which makes the shortfall
conceptually identical to an explicitly declared ambiguous fraction. The shortfall has
therefore been **added to the `Ambiguous` row** in the four `_Consolidated` files:

| Mix | Original total | Original Ambiguous | Adjusted Ambiguous |
|---|---|---|---|
| A | 84.00 | 1.97 | 17.97 |
| B | 87.23 | 7.07 | 19.84 |
| C | 79.30 | 0.00 | 20.70 |
| D | 86.55 | 0.00 | 13.45 |

The `Mix*_Ext.txt` files were deliberately **not** adjusted, since they are the faithful
record of what was received. The two file sets therefore differ for S121B by design, and the
table above is the adjustment to reapply if `_Consolidated` is ever regenerated from `_Ext`.

Two things to raise with the participants: whether the missing fraction really is unassigned
signal rather than a truncated table, and why the species-level and genus-level outputs they
sent are not aggregations of one another (single-species genera map near 1:1, whereas
Mycolicibacterium is inflated 1.46-fold and Novosphingobium 2.35-fold, which is what one
expects if the EM was re-run at genus rank rather than summed).

Also noted: their output includes *Homo sapiens* at 2.0% in Mix A and 7.3% in Mix B. It was
dropped during curation rather than assigned to `Other`, on the grounds that a human keratin
contaminant is not a taxonomic error in the same sense. This is a defensible exception but it
should be stated in the methods.

### Strain-level values are imputed for the non-GoodDB submissions

All four non-GoodDB submissions (S119A, S119B, S120, S121B) reported at genus rank. Their
member-strain values were produced during curation by dividing each genus total equally among
its members, for example S121B's Mycolicibacterium total of 21.08% in Mix A becoming
7.0267% three times, and its Novosphingobium total of 7.977% becoming 3.9885% twice.

That split is a curation artefact, not a pipeline result. Consequently:

- **Strain-level scoring excludes these four submissions.** Their within-group split carries no
  information, so a strain-level distance would be measuring the curation rule.
- **Genus-level scoring includes all 23**, because equal division preserves the genus total
  exactly and therefore leaves genus-level composition untouched.
- **Section 8 (the close groups) is GoodDB only**, for the same reason.
- They are retained in the mass-accounting, abstention and off-reference analyses, where they
  are informative and unaffected.

One qualitative finding from them is worth keeping regardless. S121B's raw output names five
*Mycolicibacterium* species, seven *Novosphingobium* species and two *Niastella* species, none
of which are in the provided database. So an unrestricted search space expresses strain-level
ambiguity as **false species diversity**, a third strategy alongside collapsing onto one
member and declaring the group ambiguous.

## 8. Other known issues

- **S120 in Mix D** looks like a row misalignment in the submission itself: Organism01 at
  18.14% and Organism07 at 18.11% with Organism02 at 0.00%, against 11 to 18% for Organism02
  in the other three mixes. Treat as suspect pending confirmation.
- **Organism19 / S121A** was blank in the source for Mixes A, B and C and has been set to 0.
- **S106 in Mix B** sums to 97.60 rather than 100. A rounding artefact in the submission, not
  acted on.
- The consensus reference described in section 6 collapses each close group onto one arbitrary
  member, because submissions split bimodally over which member receives the mass and a
  per-taxon median picks the more popular one. It must be rebuilt at genus rank before it can
  be used as a reference. Pending.
- The identifiability ceiling is not yet known. Counting proteotypic peptides per organism
  and the shared-peptide mass fraction within each close group would convert the central
  question from "did the pipeline match the design" to "did it reach what the data permits".
  This is being computed separately as part of characterising task complexity.

## 9. Reproducing

Open `CAMPI3_Synthetic_Benchmark.Rmd` in RStudio and knit. Paths are relative to the Rmd
location via `here::here()`, so no `setwd()` is needed and the folder can be moved.

Required packages: `tidyverse`, `here`, `knitr`, `kableExtra`, `ggrepel`, `cowplot`,
`RColorBrewer`.
