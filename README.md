# Replication materials for "On the Increasing Partisan Divide of the U.S. Supreme Court"

This repository contains the replication materials for the paper
**"On the Increasing Partisan Divide of the U.S. Supreme Court."**

The repository includes the complete analysis code, a rendered analysis PDF,
and documentation for the source data used in the study.

## Repository contents

- `Analysis.qmd` — Quarto/R source file containing the complete analysis.
- `Analysis.pdf` — rendered version of the analysis.
- `data/` — documentation for obtaining the external source datasets used in the analysis.

## Archived replication package

Version 1.1.0 of these replication materials is permanently archived on Zenodo:

**DOI:** [10.5281/zenodo.22819677](https://doi.org/10.5281/zenodo.22819677)

## Data sources

The analysis uses four externally produced datasets:

1. The Case Salience Index covering 1953–2014.
2. The updated Case Salience Index covering 2015–2024.
3. The Supreme Court Database, 2025 Release 01, Justice-Centered Citation-Organized dataset.
4. The pre-decision salience estimates of Clark, Lax, and Rice (2015), covering 1955–2008.

See `data/README.md` for source information, required filenames, and data-use information.

## Reproducing the analysis

The main analysis is contained in:

`Analysis.qmd`

The analysis is written in R using Quarto.

Required input files should be placed in the `data/` directory using the filenames specified in `data/README.md`.

The analysis creates output in the following directories:

- `figures/`
- `tables/`
- `analysis_data/`

The analysis covers U.S. Supreme Court October Terms 1953–2024.

## Software

The analysis file reports the R version and package versions used for the analysis.

Required R packages include:

- dplyr
- ggplot2
- readxl
- stringr
- purrr
- readr
- tidyr
- tibble
- knitr
- kableExtra
- sandwich
- lmtest
- scales
- devEMF

## License

The analysis code in this repository is released under the MIT License.

Documentation, figures, and other original scholarly materials may be reused
with appropriate attribution.

Third-party source datasets are not covered by the MIT License and remain
subject to the terms specified by their original providers.

## Citation

Citation information for the paper and replication materials will be added upon publication.
