```
python ~/Programs/git/covid-genomics/SARSCoV2_pipeline.py -i . -s sample_names.csv
```
* Input folder is folder which contains fast5_pass and fastq_pass folders.
* Format for sample_names.csv:
```
barcode,sample_name
NB01,NK
NB02,E1234567_P1
NB02,V2345678_P1
```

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
