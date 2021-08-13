[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5125499.svg)](https://doi.org/10.5281/zenodo.5125499)
```diff
- WARNING - In Development - Functionality incomplete and not guaranteed
```
### Quick Start

Here, we repeat the steps found in README at the top of this repository, but we will then explore the processes and the steps describing the input files and the output produced in these steps, so that the visitor may reproduce and see themselves.   Throughout - emphasis on what specific files are required to enable a visitor to use this repository to analyze their own results.

It is noted that this is a small vignette, machines will need to be sized to match the number of samples to be processed and their size.  

This quick start and steps were performed on a MacBook Pro running BigSur Version 11.4 with 16 GB 2667 MHz DDR48 RAM and a 2.3 GHz 8-Core Intel Core i9 processor.

The visitor will be walked through the pre-requisites, clone the library and execute with demonstration data also used in the [`GitHub Actions`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/actions/workflows/ci_test_without_sqanti.yml). 

#### Obtain the Desktop DockerHub Application

<p align="center"><img src="https://github.com/sheynkman-lab/Long-Read-Proteogenomics/blob/main/docs/images/Moby-logo.png"  width="100" align="right" ></p>

In this quick start, [`Dockerhub Desktop Application for the Mac with an Intel Chip`](https://hub.docker.com/editions/community/docker-ce-desktop-mac) was used.
Follow the instructions there to install.

#### Configure the Desktop DockerHub Application

On the MacBook Pro running BigSur Version 11.4 with 16 GB Ram, It was necessary to configure the Dockerhub resources to use **`6GB`** of Ram.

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

#### Run the pipeline with the test_without_sqanti.config

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5163862.svg)](https://doi.org/10.5281/zenodo.5163862)


This Quick start uses the `test_without_sqanti.config` configuration file found in the `conf` directory of this repository.

```bash
nextflow run main.nf --config conf/test_without_sqanti.config 
```

This execution, runs all the steps, but leaves out the execution of `Sqanti3` which has special additional annotation features regarding the annotation of the proteins.   

#####


#### Run the pipeline with the test_with_sqanti.config

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5163862.svg)](https://doi.org/10.5281/zenodo.5163862)


This Quick start uses the `test_without_sqanti.config` configuration file found in the `conf` directory of this repository.

```bash
nextflow run main.nf --config conf/test_with_sqanti.config 
```




To visualize results, please see the [`visualization capabilities of the final annotated results`](https://github.com/sheynkman-lab/Long-Read-Proteogenomics/wiki/Vignette---How-to-Visualize-Results-from-Jurkat-Analysis).