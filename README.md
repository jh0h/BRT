# Bayesian representer theorem: simulation code

R Markdown code for the two simulation studies in the paper on the Bayesian representer theorem.

| Experiment | File | What it does |
|---|---|---|
| 1. Decomposition | `exp1_decomposition/exp1_decomposition.Rmd` | Verifies the posterior decomposition of Theorem 2.2 analytically and by Monte Carlo, and plots the decomposition of posterior sample paths and of the posterior variance. |
| 2. Finite-rank models | `exp2_finite_rank/exp2_finite_rank_uncertainty.Rmd` | Compares the full GP, subset of regressors (SoR) and the relevance vector machine (RVM) in coverage, interval width, RMSE and CRPS over the data, gap and extrapolation regions. |

Both experiments use a Matérn 5/2 kernel (length scale 0.15), prior variance 1, noise standard
deviation 0.1, and 16 design points in [0, 1] with the interval (0.45, 0.70) left empty.

## Requirements

- R 4.0 or later, and pandoc (bundled with RStudio)
- R packages: `rmarkdown`, `knitr`, `ggplot2`, `gridmicrotex` (used in experiment 1 for LaTeX labels)

```r
install.packages(c("rmarkdown", "knitr", "ggplot2", "gridmicrotex"))
```

The code was last run with R 4.5.2 on macOS (Apple Silicon), with ggplot2 4.0.1,
gridmicrotex 0.2.0, knitr 1.50 and rmarkdown 2.30.

## Running

Knit each file in RStudio, or run from the repository root:

```sh
Rscript -e 'rmarkdown::render("exp1_decomposition/exp1_decomposition.Rmd")'
Rscript -e 'rmarkdown::render("exp2_finite_rank/exp2_finite_rank_uncertainty.Rmd")'
```

Each run writes an HTML report next to the Rmd file, with the tables and the session
information, and saves the figures as PDF files in the same folder:

- experiment 1: `sim1-paths_revision2.pdf`, `sim1-variance_revision2.pdf`
- experiment 2: `sim2-coverage_revision1.pdf`, `sim2-sd_revision1.pdf`

## Reproducibility

Both files call `set.seed(20261002)`.

The three Monte Carlo check values in experiment 1 (chunk `check-mc`) can differ slightly
between platforms. The posterior draws are built from the eigenvectors of the Gram matrix
returned by `eigen()`, which are determined only up to sign, and LAPACK builds may return
different signs. Every choice of sign gives the same distribution, so only the realised draws
change. The analytic check and the tables do not depend on the signs, and neither does
experiment 2.
