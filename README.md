# Regulatory Spectrum — Custom AI Governance Text-Mining Artefact

## Single-jurisdiction analysis

A configurable Python/Google Colab research instrument for dictionary-based analysis of AI governance documents within any one jurisdiction. Adapted from the EU replication artefact.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/narchondas/regulatory-spectrum-custom-single-jurisdiction/blob/main/Regulatory_Spectrum_Custom_Single_Jurisdiction_v1_1.ipynb)

[Download or view the notebook](Regulatory_Spectrum_Custom_Single_Jurisdiction_v1_1.ipynb)

## Method

Four vocabularies measure safeguards, innovation, mandatory/control and voluntary/soft-law language. Scores range from −100 to +100: X = 100 × (I − S)/(I + S); Y = 100 × (wM − V)/(wM + V). Legal-force calibration values are 1.5 (legislative text), 1.2 (binding executive administrative directives), 0.8 (strategies/plans/communications), 0.7 (guidelines), and 0.6 (voluntary codes/pacts). These are analytical weights, not legal determinations.

## Getting started

Download the notebook and upload it to [Google Colab](https://colab.research.google.com/). Run cells sequentially, specify the jurisdiction, upload searchable English PDFs or UTF-8 text files, and enter document metadata. All uploaded documents are included in the analytical corpus. Export results using the final cells.

## Related research and publications

- [Publication 2 — Trends and patterns of EU AI governance: A text-mining-supported analysis](https://github.com/narchondas/narchondas.github.io/blob/main/Publications/read.md#trends-and-patterns-of-eu-ai-governance-a-text-mining-supported-analysis) (forthcoming 2027). This Custom artefact extends the [EU replication notebook and corpus](https://github.com/narchondas/eu-ai-governance-corpus-v1-3_Replication) to researcher-selected single-jurisdiction corpora.
- [Publication 3 — The Regulatory Spectrum: design, implementation and sensitivity analysis of an NLP tool for mapping AI governance](https://github.com/narchondas/narchondas.github.io/blob/main/Publications/read.md#the-regulatory-spectrum-design-implementation-and-sensitivity-analysis-of-an-nlp-tool-for-mapping-ai-governance) (manuscript in preparation, 2027). This notebook is the Custom single-jurisdiction implementation. The [existing Custom two-jurisdiction implementation](https://github.com/narchondas/custom-ai-governance-regulatory-spectrum-v1-3) remains a separate research instrument.

## Interpretation and limitations

Scores measure relative vocabulary emphasis, not regulatory effectiveness or legal compliance. Corpus selection, translation and document versions affect results. Correlations and clustering are exploratory. Read the methodological introduction in the notebook.

## Version and validation

Version 1.1. Initial execution of the preceding version was reported successful by the author.

## Citation and licence

Author: Nikos Archontas ([ORCID](https://orcid.org/0009-0003-5941-4291)). DOI: https://doi.org/10.5281/zenodo.24894365. Licensed under the [MIT License](LICENSE).


## Zenodo archive and academic citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24894365.svg)](https://doi.org/10.5281/zenodo.24894365)

Archontas, N. (2026). *Regulatory Spectrum — Custom AI Governance Artefact for Single-Jurisdiction Analysis v1.1* (Version 1.1) [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.24894365
