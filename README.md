# Cascade Catalysis Database

A curated dataset of multi-step catalytic cascade reactions (one-pot, sequential, DKR, deracemization, continuous-flow, …) extracted from scientific literature using AI-assisted data mining.

## Live Website

**[https://sunyrain.github.io/cascade-database/](https://sunyrain.github.io/cascade-database/)**

## Data Overview

The database currently contains:

- **3,810 cascade reactions** from **2,498 articles**
- **8,753 reaction steps** with conditions (T, pH, solvent, time, buffer)
- **6,355 enzyme components** with EC numbers, organisms and UniProt IDs
- Quality tiers: **gold / silver / bronze / reject** (recommended-for-training labels)
- Layer-A (overall): operation_mode, route_domain, target/starting SMILES, overall yield/ee/conversion, global conditions
- Layer-B (per-step): transformation, catalyst components, step conditions and outcome, rxn SMILES, evidence quote
- Compatibility annotation, purpose assessment, and quality control flags

## Schema (per record)

| Field | Description |
| ----- | ----------- |
| `doi` | Source article DOI |
| `mode` | Operation mode (e.g. one_pot_simultaneous, sequential_isolated, continuous_flow) |
| `route` | Route domain (chemoenzymatic, biocatalytic, etc.) |
| `n` | Number of steps |
| `tp_n / tp_s` | Target product name / SMILES |
| `sm_n / sm_s` | Starting material name / SMILES |
| `cat` | Catalyst combination summary |
| `y / ee / conv` | Overall yield / ee / conversion (%) |
| `T / pH / solv / buf / tt` | Global conditions |
| `tier` | Quality tier (gold/silver/bronze/reject) |
| `purpose` | LLM-assessed primary purpose |
| `steps[]` | Per-step records — see `cascade_data.json` for full shape |

## Download

- [JSON (full dataset)](https://sunyrain.github.io/cascade-database/cascade_data.json) — raw data
- CSV (filtered) — click **Download CSV** on the website to export the current view

## Data Source

Data is extracted from published literature using the [Literature-Datamining](https://github.com/sunyrain/Literature-Datamining) pipeline:

1. WoS / Crossref / PubMed harvesting
2. Multi-publisher web scraping (ACS, Elsevier, Wiley, RSC, Nature, Springer, MDPI, TnF)
3. DeepSeek-based fulltext extraction with self-assessment QC
4. PubChem SMILES backfill + UniProt EC/PDB/KEGG enrichment
5. Schema v3 with per-record `quality_control.record_tier`

## License

This dataset is provided for academic research purposes.

## Citation

```
[Citation to be added after publication]
```
