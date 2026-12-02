# Tumour Microbiome Signatures Associated with PD-L1 Expression in Oral SCC

A reproducible secondary analysis of the public supplementary data from Michikawa et al. (2022), focused on the relationship between tumour *Fusobacterium* relative abundance and CD274 (PD-L1) RNA expression in oral tongue squamous cell carcinoma.

## Research question
Among oral tongue SCC tumour samples, is genus-level *Fusobacterium* relative abundance associated with CD274 RNA expression, and how does CD274 expression relate to MCP-counter immune-cell scores?

## Important phenotype limitation
The supplied supplementary files provide CD274 RNA expression but do **not** provide a verified patient-level PD-L1 immunohistochemistry (IHC) positive/negative classification or CPS/TPS score. Therefore this repository uses continuous CD274 RNA expression and an explicitly exploratory median-split `RNA_high`/`RNA_low` grouping. These groups must never be described as IHC-positive/IHC-negative.

## Data provenance
The 14 supplementary files (`mmc1`–`mmc14`) supplied for this project are retained under `data/raw/`. The primary matched dataset is reconstructed from: `mmc4.xlsx` (taxon relative abundance), `mmc10.xlsx` (CD274 RNA expression), `mmc2.xlsx` (clinical metadata), and `mmc11.xlsx` (MCP-counter immune scores).

## Reproduce
```bash
python -m pip install -r requirements.txt
python scripts/run_analysis.py
```

The script writes a matched sample-level CSV, summary statistics, exploratory taxon and immune correlation tables, and a scatter plot under `data/processed/` and `results/`.

## Current primary analysis
- Exact sample-ID matching across tumour 16S and tumour RNA-seq records.
- Spearman correlation: genus *Fusobacterium* relative abundance vs CD274 RNA expression.
- Exploratory median split of CD274 RNA expression and Mann–Whitney U comparison.
- Exploratory *Fusobacterium*-labelled taxon-level correlations with Benjamini–Hochberg FDR. Genus and species/subspecies rows are kept separate; overlapping taxonomic levels are not summed.
- CD274 RNA vs MCP-counter immune-score Spearman correlations with BH FDR.

## Interpretation safeguards
- Relative abundance is compositional and is not absolute bacterial load.
- Observational association does not establish microbial causality.
- The cohort is small (approximately 33 tumours); multivariable models and broad discovery claims require restraint.
- The supplied table is relative abundance, not raw feature counts. Do not run count-based ANCOM-BC2 on these values as if they were raw counts. A future reanalysis using raw OTU counts is preferred for formal differential-abundance discovery.
- The primary genus-level result is kept distinct from species/subspecies exploratory results.

## Reference
Michikawa C, et al. *Fusobacterium is enriched in oral cancer and promotes induction of programmed death-ligand 1 (PD-L1).* Neoplasia. 2022;31:100813. https://doi.org/10.1016/j.neo.2022.100813 (PMID: 35834946; PMCID: PMC9287628).

## Repository structure
- `data/raw/`: original supplementary workbooks/docx supplied for analysis.
- `data/processed/`: sample-matched analysis table.
- `scripts/`: reproducible analysis code.
- `results/`: machine-readable statistical outputs and figures.
- `docs/`: protocol, data dictionary and limitations.
