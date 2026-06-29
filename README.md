# salmonella-structure-pipeline-
# Salmonella Structure Pipeline

Genome-guided structural prioritization and ligand optimization pipeline for multidrug-resistant *Salmonella enterica* isolates from Brazilian poultry.

## Overview

This repository contains a reproducible computational workflow developed to integrate antimicrobial resistance phenotype, whole-genome sequencing, resistome/virulome profiling, structural target prioritization, molecular docking, BRICS-based analog generation, redocking, and protein–ligand interaction analysis.

The pipeline was applied to multidrug-resistant *Salmonella enterica* isolates belonging to the serovars *Salmonella Heidelberg* and *Salmonella Minnesota* recovered from the Brazilian poultry production chain.

## Study Design

The workflow follows the sequence below:

1. Selection of multidrug-resistant *Salmonella enterica* strains
2. Genome quality control and de novo assembly
3. Functional annotation and resistome/virulome screening
4. Identification of resistance, virulence, biofilm, efflux, and plasmid-associated determinants
5. Selection of molecular targets for structural analysis
6. Experimental structure retrieval or protein structure prediction
7. Receptor and ligand preparation
8. Molecular docking with GNINA
9. BRICS-based analog generation with RDKit
10. Redocking of prioritized analogs
11. Protein–ligand interaction profiling with PLIP
12. Final prioritization of candidate complexes for downstream molecular dynamics

## Selected Strains

The main analysis focused on five multidrug-resistant *Salmonella enterica* strains:

| Strain | Serovar         | Year | Origin                    |
| ------ | --------------- | ---: | ------------------------- |
| SH16.3 | *S. Heidelberg* | 2016 | Santa Catarina, Brazil    |
| SH23.6 | *S. Heidelberg* | 2023 | Rio Grande do Sul, Brazil |
| SM23.7 | *S. Minnesota*  | 2023 | Paraná, Brazil            |
| SM23.8 | *S. Minnesota*  | 2023 | Rio Grande do Sul, Brazil |
| SM23.9 | *S. Minnesota*  | 2023 | Paraná, Brazil            |

## Prioritized Molecular Targets

The main structural targets included:

| Gene / determinant | Protein target | Representative strain | Structure source |
| ------------------ | -------------- | --------------------- | ---------------- |
| *blaCTX-M-2*       | CTX-M-2        | SH16.3                | ColabFold model  |
| *spvC*             | SpvC           | SH16.3                | PDB 4HAH         |
| *acrB*             | AcrB           | SH23.6                | PDB 6Z12         |
| *blaCMY-2*         | CMY-2          | SH23.6                | PDB 1ZC2         |
| *sul2*             | Sul2           | SH23.6                | PDB 7S2K         |

## Repository Structure

```text
salmonella-structure-pipeline/
├── data/
│   ├── raw/
│   ├── processed/
│   └── metadata/
├── results/
│   ├── assemblies/
│   ├── resistome/
│   ├── structures/
│   ├── docking/
│   ├── analogs/
│   └── figures/
├── scripts/
│   ├── 01_quality_control/
│   ├── 02_assembly/
│   ├── 03_annotation/
│   ├── 04_resistome_virulome/
│   ├── 05_structure_preparation/
│   ├── 06_docking/
│   ├── 07_rdkit_analogs/
│   └── 08_figures/
├── notebooks/
├── docs/
├── README.md
├── requirements.txt
├── environment.yml
└── LICENSE
```

## Main Tools

The workflow uses the following tools and databases:

* fastp
* SPAdes
* Shovill
* SeqKit
* Bakta
* AMRFinderPlus
* ABRicate
* CARD
* ResFinder
* VFDB
* PlasmidFinder
* BacMet2
* ColabFold
* Protein Data Bank
* GNINA
* RDKit
* PLIP
* Python
* R

## Main Outputs

The pipeline generates:

* genome assembly quality tables
* antimicrobial resistance gene matrices
* virulence and biofilm-associated gene matrices
* plasmid replicon profiles
* molecular target prioritization tables
* prepared protein receptors
* prepared ligand libraries
* GNINA docking scores
* BRICS-derived analog libraries
* redocking results
* PLIP interaction summaries
* publication-ready figures

## Data Availability

Raw sequencing files are not included in this repository due to file size and data management restrictions. Processed tables, scripts, figure-generation code, and reproducible workflow files are provided when appropriate. Large files should be stored externally and linked in the manuscript data availability statement.

## Citation

If you use this workflow, please cite the associated manuscript:

> Teixeira JP et al. Genome-guided structural prioritization and ligand optimization in multidrug-resistant *Salmonella enterica* from Brazilian poultry. Manuscript in preparation.

## License

This project is released under the MIT License.

