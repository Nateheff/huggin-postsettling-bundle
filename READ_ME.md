# Post-settling distribution analysis

Analyzed 40 problems and 9,714 token positions. The primary fixed cohort has 9,574 positions in 40 problems, with 24 additional loops and at least one further observation beyond the displayed window. 9,632 selected positions have a confirmed final constant top-1 suffix; 82 lack 5 confirming observations. 3,059 are already settled at the first recorded loop, so their earlier settling time is unobserved.

## What these figures measure

1. `01_settled_is_not_stationary`: the final-distribution distance remaining at top-1 settling, and the fraction of the entire observed JS-distance path traversed strictly afterward. The ECDF weights each problem equally; scatter points are individual positions.
2. `02_after_settling`: full-vocabulary adjacent-loop JS, remaining JS to the final loop, and winner confidence. Cohort membership is fixed across all plotted lags. Each problem is weighted equally; bootstrap resampling is by problem, not by correlated token position.
3. `03_confidence_or_alternatives`: exact JS decomposition into winner-versus-rest probability change and changes among conditional alternatives, appropriately weighted by their mass. The right panel shows the alternative share of each step and of the remaining endpoint difference. Fractions are ratios of equal-problem means (not means of per-token ratios); they are hidden below ten times the roundoff tolerance and should always be read with absolute magnitudes.
4. `postsettling.html`: a self-contained offline explorer. Choose a problem and click any generated token position; inspect its confidence, full-distribution changes, JS components, entropy, and predicted token identity. Suggested cases are deliberately selected by disclosed criteria, not representative random samples.

## Scope and numerical limits

The original cache stores full-vocabulary JS divergences, top-1 identities/probabilities, and entropy. It does not store the full probability vectors. Consequently this report cannot recover probabilities, rankings, TV distances, or pairwise distances for arbitrary alternative vocabulary tokens. No top-k approximation or renormalized shortlist is being substituted for the full distribution.

For a fixed winner, with probabilities a and b in consecutive loops, JS(full) = JS(Bernoulli(a), Bernoulli(b)) + alternative component. The latter is the pooled tail mass times a generally unequally weighted JS of normalized tails. It separates redistribution from a pure change in winner mass. It does not name what the alternatives mean. A change in winner mass can be an increase or decrease; the green component is not automatically sharpening.

The step arriving at the settling loop is excluded from all post-settling transition summaries. Step metrics at aligned lag zero are undefined, not zero. Settling is retrospective argmax stability through the measured cap, not correctness, semantic completion, causal necessity, or evidence of stability beyond that cap. The endpoint remains a reference distribution, not a proven equilibrium. Late flips lacking enough confirmation are flagged, not counted as settled. Existing replay/generation disagreements are retained and marked: this is analysis of replay readouts at generated-prefix positions.

Raw float32 summaries can produce tiny negative JS decomposition residuals. The tolerance is 3e-07 nats: small roundoff is reconciled while preserving the saved full JS; larger inconsistencies are excluded from decomposition and counted. There were 16,907 tiny step clips and 0 material step inconsistencies. Conditional alternative entropy is not shown when remaining tail mass is below 1e-05, where normalization amplifies rounding. JS magnitudes near float32 resolution should not be interpreted as significant computation.

JS uses natural logarithms (maximum ln 2). Its square root is a distance; cumulative square-root JS is a path length, not probability mass moved, elapsed compute, or an additive change in likelihood. Bootstrap bands reflect variation among these sampled problems conditional on one model and this generation procedure, not independent model replication. Token-role and whole-answer correctness fields are inherited metadata, not causal labels. No examples were regenerated.

## Reproducibility

`tokens.csv` has one record per prediction position, including settling, cohort eligibility, replay agreement, and full-window descriptive statistics. `example_lag_metrics.csv` contains the per-problem means used for inference. `aligned_summary.csv` contains the plotted equal-problem means and bootstrap intervals. `problems.csv` and `input_manifest.json` document coverage, checks, and hashes. The PDF figures are vector exports with rasterized scatter points. The HTML embeds exact float32 metric arrays; it makes no network requests.

To explore sensitivity, rerun with a new output directory and different `--horizon`, `--confirmation`, or `--exclude-roles` settings. The defaults include all token roles. Never compare horizons as though their selected cohorts were identical.
