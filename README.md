[![DOI](https://zenodo.org/badge/804824167.svg)](https://zenodo.org/doi/10.5281/zenodo.13628631)

# Comparative genomics of *Xanthomonas campestris* pv. *campestris* from Serbia

This repository documents the computational analyses underlying our published Technical Resource:

**Genome sequence data for 61 isolates of *Xanthomonas campestris* pv. *campestris* from Brassica crops in Serbia**

Tatjana Popović Milovanović, Shannon Greer, Renata Iličić, Aleksandra Jelušić, Daisy Bown, Mikaeel Hussain, Jamie Harrison, Murray Grant, Joana G. Vicente and David J. Studholme.

*Access Microbiology* **6**, 000870.v3 (2024). Published 8 November 2024.

- [Published article (DOI: 10.1099/acmi.0.000870.v3)](https://doi.org/10.1099/acmi.0.000870.v3)
- [NCBI BioProject PRJNA985555](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA985555)
- [Archived repository (Zenodo)](https://doi.org/10.5281/zenodo.13628631)

## Background and scientific scope

*Xanthomonas campestris* pv. *campestris* (Xcc) causes black rot of cruciferous crops. This study provides raw sequencing reads and annotated draft genomes for 61 isolates collected in Serbia from 2010 to 2021, including 59 isolates from *Brassica* and two from *Raphanus*. Race phenotypes were determined for ten isolates.

The genome resource supports studies of population structure, geographic and host-associated diversity, genotype–phenotype relationships and plasmid evolution. Comparative analyses place the Serbian isolates in the context of previously sequenced Xcc strains and related pathovars. The article also examines plasmid-associated sequence diversity.

## Data availability

| Resource | Access |
| --- | --- |
| Study BioProject | [PRJNA985555](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA985555) |
| Raw sequencing reads | [SRA records associated with PRJNA985555](https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA985555) |
| GenBank assembly accessions and strain names | [genomes.txt](01_genome_assemblies/genomes.txt) |
| Input assembly accession list (study and comparative genomes) | [xanthomonas_assm_accs.txt](01_genome_assemblies/xanthomonas_assm_accs.txt) |
| PhaME reference genome | [GCA_000007145.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_000007145.1/) |

The first section of the genome-to-strain mapping identifies the 61 study assemblies from PRJNA985555, using their versioned GenBank accessions. Subsequent sections identify comparator genomes. The [assembly commands](09_unicycler_assemblies/commands.sh) record the SRA run accessions used for assembly; consult the published article and BioProject for isolate-level sequencing metadata.

### Additional sequencing of Serbian Xcc isolates

Further genome sequencing of *X. campestris* pv. *campestris* isolates from Serbia has been undertaken since publication of the 2024 article. These additional datasets are deposited under the same [BioProject PRJNA985555](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA985555). As of 10 December 2026, the [raw sequencing reads](https://www.ncbi.nlm.nih.gov/sra/?term=PRJNA985555) are publicly available, and the corresponding genome assemblies are expected to be released by NCBI in the following few days. These additional isolates are distinct from the original 61-isolate cohort documented in the published article and the analyses described below.

### Related Serbian Xcc deposits under PRJNA1437458

GenBank correspondence received on 13 December 2026 confirms release of five Serbian Xcc genomes in submission SUB16091346 ("Xcc from Serbia"), under [PRJNA1437458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1437458).

| Isolate | NCPPB | BioSample | WGS master accession |
| --- | --- | --- | --- |
| Xc6 | 4678 | SAMN56511383 | [JCHROI000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCHROI000000000) |
| Xc9 | 4679 | SAMN56511384 | [JCHROH000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCHROH000000000) |
| Xc23 | 4680 | SAMN56511385 | [JCHROG000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCHROG000000000) |
| Xc27 | 4681 | SAMN56511386 | [JCHROF000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCHROF000000000) |
| Xc318 | 4682 | SAMN56511387 | [JCHROE000000000](https://www.ncbi.nlm.nih.gov/nuccore/JCHROE000000000) |

Public database propagation, GCA accessions and relationships to earlier assemblies remain to be verified. These records are not counted as additional unique isolates in the published cohort. See the [assembly repository release inventory](https://github.com/davidjstudholme/assembling-bacterial-genomes/blob/main/ncbi_release_2026-12-13.tsv).

## Overview of the computational analyses

```mermaid
flowchart TD
    A["Raw sequencing reads (SRA)"] --> B["Trim Galore"]
    B --> C["Unicycler assembly"]
    C --> D["Study genome assemblies (GenBank)"]
    E["Public comparator genomes"] --> F["Comparative genome dataset"]
    D --> F
    D --> G["CheckM and QUAST"]
    F --> H["PhaME and FastTree"]
    F --> I["FastANI"]
    F --> J["Plasmid sequence comparisons"]
    K["Selected circular sequences"] --> L["Circlator and Bakta"]
    L --> J
```

The diagram summarises the analytical relationships rather than specifying a fully automated workflow.

## Repository organisation

### Genome acquisition, assembly and quality assessment

| Directory | Contents |
| --- | --- |
| [01_genome_assemblies](01_genome_assemblies) | NCBI Datasets download commands, accession lists and Perl script to assign informative genome filenames. |
| [02_ref](02_ref) | Download instructions and accession for the PhaME reference assembly. |
| [09_unicycler_assemblies](09_unicycler_assemblies) | SRA Toolkit download commands, paired-end read trimming with Trim Galore (quality threshold 30), and Unicycler assembly commands. |
| [07_checkm](07_checkm) | CheckM v1.2.2 commands, marker set, logs and quality assessment results. |
| [08_quast](08_quast) | QUAST commands and assembly statistics. |

### Phylogenomics and average nucleotide identity

| Directory | Contents |
| --- | --- |
| [03_workdir](03_workdir) | PhaME input lists, working-directory commands, logs and phylogenetic tree. |
| [04_phame](04_phame) | PhaME execution commands and configuration specifying reference GCA_000007145.1, SNP filtering threshold 0.6 and FastTree. |
| [10_ANI](10_ANI) | FastANI all-versus-all comparison commands, query and reference lists, and ANI output matrix. |

### Plasmid comparisons

| Directory | Contents |
| --- | --- |
| [11_circlator](11_circlator) | Circular sequence start-site normalisation at *traG* using Circlator, followed by Bakta annotation for comparative visualisation with Easyfig. Includes GenBank files and logs. |
| [12_plasmid_blast](12_plasmid_blast) | BLASTN comparisons of the reference plasmid [CP066974.1](https://www.ncbi.nlm.nih.gov/nuccore/CP066974.1) against genome assemblies, tabular output and a combined CSV file. |

## Selected results and reusable files

| Resource | File |
| --- | --- |
| Genome-to-strain accession mapping | [Text](01_genome_assemblies/genomes.txt) |
| PhaME configuration | [Control file](04_phame/phame.fasttree.ctl) |
| Phylogenomic tree | [Newick](03_workdir/results/trees/test_all.fasttree) |
| CheckM quality assessment | [Results](07_checkm/checkm_qa.txt) |
| QUAST assembly statistics | [TSV](08_quast/quast_results/results_2024_09_05_11_22_23/transposed_report.tsv) |
| Pairwise ANI results | [Output](10_ANI/all-versus-fastANI.short.out) |
| ANI matrix | [Matrix](10_ANI/all-versus-fastANI.short.out.matrix) |
| Plasmid BLASTN results | [CSV](12_plasmid_blast/blast-results.csv) |
| Annotated circular sequences | [GenBank files and logs](11_circlator) |

## Principal software and resources

| Software | Application |
| --- | --- |
| [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/) | Genome acquisition |
| [SRA Toolkit](https://github.com/ncbi/sra-tools) | Raw read acquisition |
| [Trim Galore](https://github.com/FelixKrueger/TrimGalore) | Read trimming |
| [Unicycler](https://github.com/rrwick/Unicycler) | Genome assembly |
| [CheckM](https://github.com/Ecogenomics/CheckM) | Genome completeness and contamination assessment |
| [QUAST](https://github.com/ablab/quast) | Assembly statistics |
| [PhaME](https://github.com/LANL-Bioinformatics/PhaME) | SNP-based phylogenomics |
| [FastTree](https://morgannprice.github.io/fasttree/) | Phylogenetic inference |
| [FastANI](https://github.com/ParBLiSS/FastANI) | Average nucleotide identity |
| [Circlator](https://github.com/sanger-pathogens/circlator) | Normalisation of circular sequence start sites |
| [Bakta](https://github.com/oschwengers/bakta) | Sequence annotation |
| [BLAST](https://blast.ncbi.nlm.nih.gov/) | Nucleotide sequence comparisons |
| [Easyfig](https://mjsull.github.io/Easyfig/) | Comparative genomic visualisation |

## Reproducing the analyses

The numbered directories document the original analysis steps, not a single sequential pipeline. Read the relevant command files and the Methods section of the published article before running an analysis. Some scripts assume pre-installed software, existing input files, symbolic links or local environments. Some include installation and cleanup commands; review these before executing them.

Versioned genome accessions and the archived repository help preserve the inputs and computational context. Large sequencing and intermediate files may need to be downloaded or regenerated.

## Citation

If using this resource, please cite the published article:

Popović Milovanović T, Greer S, Iličić R, Jelušić A, Bown D, Hussain M, Harrison J, Grant M, Vicente JG and Studholme DJ (2024). Genome sequence data for 61 isolates of *Xanthomonas campestris* pv. *campestris* from Brassica crops in Serbia. *Access Microbiology* 6:000870.v3. https://doi.org/10.1099/acmi.0.000870.v3

The archived computational resource is available at https://doi.org/10.5281/zenodo.13628631.

## Contact

For questions concerning the computational analyses, contact David J. Studholme or open a [GitHub issue](https://github.com/davidjstudholme/xanthomonas-campestris-serbia/issues).

---

[David J. Studholme](https://github.com/davidjstudholme) · [Research catalogue](https://github.com/davidjstudholme/davidjstudholme/blob/main/RESEARCH_CATALOGUE.md)
