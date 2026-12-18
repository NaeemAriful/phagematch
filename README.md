# PhageMatch

**A graph-based machine learning framework for predicting phage–bacteria interactions and designing phage cocktails against drug-resistant *Klebsiella pneumoniae*.**

CSE Innovation Track · Poster Exhibition · BRAC University · 19 December 2026

**Authors:** Samara Shahjeen Huq (23301214) · Ariful Islam Naeem (24141141)
Department of Computer Science and Engineering, BRAC University

> **Project stage: proposal and design.** PhageMatch has not been trained or evaluated yet, so there are no PhageMatch accuracy results. Figures quoted on the poster come from published studies (see References). It is a screening aid: laboratory verification is required before any clinical use.

## Try it

Interactive diagrams: **https://naeemariful.github.io/phagematch/**

| Diagram | What it shows |
|---|---|
| [Workflow](https://naeemariful.github.io/phagematch/workflow.html) | One patient isolate to a lab-ready phage shortlist, including the confidence check and fallback path |
| [Data flow](https://naeemariful.github.io/phagematch/dataflow.html) | How public data becomes a feature table and a trained model, and how a new genome is scored |
| [Cocktail design](https://naeemariful.github.io/phagematch/cocktail.html) | The greedy set-cover loop that picks the fewest phages covering the most strains |

Tap any box in a diagram to see what it does.

## Poster

- [`poster/PhageMatch_Poster_36x48.pdf`](poster/PhageMatch_Poster_36x48.pdf): print-ready, 36 × 48 in, portrait
- [`poster/PhageMatch_Poster_Editable.pptx`](poster/PhageMatch_Poster_Editable.pptx): editable version (text boxes and shapes, no images); opens in PowerPoint and can be imported into Canva
- [`poster/preview.png`](poster/preview.png): low-resolution preview

## The idea in short

Phages are viruses that kill bacteria, but each phage infects only some strains, so picking one for a patient means slowly testing a whole library. PhageMatch treats this as **link prediction on a bipartite graph** (phages on one side, bacterial strains on the other, an edge where a phage infects a strain), the same kind of problem recommender systems solve.

1. **Data:** public phage × strain infection matrices, including true negatives, plus genomes.
2. **Features:** k-mer counts, capsule type (Kaptive), anti-phage defence systems (DefenseFinder), CRISPR spacer matches (BLAST-style alignment), receptor-binding proteins. One table row per phage–strain pair.
3. **Models:** gradient boosting and graph models, compared with matrix factorisation and published host-prediction baselines.
4. **Honest evaluation:** leave-one-strain-out, leave-one-phage-out and a South Asian geographic hold-out; report Precision@k and PR-AUC.
5. **Calibration:** probabilities that reflect real confidence; low-confidence cases fall back to the normal full screen.
6. **Cocktail design:** greedy set cover chooses the fewest phages that cover the most strains.
7. **Lab confirmation:** only the top-k picks are spot-tested; a clinician decides.

## Repository contents

| Path | Purpose |
|---|---|
| `index.html` | Landing page for the QR code on the poster |
| `workflow.html`, `dataflow.html`, `cocktail.html` | Self-contained interactive diagrams (no server needed) |
| `poster/` | Poster PDF, editable PPTX and preview |

## References

1. Murray CJL, et al. Global burden of bacterial antimicrobial resistance in 2019. *Lancet* 2022.
2. Gordillo Altamirano FL, Barr JJ. Phage therapy in the postantibiotic era. *Clin Microbiol Rev* 2019.
3. Boeckaerts D, et al. Prediction of *Klebsiella* phage–host specificity at the strain level. *Nat Commun* 2024;15:4355.
4. Gaborieau B, et al. Prediction of strain-level phage–host interactions across the *Escherichia* genus using only genomic information. *Nat Microbiol* 2024;9(11):2847–2861.
5. Wyres KL, et al. Identification of *Klebsiella* capsule synthesis loci from whole genome data. *Microb Genom* 2016.
6. Tesson F, et al. Systematic and quantitative view of the antiviral arsenal of prokaryotes. *Nat Commun* 2022.

The interactive diagrams are rendered with [Archify](https://github.com/tt-a1i/archify), whose notice is embedded in each HTML file.
