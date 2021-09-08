[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5234651.svg)](https://doi.org/10.5281/zenodo.5234651)
```diff
- WARNING - In Development - Functionality incomplete and not guaranteed
```
### Start

Here, we repeat the steps found in README at the top of this repository, but we will work with all the processes found in this repository and describe the input files, the processing results and the output produced in these steps, so that the visitor may reproduce and see themselves.   Throughout - emphasis on what specific files are required to enable a visitor to use this repository to analyze their own results.

Please note that machines need to be sized to match the size and number of samples to be processed.   This vignette uses an artificially small sample, in general limited to one chromosome (Chr 22) and one mass spec file, but it is to illustrate the inputs, processing and output that is performed by this Nextflow workflow.

This quick start and steps were performed on a MacBook Pro running BigSur Version 11.4 with 16 GB 2667 MHz DDR48 RAM and a 2.3 GHz 8-Core Intel Core i9 processor.

The test and the data in the [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5234651.svg)](https://doi.org/10.5281/zenodo.5234651) completed as follows:

```Completed at: 23-Aug-2021 16:59:59
Duration    : 39m 40s
CPU hours   : 1.4
Succeeded   : 37
```

The visitor will be walked through the pre-requisites, clone the library and execute with demonstration data also used in the [`GitHub Actions`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/actions/workflows/ci_test_with_sqanti.yml). 

#### Obtain the Desktop DockerHub Application

<p align="center"><img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/Moby-logo.png"  width="100" align="right" ></p>

In this quick start, [`Dockerhub Desktop Application for the Mac with an Intel Chip`](https://hub.docker.com/editions/community/docker-ce-desktop-mac) was used.
Follow the instructions there to install.

#### Configure the Desktop DockerHub Application

On the MacBook Pro running BigSur Version 11.4 with 16 GB RAM, It was necessary to configure the Dockerhub resources to use **`6GB`** of RAM.

<img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/DockerHubDesktopResourceConfigurationMacWithIntelChip.png"  width="600" height="400">

#### Obtain miniconda

On the MacBook Pro, the [`64-bit version of miniconda was downloaded and installed`](https://docs.conda.io/en/latest/miniconda.html) follow the installation instructions.

#### Create and activate a new conda environment `lrp`.

```bash
conda create -n lrp
conda activate lrp
```
#### Install Nextflow.

Install and set the Nextflow version.

```bash
conda install -c bioconda nextflow -y
export NXF_VER=20.01.0
```

#### Clone this repository 

Now with the environment ready, we can clone.

```bash
git clone https://
.com/sheynkman-lab/Long-Read-Proteogenomics
cd Long-Read-Proteogenomics
```

#### Run the pipeline with the test_with_sqanti.config

The input parameters are specified within this configuration file: [test with sqanti configuration](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/conf/test_with_sqanti.config).   Inspecting this file we see reduced file sizes which serve dual purpose of this vignette as well as GitHub actions.   The GitHub actions permit the automatic testing of the processes containerized and used with the Nextflow workflow within this repository.

This configuration file may be run directly from the repository:

```bash
nextflow run sheynkman-lab/Long-Read-Proteogenomics --config conf/test_with_sqanti.config
```

or if the user has cloned this repository, it may be run from the command line

```bash
nextflow run main.nf --config conf/test_with_sqanti.config 
```

This execution, runs all the steps, and unlike the quick start, does execute the `Sqanti3` which has special additional annotation features regarding the annotation of the protein and will be discussed within this vignette.

#### Input Data

Beginning with the `Input data` portion of the configuration file [test with sqanti configuration](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/conf/test_with_sqanti.config), we have the following:

```bash
// Input data
   gencode_gtf               = 'https://zenodo.org/record/5234651/files/gencode.v35.annotation.chr22.gtf'
   gencode_transcript_fasta  = 'https://zenodo.org/record/5234651/files/gencode.v35.pc_transcripts.chr22.fa'
   gencode_translation_fasta = 'https://zenodo.org/record/5234651/files/gencode_protein.chr22.fasta'
   genome_fasta              = 'https://zenodo.org/record/5234651/files/GRCh38.primary_assembly.genome.chr22.fa'
   hexamer                   = 'https://zenodo.org/record/5234651/files/Human_Hexamer.tsv'
   logit_model               = 'https://zenodo.org/record/5234651/files/Human_logitModel.RData.gz'
   normalized_ribo_kallisto  = 'https://zenodo.org/record/5234651/files/kallist_table_rdeplete_jurkat.tsv'
   primers_fasta             = 'https://zenodo.org/record/5234651/files/NEB_primers.fasta'
   sample_ccs                = 'https://zenodo.org/record/5234651/files/jurkat.codethon_toy.ccs.bam'
   sample_kallisto_tpm       = 'https://zenodo.org/record/5234651/files/jurkat_gene_kallisto.tsv'
   star_genome_dir           = 'https://zenodo.org/record/5234651/files/star_genome.tar.gz'
   uniprot_protein_fasta     = 'https://zenodo.org/record/5234651/files/uniprot_protein.chr22.fasta'
```

##### gencode_gtf and gencode_transcript_fasta

The [`gencode_gtf`](https://zenodo.org/record/5234651/files/gencode.v35.annotation.chr22.gtf), [`gencode_transcript_fasta`](https://zenodo.org/record/5234651/files/gencode.v35.pc_transcripts.chr22.fa), [`gencode_translation_fasta`](https://zenodo.org/record/5234651/files/gencode_protein.chr22.fasta) and [`genome_fasta`](https://zenodo.org/record/5234651/files/GRCh38.primary_assembly.genome.chr22.fa) have all been reduced to just `chromosome 22` of the human genome.   Users can use the version of Gencode and compatible assembly of their genome of interest.   Further details of the input parameters are found [here](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Input-Parameters).  

These data then are mapped in the course of the execution of the Nextflow workflow to [`channels`](https://www.nextflow.io/docs/latest/channel.html).  Channels are used by Nextflow to enable parallel processing.  There are two types of channels, [`queue channels`](https://www.nextflow.io/docs/latest/channel.html#queue-channel) and [`value channels`](https://www.nextflow.io/docs/latest/channel.html#value-channel).  

The same [`queue channel`](https://www.nextflow.io/docs/latest/channel.html#queue-channel) cannot be used more than one time as a process input or as a process output.  If you need to connect a process output channel to more than one process or operator use the into operator to create two (or more) copies of the same channel and use each of them to connect a separate process.   The concept is that the process consumes the channel and this consumption cannot occur more than once.

As noted by the Nextflow authors and maintainers, a channel has two major properties:

1. Sending a message is an asynchronous operation which completes immediately, without having to wait for the receiving process.
2. Receiving data is a blocking operation which stops the receiving process until the message has arrived.  

If input files are used by multiple processes, then unique and specific channels for those processes are specified and achieved using a splitting function within Nextflow.   This ability to move execution to parallelization permits scalability not achievable without such data flow parallelization capability. 

In contrast to a [`queue channel`](https://www.nextflow.io/docs/latest/channel.html#queue-channel)  a [`value channel`](https://www.nextflow.io/docs/latest/channel.html#value-channel) can be read unlimited times without consuming its content.

Within [`main.nf`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/main.nf), the [`gencode_gtf`](https://zenodo.org/record/5234651/files/gencode.v35.annotation.chr22.gtf) gets mapped to the [`ch_gencode_gtf`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L73-L74) and is a [`value channel`](https://www.nextflow.io/docs/latest/channel.html#value-channel).   

```bash
ch_gencode_gtf = Channel.value(file(params.gencode_gtf))
```

##### gencode_transcript_fasta

[`gencode_transcript_fasta`](https://zenodo.org/record/5234651/files/gencode.v35.pc_transcripts.chr22.fa) is mapped to either the channel `ch_gencode_transcript_fasta` or the `ch_gencode_transcript_fasta_uncompressed channel depending upon whether or not it is compressed. 

```bash
if (params.gencode_transcript_fasta.endsWith('.gz')){
   ch_gencode_transcript_fasta = Channel.value(file(params.gencode_transcript_fasta))
} else {
   ch_gencode_transcript_fasta_uncompressed = Channel.value(file(params.gencode_transcript_fasta))
}
```

This permits the handling a compressed (filename ends with `gz`) or not.  Regardless, note that [`gencode_transcript_fasta`](https://zenodo.org/record/5234651/files/gencode.v35.pc_transcripts.chr22.fa) gets mapped to a [`value channel`](https://www.nextflow.io/docs/latest/channel.html#value-channel) can be read unlimited times without consuming its content.  


If needed (i.e. file ends in `.gz`), there are several processes that perform decompression.

1. [`gunzip_gencode_transcript_fasta`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L256-L275):  producing `ch_gencode_transcript_fasta_uncompressed`.

Other decompression processes are:

2. [`gunzip_logit_model`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L190-L209): produces `ch_logit_model_uncompressed`

3. [`untar_mass_spec`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L211-L233): produces two optional sets of file types [`*.raw`] and [`*.mzML| *.mzml`] mapped to channels `ch_mass_spec_raw and `ch_mass_spec_mzml` respectively.

4. [`gunzip_translation_fasta`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L235-L254): produces uncompressed files mapped to the `ch_gencode_translation_fasta_uncompressed` channel.

5. [`gunzip_gencom

The ch_gencode_transcript_fasta_uncompressed and ch_gencode_gtf channels are used together only in the process, `generate_reference_tables`:

1. [`generate_reference_tables`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L323-L354): Generates needed tabular data sets to be used in downstream processing including ensg_gene.tsv, enst_isoname.tsv, gene_ensp.tsv, gene_isoname.tsv, isoname_lens.tsv, gene_lens.tsv and protein_coding_genes.txt from gencode_gtf and gencode_transcript_fasta.

##### Mapping References to further Queuing channels.

As previously discussed, while value channels may be indefinitely consumed, [`queue channels`](https://www.nextflow.io/docs/latest/channel.html#queue-channel) are a means by which gating and ordering of the parallel processing is controlled.   

The [`generate_reference_tables`] produces `7` output results, `4` of which will be consumed by multiple `processes`.

###### ch_protein_coding_genes

```bash
// partition channels for use by multiple modules
ch_protein_coding_genes.into{
  ch_protein_coding_genes_gencode_fasta
  ch_protein_coding_genes_filter_sqanti
}
```

###### ch_ensg_gene

```bash
ch_ensg_gene.into{
  ch_ensg_gene_filter
  ch_ensg_gene_six_frame
  ch_ensg_gene_pclass
}
```

###### ch_gene_lens

```
ch_gene_lens.into{
  ch_gene_lens_transcriptome
  ch_gene_lens_aggregate
}

###### ch_gene_isoname
ch_gene_isoname.into{
  ch_gene_isoname_pep_viz
  ch_gene_isoname_pep_analysis
}
```

##### ch_gencode_gtf

Additionally, `ch_gencode_gtf` is used by the following next processes.

2. [`process_generate_star_genome`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L517-L557): STAR Alignment run only if sqanti has not been previously been run and if fastq (short read RNAseq) files have been provided.  STAR alignment is run if fastq reads are provided which results in sample junction alignments that are fed to SQANTI3 for classification filtering 
3. [`sqanti3`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L591-L644): sqanti3 classifies IsoSeq3 isoforms and corrects isoforms using the star junction details relative to the reference genome if short read fastq files are provided.
4. [`orf_calling`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L869-L914): 
 Selects the most plausible ORF from each PacBio flnc transcript. 
5. [`rename_cds_to_exon`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L1010-L1039): A pre-processing step for sqanti3
6. [`five_prime_utr`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L1069-L1102):  Intermediate step for protein classification, determines the 5'UTR status of the protein to determine protein category in latter step
7. [`filter_protein`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L1197-L1225): which filters out proteins from the sqanit3 protein classification that are not pFSM, pNIC, pNNC and are pISMs (either N or C-terminus truncations) and pNNC with junctions after the stop codon.
8. [`gencode_track_visualization`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L1598-L1624): Generates the tracks that can be used in the UCSC genome browser for the gencode database.
9. [`peptide_track_visualization`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L1736-L1836):  Makes peptide tracks use in the UCSC Genome Browser for refined, filtered and hybrid databases

##### gencode_translation_fasta

Using the output of the prepare_reference_tables process, mapped to the queue channel `ch_protein_coding_genes_gencode_fasta` and the [`gencode_translation_fasta`] and the process 

10. [`make_gencode_database`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/23e345dafb0ef90e479cac94a29e3d702472e370/main.nf#L379-L407):  The process clusters same-protein GENCODE entries and produces a non-redundant gencode_protein.fasta file and gencode_isoname_clusters containing transcript accessions that were clustered


#### Summarizing the Detailed View of Processing steps

There are `37` separate processes that are executed in this configuration file.  Some specific to the running of this test vignette, such as the untarring of the compressed star_genome directory.  During the course of execution, Nextflow generates a diagram of the connectivity between channels and their processes as shown here.

![test_with_sqanti](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/test_with_sqanti_pipeline_dag.svg)



To visualize results, please see the [`visualization capabilities of the final annotated results`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Vignette---How-to-Visualize-Results-from-Jurkat-Analysis).