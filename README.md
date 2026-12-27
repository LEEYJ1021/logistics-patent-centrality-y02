# Centrality and Climate-Mitigation Relevance in Logistics Patent Networks

Analysis code and aggregate results for the accompanying manuscript.

## Overview

This repository examines whether structurally central logistics patent families are also more likely to carry Y02 (climate change mitigation and adaptation) tags. It combines citation-network analysis with Latent Dirichlet Allocation (LDA), Louvain community detection, and logistic regression.

**Research questions**

1. Are centrally positioned logistics patent families more likely to be tagged as climate-mitigation technologies?
2. How strongly does network connectivity depend on central families and on climate-tagged families?
3. How persistent are the patterns through which logistics knowledge communities combine?

**Data at a glance:** 57,121 patent documents (filed 2012–2021), consolidated into 45,390 simple families. The main citation network contains 27,894 families and 79,060 links.

## Data availability

Patent records were retrieved from [Lens.org](https://www.lens.org) and are **not redistributed** here. The search query is reported in Supplementary Note S1 of the manuscript.

Raw exports, family-level intermediate files, and fitted LDA models are not included. To rerun the pipeline, place your own Lens.org export in the repository root and check the input file names used by the scripts (`SRC` in `build_families.py`; `lens-all.jsonl` in `community_terms.py`).

Lens.org records are updated over time, so a new export may yield counts that differ from those in the manuscript.

## Repository structure

```text
.
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── Data preparation and checks
│   ├── build_families.py
│   ├── check_lens.py
│   ├── check_network.py
│   └── kappa.py
│
├── Topic modeling
│   ├── topic_k.py
│   └── final_topics.py
│
├── Centrality, tagging, and regression
│   ├── centrality.py
│   ├── y02.py
│   ├── regress.py
│   └── coupling.py
│
├── Robustness
│   ├── robust.py
│   ├── robust2.py
│   ├── patch.py
│   ├── robust_final.py
│   └── r1_supp.py
│
├── Communities, connectivity, and exploratory analyses
│   ├── framework.py
│   ├── community_terms.py
│   ├── community_names.py
│   ├── community_table.py
│   ├── novelty.py
│   └── advanced.py
│
├── Figure scripts
│   ├── make_figures.py
│   └── fig1_fig3.py
│
├── Aggregate results
│   ├── bridge_strength.csv
│   ├── community_terms.csv
│   ├── community_year_counts.csv
│   ├── coupling_results.csv
│   ├── robustness_final.csv
│   ├── table2_communities.csv
│   ├── topic_k.csv
│   ├── topic_year_counts.csv
│   └── y02_by_topic.csv
│
└── figures/                      (PNG and PDF versions)
    ├── Fig1_design
    ├── Fig2_communities
    ├── Fig3_centrality_Y02
    ├── Fig4_disruption
    ├── FigS1_specification_curve
    ├── FigS2_topic_number
    └── FigS3_annual_counts
```

The group headings above are for readability. All scripts and CSV files are located in the repository root.

## Script descriptions

### Data preparation and checks

| Script | Description | Main outputs |
|---|---|---|
| `build_families.py` | Consolidates documents into simple patent families, extracts within-corpus citation links, and draws the samples used to assess retrieval precision | `families.jsonl`, `internal_citations.csv`, `precision_*.csv` |
| `check_lens.py` | Inspects the structure and contents of a Lens.org export | Console output |
| `check_network.py` | Performs descriptive checks on families and citation links | Console output |
| `kappa.py` | Computes agreement between the two raters and lists disagreements | `disagreements.csv` |

### Topic modeling

| Script | Description | Main outputs |
|---|---|---|
| `topic_k.py` | Estimates LDA models across candidate topic numbers with repeated runs and evaluates coherence and stability | `topic_runs.jsonl`, `topic_k.csv` |
| `final_topics.py` | Selects a representative run for a given k and assigns a dominant topic to each family (k = 7, 12, 18) | `doc_topics_k*.csv`, `topics_k*.txt` |

### Centrality, tagging, and regression

| Script | Description | Main outputs |
|---|---|---|
| `centrality.py` | Builds citation networks, computes centrality measures, and summarizes topics | `centrality_families.csv`, `topic_year_counts.csv` |
| `y02.py` | Identifies Y02 tags and summarizes them by topic | `y02_by_topic.csv` |
| `regress.py` | Estimates logistic regressions of Y02 tagging on centrality | Console output |
| `coupling.py` | Computes exact centrality for the alternative network definitions, including bibliographic coupling, and estimates the associated models | `centrality_exact_*.csv`, `coupling_results.csv` |

### Robustness

| Script | Description | Main outputs |
|---|---|---|
| `robust.py` | Earlier version of the robustness tests (development script) | `robustness.csv` |
| `robust2.py` | Robustness tests across outcomes, measures, thresholds, periods, and subsamples | `robustness_v2.csv` |
| `patch.py` | Development utility that derives `robust_final.py` from `robust2.py` | `robust_final.py` |
| `robust_final.py` | Final specification set with Benjamini–Hochberg adjustment | `robustness_final.csv` |
| `r1_supp.py` | Supplementary community tables, annual counts, and inverse probability weighting analysis | `TableS_*.csv` |

`patch.py` does not need to be run, because `robust_final.py` is already included.

### Communities, connectivity, and exploratory analyses

| Script | Description | Main outputs |
|---|---|---|
| `framework.py` | Detects citation communities and computes bridge strength and convergence measures | `community_profile.csv`, `bridge_strength.csv`, `family_framework.csv` |
| `community_terms.py` | Extracts characteristic terms and representative publications for each community | `community_terms.csv`, `community_representatives.csv` |
| `community_names.py` | Supports manual labeling of communities | Console output |
| `community_table.py` | Assembles community labels, the descriptive community table, and annual counts | `community_labels.csv`, `table2_communities.csv`, `community_year_counts.csv` |
| `novelty.py` | Knowledge-diversity analysis and related exploratory tests | `novelty_families.csv`, `h1_h2.csv`, `h3.csv` |
| `advanced.py` | Main path analysis, network removal experiments, and additional exploratory analyses | `main_path_*.csv`, `disruption.csv`, `fsqca_*.csv` |

### Figure scripts

| Script | Description |
|---|---|
| `make_figures.py` | Generates the main and supplementary figures from the pipeline outputs |
| `fig1_fig3.py` | Generates the final versions of Figures 1 and 3; values are entered directly in the script |

## Installation

```bash
git clone https://github.com/LEEYJ1021/logistics-patent-centrality-y02.git
cd logistics-patent-centrality-y02
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Core libraries include NumPy, pandas, SciPy, scikit-learn, statsmodels, NetworkX, igraph, gensim, and Matplotlib.

## Run order

Run the scripts from the repository root.

```bash
# 1. Data preparation
python build_families.py
python kappa.py                  # after both raters complete their files

# 2. Topic modeling
python topic_k.py
python final_topics.py 7
python final_topics.py 12
python final_topics.py 18

# 3. Centrality, tagging, and regression
python centrality.py
python y02.py
python regress.py

# 4. Robustness
python robust2.py
python coupling.py
python robust_final.py

# 5. Communities, connectivity, and exploratory analyses
python framework.py
python community_terms.py
python community_names.py
python community_table.py
python novelty.py
python advanced.py
python r1_supp.py

# 6. Figures (keep this order)
python make_figures.py
python fig1_fig3.py
```

`fig1_fig3.py` must run after `make_figures.py`, because it overwrites Figures 1 and 3 with their final versions.

## Manuscript map

| Manuscript item | Script | Result file |
|---|---|---|
| Table 2 | `framework.py`, `community_table.py` | `table2_communities.csv` |
| Table 3, Table S6 | `community_table.py`, `r1_supp.py` | `community_year_counts.csv` |
| Table 5 | `coupling.py` | `coupling_results.csv` |
| Table 6, Figure 4 | `advanced.py` | |
| Table 7 | `framework.py` | `bridge_strength.csv` |
| Table S1 | `final_topics.py`, `y02.py` | `y02_by_topic.csv` |
| Table S2, Figure S1 | `robust_final.py` | `robustness_final.csv` |
| Table S3 | `r1_supp.py` | |
| Table S5 | `community_terms.py` | `community_terms.csv` |
| Figure S2 | `topic_k.py` | `topic_k.csv` |
| Figure S3 | `make_figures.py` | `community_year_counts.csv` |

## Scope notes

- Some scripts include exploratory or development analyses that are not reported in the manuscript.
- Y02 tags are a classification-based indicator of mitigation or adaptation relevance. They do not measure realized environmental performance.
- The analysis is observational and describes patent-based technological positions.

## License

The code is released under the MIT License (see `LICENSE`). Patent data remain subject to the Lens.org terms of use.
