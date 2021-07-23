[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.5125499.svg)](https://doi.org/10.5281/zenodo.5125499)
```diff
- WARNING - In Development - Functionality incomplete and not guaranteed
```
# Transforming raw long read RNA Seq data and mass spectrometry data into annotated transcript and protein databases with visualization

This repository enables the transformation of long read RNAseq data and mass spectrometry data into annotated transcripts and proteins.   It brings together both raw proteomics data and raw single molecule data creates annotated results.   These annotated transcripts and proteins maybe visualised following the step-by-step visualization steps outlined here [insert link to Ben's visualisation how to here].  

This work has both tests with a small toy example as well as full blown analyses performed using jurkat cell lines.   

To orient the user to the steps and the analysis empowered by this workflow, this vignette takes the user through a demonstration/test workflow that any user with a Macbook Pro configured with 16GB of ram and 8 vCPUs could reproduce and inspect the output files.

These are the required steps for running the test Vignette:

1. Obtain DockerHub account, download and install the Docker Desktop application
2. Open a terminal window and set up a conda environment
3. Clone this repository
4. Run the Nextflow Script
5. Inspect the results

This repository documents the interactive analysis for the results of running the pipeline.
See the manuscript for methods details. 

## 1. Obtain DockerHub account, download and install the Docker Desktop application

## 2. Open a terminal window and set up a conda environment

## 3. Clone this repository

## 4. Run the Nextflow Script

## 5. Inspect the results



The only prerequisite in this case is a machine with `conda` installed.

> IMPORTANT NOTE:
Before executing the bash script, make sure your terminal is initialises for using `conda`.
You can do so by running the following command, depending on you default shell:

i) for `zsh`

```zsh
## Initialise the terminal for use of conda
conda init zsh && exec -l zsh
```

ii) for `bash`

```bash
## Initialise the terminal for use of conda
conda init bash && exec -l bash
```

Copy the following commands in your terminal to reproduce the Jupyter Notebooks analysis:

```bash
git clone https://github.com/sheynkman-lab/Long-Read-Proteogenomics.git
cd Long-Read-Proteogenomics
nextflow run main.nf --config conf/test_without_sqanti.config
```

After this has finished, follow the visualization vignette to view the results.

</details>

### b) I have <img src="https://www.aldakur.net/wp-content/uploads/2017/03/docker-logo.png" width="35"/></a> docker but _**not conda**_ available in my system and want to reproduce the analysis

<details>
<summary> Instructions for environments with docker but not conda available
</summary>

    
The only prerequisite in this case is a machine with `docker` installed.

You can use a docker image with conda, like this one for example [`continuumio/miniconda3`](https://hub.docker.com/r/continuumio/miniconda3).
Copy the following commands in your terminal to reproduce the Jupyter Notebooks analysis:

```
## use the container, mount it so tha input and output data are available in PWD
docker run -v $PWD:$PWD -w $PWD -it continuumio/miniconda3
```

Continue running the commands below (inside the docker container):

```zsh
## Initialise the terminal for use of conda
conda init zsh && exec -l zsh
```

Copy the following commands in your terminal to reproduce the Jupyter Notebooks analysis:

```bash
git clone https://github.com/sheynkman-lab/Long-Read-Proteogenomics.git
cd Long-Read-Proteogenomics
conda init zsh && exec -l zsh
```

After this has finished, run the bash script `reproduce.sh`:

```bash
nextflow run main.nf --config conf/test_without_sqanti.config
```
    
</details>