[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5076056.svg)](https://doi.org/10.5281/zenodo.5076056)

`Updated: 2021 July 12`

This is the Wiki for the **Long-Read Proteogenomics** workflow.  The workflow was written in the [`Nextflow`](https://www.nextflow.io/) workflow language.  

This modular workflow is beneficial to both the `Transcriptomics` and `Proteomics` fields. The data from both `Long-Read IsoSeq sequencing` with `PacBio` and `mass spectrometry` used in the classification and analysis of `Jurkat` cells and described in the publication [`Enhanced protein isoform characterization through long-read proteogenomics`] found in BioRxiv.


### Background

Protein isoforms are the direct translational product of fully-spliced mRNA molecules. Protein isoforms can be modified during or subsequent to translation with additional chemical moieties (e.g. phosphorylation or acetylation) or they can be cleaved resulting in a [proteoform](https://www.nature.com/articles/nmeth.2369), which is the ultimate biological actor in many important biological processes.

Protein isoforms can be predicted from RNA sequencing data and then directly observed by mass spectrometry. Despite impressive technological achievements in both realms (sequencing and mass spectrometry), many gaps exist in our ability to comprehensively identify all protein isoforms even for a single sample. Scientists ability to accomplish this goal depends on having knowledge of all protein-coding mRNA isoforms, comprehensive mass spectrometry data covering such isoforms, and a protein inference algorithm that can accurately attribute observed peptides to the proper parent isoform. We provide below an overiew of the key remaining challenges and then introduce a pipeline that addresses some of these challenges.

### Protein Isoforms Predicted from Long-read RNA-seq

Knowledge of a full-length transcriptome can lead to a predicted set of protein isoforms, which can serve as accurate and more precise models for protein inference. Third generation sequencing, exemplified by [Pac-Bio](https://www.pacb.com/) can, can lead to full-length protein isoform predictions for use in subsequent mass spectrometry experiments. A major remaining challenge is the identification of all open reading frames (ORFs). 

### Bottom-up Mass Spectrometry and Challenges of Protein Isoform Detection

Bottom-up mass spectrometry is the premier method for protein identification. Mass-spectrometry, as as technology, provides a means to rapidly identify peptides produced by proteolytic digestion of proteins. It is fast and sensitive. Such experiments frequently identify as many as 10,000 proteins in a single analysis. Yet,  the depth and accuracy for isoform-resolved protein detection is still a challenge. 
First, the dominant choice of protease for bottom-up MS is trypsin. Trypsin digests whole proteins into manageable peptides that are easily separated by HPLC and identified by MS. However, identification of a protein isoform requires at minimum a single peptide that can be uniquely ascribed to that isoform. The use of trypsin alone as a proteolytic enzyme does not generate enough unique peptides to identify all protein isoforms in a sample. The reason is that many tryptic peptides are too short or too long for effective MS analysis. In addition, many tryptic peptides are shared between many protein isoforms and do not inform on isoform presence. Recently, [Miller](https://pubs.acs.org/doi/10.1021/acs.jproteome.9b00330) demonstrated that use of multiple proteases for a single sample can greatly improve protein inference by significantly increasing the number of unique peptides detected.

### Protein Isoform Inference

[Protein inference](https://www.sciencedirect.com/science/article/abs/pii/S187439191630344X?via%3Dihub) is the process of deducing which proteins are present in a sample based on peptide evidence. Bottom-up proteomics, by definition, involves analysis of short peptides generated from proteolytic digestion of proteins. A key bioinformatic challenge is to accurately infer the protein isoforms in a sample, based on such short peptides. This process is aided greatly by deeper coverage of peptides unique to each isoform in the sample. In this pipeline, we enhance estimates of protein isoform presence by incorporating information about the abundance of its underlying transcript from PacBio sequencing data.