# My first analysis

**Name:** Yara AlHallak

**Date:** 20/12/2026

## What the script does
The script reads gene count data from `data/example_counts.csv` and sample group labels (`control` and `treated`) from `data/samples.csv`. It calculates the mean expression per condition and the `log2_fold_change` for each gene, sorts the genes from lowest to highest fold change, prints the summary table, and saves it locally to `results_summary.csv`.

## What I found
- The gene with the largest increase in the treated samples is: `MYC` (log2 fold change = `1.16`)
- The gene with the largest decrease is: `CDKN2A` (log2 fold change = `-1.30`)

## How to run it
```bash
git clone [https://github.com/Yara-95/lsma-github-practice.git](https://github.com/Yara-95/lsma-github-practice.git)
cd lsma-github-practice
python python/summary.py

- Positive `log2_fold_change` indicates higher expression in treated samples (`MYC`), while negative values indicate lower expression (`CDKN2A`).
