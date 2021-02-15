##Background

Some background:

With amplicon sequencing it is not appropriate to perform assembly. Therefore the method used...


This wrapper script is intended for the use at the AMR lab at Stavanger University Hospital. It performs basecalling and demultiplexing of fast5 files from a nanopore sequencing run. It takes as input the fast5-folder from your sequencing run and will output a consensus.fasta sequence which you can use for further analyses (e.g. phylogeny, pangolin, etc.).

This script takes an ONT sequencing run, with or without barcodes, and performs basecalling and demultiplexing using the parameters described in https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html. It then runs the ARTIC pipeline via Nextflow (https://github.com/connor-lab/ncov2019-artic-nf) to produce consensus.fasta files for your Sars-CoV-2 genomes to be used in downstream analysis, such as pangolin lineage assignment or for upload to the GISAID database.




## Table of Contents
[Details](#Details)
[Computer requirements](#Requirements)  
[Input files](#Input)  
[Example Usage](#Basic-usage)  
[Usage](#Usage)  
[Output](#Output)

## Details
This script takes an ONT sequencing run, with or without barcodes, and performs basecalling and demultiplexing using the parameters described in https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html. It then runs the ARTIC pipeline via Nextflow (https://github.com/connor-lab/ncov2019-artic-nf) to produce consensus.fasta files for your Sars-CoV-2 genomes to be used in downstream analysis, such as pangolin lineage assignment or for upload to the GISAID database.

## QC
Enter details about QC.
20 reads?

## Requirements
These need to be installed and in path for the entire pipeline to work. Other versions of these tools will possibly work too, but these are the ones I have tested.

* guppy_basecaller (Available for customers at https://community.nanoporetech.com/)
* ncov2019-artic-nf (https://github.com/connor-lab/ncov2019-artic-nf)
Note: ncov2019-artic-nf currently comes with artic v1.1.3 as default. Change "artic=1.1.3" to "artic=1.2.1" in the file ncov2019-artic-nf/environments/nanopore/environment.yml to update to artic release v1.2.1.
For some reason the nextflow pipeline will not run unless the conda environment is created manually first. Do this by running:

```
conda env create --prefix /home/susamr/Programs/ncov2019-artic-nf/work7Conda/ --file ~/Programs/ncov2019-artic-nf/environments/nanopore/environment.yml 

```


## Input
* The script takes as input the folder where your fast5 files are placed. This can be in a folder called fast5_pass, or if using both fast5_pass and fast5_fail, use the parent directory as input, and it will recursively search for fast5 files.
* The script also needs to know where the ncov2019-artic-nf/ directory is placed. By default, the script assumes it is placed at ~/Programs/ncov2019-artic-nf/
* You must also specify barcodes: 1-12, 12-24 or both

## Usage:


## Output
The following directories are created:
* 002_basecalled - contains the basecalled FAST5 files (in FASTQ format)
* 003_demultiplexed - contains the demultiplexed FASTQ files (separated to barcodes)
* 004_artic-nextflow - contains the output of the artic + nextflow pipeline. See https://github.com/connor-lab/ncov2019-artic-nf and https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html for more information.




#
* Perform ONT sequencing on the GridION (basecall with both ends + HAC)
* Transfer the fast5_pass and fastq_pass directories to Linux (command below)
* (Run guppy_barcoder)
* Run pipeline (see inputs below)

Inputs for pipeline
* Path to directory with fast5_pass (and fastq_pass)
* Comma-separated list (CSV file) of barcode,samplename

This assumes the following
* Nextflow is placed at
* Desired artic guppyplex and artic minion parameters and CPU have been edited in the Nextflow conf files
* The conda environment for Nextflow is placed at: XX
* You have installed the conda environment for artic v1.2.1 (or the latest release when you are reading this)

#######Ideally, basecalling should be performed as sequencing is performed. Add option to skip basecalling if it has been done (or add option to add and set default to have been performed)

##NOTE you must be online (internet) because nextflow downloads the primer schemes. Will add option in the future to use local

## Use fast5_pass folder and not fast5_fail
# Note about fast5_skip