# Metagenomic Analysis of Extreme Environments: Microbial Diversity and Potential Adaptation Mechanisms

**Environmental metagenomics | Oxford Nanopore sequencing | Microbial diversity | Bioinformatics | HPC**

## Project Overview

This project focused on the metagenomic analysis of microorganisms living in extreme environments on Earth, with the broader aim of exploring genetic features potentially relevant to life under extraterrestrial conditions.

The study compared microbial communities from two different environments: **alkaline hot springs and deep-sea water**.

Four publicly available Oxford Nanopore Technologies (ONT) metagenomic datasets were analyzed. The computational workflow included sequencing quality assessment, long-read metagenome assembly, taxonomic classification, abundance estimation, microbial diversity analysis, gene prediction, and functional annotation.

The project also involved developing practical skills in bioinformatics workflow management and performing computationally intensive analyses on High-Performance Computing (HPC) infrastructure.

## Research Objectives

The main objectives were to:

- Investigate microbial diversity in selected extreme environments.
- Compare taxonomic composition between hot spring and deep-sea microbial communities.
- Assess the quality of long-read sequencing data.
- Reconstruct metagenomic contigs using de novo assembly.
- Identify microbial taxa and estimate their relative abundance.
- Evaluate alpha and beta diversity across samples.
- Predict protein-coding genes and explore their potential biological functions.
- Investigate genetic features potentially associated with environmental adaptation.

## Dataset

The analysis included four publicly available metagenomic datasets generated using Oxford Nanopore sequencing technology.

| Sample | Environment | SRA Accession |
|---|---|---|
| Sample 1 | Alkaline hot spring | `SRR25904938` |
| Sample 2 | Alkaline hot spring | `SRR25904939` |
| Sample 3 | Deep-sea water | `SRR32088256` |
| Sample 4 | Deep-sea water | `SRR32088257` |

**Data source:** NCBI Sequence Read Archive (SRA).

BioProject accessions: `PRJNA1012814` and `PRJNA1214482`.

Raw sequencing data were downloaded in FASTQ format.

## Computational Workflow

### 1. Sequencing Data Quality Control

Raw Oxford Nanopore sequencing reads were assessed using **LongQC** in `sampleqc` mode.

This approach uses representative subsampling to evaluate the overall quality of large long-read datasets while reducing computational requirements.

The quality assessment included:

- Read quality score (QV) distribution.
- GC content distribution.
- Read length distribution.
- Low-complexity sequence regions.

For Sample 1, the analysis showed:

| Metric | Result |
|---|---:|
| Mean read length | 4,533 bp |
| Read N50 | 7,385 bp |
| Maximum read length | Approximately 18 kb |
| GC content | Approximately 60% |
| Median quality score | Above QV 7 |

The results indicated an overall acceptable quality profile for downstream long-read analysis. Similar general quality patterns were observed in the remaining samples.

Tool: [LongQC](https://github.com/yfukasawa/LongQC)

### 2. Metagenome Assembly

Metagenomic assembly was performed using **Flye** in metagenomic mode (`--meta`).

The purpose of this stage was to reconstruct longer DNA sequences (contigs) from raw Oxford Nanopore reads.

Assembly parameters were adjusted during the analysis to address computational and data-related challenges.

For example, subsequent assembly attempts included changes to genome-size estimates and minimum overlap parameters.

The assembly process produced contigs for downstream taxonomic analysis.

**Important methodological distinction:** The project reached the contig assembly stage. Metagenome-assembled genomes (MAGs) were not successfully reconstructed because a complete and validated binning workflow was not completed.

Tool: [Flye](https://github.com/mikolmogorov/Flye)

### 3. Assembly Quality Assessment

Assembly quality was investigated using **CheckM**.

The tool was used to evaluate marker-gene-based completeness and contamination estimates.

However, the available analysis included an important limitation: the input consisted of an assembly directory rather than validated genome bins. Consequently, the resulting completeness and contamination values cannot be interpreted as reliable MAG quality metrics.

Further quality assessment would require appropriate contig binning followed by genome-level validation.

Tool: [CheckM](https://github.com/Ecogenomics/CheckM)

### 4. Taxonomic Classification

Taxonomic classification of assembled contigs was performed using **Kraken2** with the Standard reference database.

Kraken2 uses k-mer-based sequence matching to assign taxonomic labels.

The classification results were:

| Sample | Classified contigs | Total contigs | Classified |
|---|---:|---:|---:|
| Sample 1 | 2,913 | 3,130 | 93.07% |
| Sample 2 | 3,684 | 3,852 | 95.64% |
| Sample 3 | 997 | 1,024 | 97.36% |
| Sample 4 | 921 | 934 | 98.61% |

A high proportion of assembled contigs received taxonomic assignments across all four samples.

Tool: [Kraken2](https://github.com/DerrickWood/kraken2)

### 5. Taxonomic Abundance Estimation

**Bracken** was used to estimate the relative abundance of microbial taxa based on Kraken2 classification results.

Preliminary results indicated differences in the taxonomic profiles of the two environments.

Examples of identified taxa included:

**Hot spring samples:**
- *Roseiflexus castenholzii*
- *Thermoflexus hugenholtzii*
- *Candidatus Fervidibacter sacchari*
- *Gloeomargarita lithophora*

**Deep-sea samples:**
- *Vreelandella aquamarina*
- *Leeuwenhoekiella palythoae*
- *Parasedimentitalea psychrophila*
- Members of the SAR11 clade, including *Pelagibacterium* sp.

The abundance estimates were treated as preliminary and require further methodological validation before being used for definitive quantitative comparisons.

Tool: [Bracken](https://github.com/jenniferlu717/Bracken)

### 6. Microbial Diversity Analysis

Microbial diversity was investigated using alpha and beta diversity metrics.

**Alpha diversity**

Within-sample diversity was evaluated using:

- Observed features (taxonomic richness).
- Shannon diversity index.

| Sample | Observed taxa | Shannon index |
|---|---:|---:|
| Sample 1 | 12 | 2.13 |
| Sample 2 | 17 | 2.19 |
| Sample 3 | 12 | 2.17 |
| Sample 4 | 14 | 2.29 |

The highest observed taxonomic richness was found in Sample 2, while Sample 4 had the highest reported Shannon index.

Overall, the Shannon values ranged from approximately 2.13 to 2.29.

**Beta diversity**

Between-sample differences were evaluated using:

- Bray–Curtis dissimilarity.
- Euclidean distance.
- Principal Coordinates Analysis (PCoA).

The analysis showed a clear separation between hot spring and deep-sea samples in the PCoA ordination.

The two deep-sea samples showed the greatest similarity, with a reported Bray–Curtis distance of 0.162065.

These results suggest distinct taxonomic community profiles between the two environmental groups.

### 7. Gene Prediction and Functional Annotation

Protein-coding genes were predicted from assembled sequences using **Prodigal** in metagenomic mode.

Functional annotation was initiated using **eggNOG-mapper**, which supports the assignment of predicted proteins to orthologous groups and functional categories.

These steps were intended to support the investigation of potential metabolic functions and genetic features associated with environmental adaptation.

The available project documentation does not establish a fully validated final functional annotation dataset. Therefore, no definitive conclusions about specific adaptation pathways are claimed here.

Tools:

- [Prodigal](https://github.com/hyattpd/Prodigal)
- [eggNOG-mapper](https://github.com/eggnogdb/eggnog-mapper)


## Results and Visualizations

### 1. Alpha Diversity

Shannon diversity comparison between Hot Spring and Ocean samples.

![Alpha Diversity](figures/diversity/alpha_diversity.png)

### 2. Beta Diversity

Principal Coordinates Analysis (PCoA) based on two distance metrics.

**Bray-Curtis distance**

![PCoA Bray-Curtis](figures/ordination/pcoa_bray_curtis.png)

**Euclidean distance**

![PCoA Euclidean](figures/ordination/pcoa_euclidean.png)

### 3. Taxonomic Composition

**Taxonomic abundance heatmap**

![Taxonomic Heatmap](figures/taxonomy/taxonomic_heatmap.png)

**Top 10 most abundant bacterial taxa**

![Top 10 Taxa](figures/taxonomy/top10_taxa.png)

### 4. Functional Analysis

**Top 10 COG categories**

![COG Categories](figures/functional/cog_top10.png)

**COG functional category heatmap**

![COG Heatmap](figures/functional/cog_heatmap.png)

**Top 10 KEGG categories**

![KEGG Categories](figures/functional/kegg_top10.png)

**Stress and environmental adaptation genes**

![Stress Adaptation Genes](figures/functional/stress_adaptation_genes.png)


## Data and Results

Processed analysis results are available in the `results/` directory:

- [Kraken2 classification summary](results/kraken2_classification.csv)
- [Alpha diversity metrics](results/alpha_diversity.csv)
- [Preliminary taxonomic abundance](results/preliminary_taxa.csv)

## Key Findings

The analysis provided several initial observations:

- All four datasets showed generally acceptable long-read quality profiles in the documented QC assessment.
- Kraken2 assigned taxonomic labels to more than 93% of assembled contigs in every sample.
- Hot spring and deep-sea samples showed different taxonomic community profiles.
- The two deep-sea samples exhibited high similarity in the reported beta diversity analysis.
- Alpha diversity values were relatively similar across the four samples, with observed richness ranging from 12 to 17 taxa.
- Preliminary taxonomic profiles included thermophilic microorganisms in hot spring samples and marine-associated taxa in deep-sea samples.

These findings represent an initial comparative analysis. Further validation of abundance estimates, assembly quality, and functional annotations would be required before drawing broader biological conclusions.

## High-Performance Computing and Workflow Management

Computational analyses were performed using High-Performance Computing infrastructure, primarily through the Wrocław Centre for Networking and Supercomputing (WCSS).

The project involved practical work with:

- Linux command-line environment.
- Bash scripting.
- SLURM workload manager.
- Conda environments.
- HPC job submission and monitoring.
- Memory and computational resource allocation.
- Lustre-based storage.

SLURM commands such as `sbatch` and `squeue` were used to submit and monitor computational jobs.

A significant part of the work involved troubleshooting long-running assembly tasks, adjusting computational parameters, managing storage, and configuring software environments.

The experience provided practical insight into running resource-intensive bioinformatics workflows on shared computing infrastructure.

## Challenges and Troubleshooting

Several technical challenges were encountered during the project:

**Long-read assembly**

Initial Flye assembly attempts encountered coverage estimation and assembly graph problems. Subsequent attempts involved adjusting assembly parameters, including estimated genome size and minimum overlap.

**Computational resource limitations**

Some assembly jobs approached the maximum permitted execution time. This required monitoring SLURM jobs, inspecting logs, managing output files, and adapting the computational workflow.

**Software installation and configuration**

Not all required bioinformatics tools were initially available on the HPC system. Conda environments were configured to install and manage the necessary software.

**Assembly quality interpretation**

The distinction between contig assembly and MAG reconstruction was an important methodological consideration. Assembly output alone does not represent complete microbial genomes.

These challenges provided hands-on experience in troubleshooting bioinformatics pipelines and managing large sequencing datasets in an HPC environment.

## Technologies and Tools

| Category | Tools |
|---|---|
| Sequencing technology | Oxford Nanopore Technologies (ONT) |
| Programming and scripting | Python, Bash |
| Operating system | Linux |
| Quality control | LongQC |
| Metagenome assembly | Flye / MetaFlye |
| Assembly quality assessment | CheckM |
| Taxonomic classification | Kraken2 |
| Abundance estimation | Bracken |
| Diversity analysis | Shannon index, Bray–Curtis, PCoA |
| Gene prediction | Prodigal |
| Functional annotation | eggNOG-mapper |
| Workflow management | SLURM |
| Environment management | Conda |
| Computing infrastructure | WCSS HPC |

## Project Limitations

The following limitations should be considered when interpreting the results:

- The project reached the contig assembly stage; validated MAG reconstruction was not completed.
- CheckM results obtained from the assembly directory cannot be interpreted as reliable genome-bin quality metrics.
- Bracken abundance estimates require further validation of input data and parameter settings.
- Functional annotation was initiated, but a complete validated dataset is not available.
- The available results do not establish specific genetic mechanisms of adaptation experimentally.

## Future Directions

Potential next steps include:

- Improving and validating metagenome assemblies.
- Performing contig binning and reconstructing MAGs.
- Assessing MAG quality using CheckM2.
- Classifying reconstructed genomes using GTDB-Tk.
- Validating taxonomic abundance estimates.
- Completing functional annotation and metabolic pathway analysis.
- Investigating genes associated with thermotolerance, salinity, radiation resistance, and other environmental stress responses.
- Expanding the dataset to include additional extreme environments.

## Reproducibility and Data Availability

Raw sequencing data are publicly available through the NCBI Sequence Read Archive using the accession numbers listed above.

The repository documents the research objectives, computational methods, tools, and selected results.

Where available, scripts, configuration files, software versions, and result summaries will be included to support reproducibility.

---

**Project period:** October 2025 – February 2026

**Research area:** Environmental metagenomics, microbial ecology, astrobiology, and bioinformatics.
