# 📜 Text as Data Module

<!-- EDIT with your badge link -->
[![Notebook check](https://github.com/nureas-blip/Module-3.-Text-as-data/actions/workflows/main.yml/badge.svg)](https://github.com/nureas-blip/Module-3.-Text-as-data/actions/workflows/main.yml)

## Team Members

🦸 Channureas Tan

## What I found

I read 343 Fish and Wildlife Service listing rules published since 1995 and asked whether the agency names climate change as a threat to the species it lists. Of the 340 rules with text, 56% mention climate change, but only 47% contain a passage that the Laya decision model scores as the agency finding it a threat (37% at a stricter cutoff), because many mentions are commenters' claims or background. Before about 2007 almost no listing rule finds climate change a threat; since about 2010 most do. Compared with Delach et al. (2019), the two sources mostly disagree when their latest document for a species was written years after its listing rule.

## Contents

- [esa.ipynb](esa.ipynb): the full analysis
- `prompts/`: my exported conversations with Kilo Code
- `laya_scores.csv`: saved Laya scores for every climate paragraph
- `label_sample.md`: the passages I hand-labeled
- [rubric.md](rubric.md): assignment rubric

## Tools and disclosure

Python with pandas, requests, plotnine and the Federal Register API; the Laya decision model; Kilo Code with deepseek-v4-flash in code mode, which wrote much of the code under my direction, which helped plan the analysis, check results, and draft parts of the written text, marked in the notebook where used. The hand labels are my own.

## Data sources

- Federal Register API — <https://www.federalregister.gov/developers/documentation/api/v1>
- Delach et al. 2019 data — <https://doi.org/10.17605/OSF.IO/R9UCA>
