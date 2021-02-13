
## Running it all manually
If for some reason the pipeline is not working or you want to run any of the steps manually, here are the steps to follow:

The code and text from steps 1-3 are from https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html

Assuming your fast5 reads are in a directory which includes the folder fast5_pass:

1. Basecalling
```
guppy_basecaller -c dna_r9.4.1_450bps_hac.cfg -i fast5_pass -s 002_basecalled -x auto -r
```

2. Demultiplexing
Make sure to specify the correct barcodes, in the example below is for 1-24.

```
guppy_barcoder --require_barcodes_both_ends -i 002_basecalled -s 003_demultiplexed --arrangements_files "barcode_arrs_nb12.cfg barcode_arrs_nb24.cfg"
```

3. Read filtering

```
conda activate artic
artic --version
artic guppyplex --min-length 400 --max-length 700 --directory 003_demultiplexed/barcode03 --prefix 004_guppyplex/guppyplex
conda deactivate
```

This will perform a quality check. If you are only using “pass” reads you can speed up the process with:

```
conda activate artic
artic --version
artic guppyplex --skip-quality-check --min-length 400 --max-length 700 --directory 003_demultiplexed/barcode03 --prefix 004_guppyplex/guppyplex
conda deactivate
```

4. Artic minion pipeline
```
conda activate artic
artic minion --normalise 200 --threads 4 --scheme-directory ~/Programs/artic-ncov2019/primer_schemes --read-file barcode03.fastq --fast5-directory 001_raw_fast5 --sequencing-summary sequencing_summary.txt nCoV-2019/V3 samplename
conda deactivate
```

5. Nextflow pipeline

The read filtering and the artic minion pipeline (steps 3 and 4) have to be run separately for each barcode. Matt Bull at PHW has created a nextflow pipeline which can take a whole sequencing run as input and runs these steps (3 and 4) on the entire run, leaving you with a consensus.fasta file for each barcode.

#Nextflow
```
nextflow run ~/Programs/ncov2019-artic-nf -profile conda --nanopolish --prefix nextflow --cache /media/susamr/lisa/SARS-CoV-2/test_nextflowArtic/work/conda/artic-2c6f8ebeb615d37ee3372e543ec21891/ --basecalled_fastq /media/susamr/lisa/SARS-CoV-2/sars-cov-2-analysis/nextflow_pipeline_check/002_basecalled_fast5_pass/ --fast5_pass /media/susamr/lisa/Nanopore_Runs/Cov-sekv/fast5/fast5_pass/ --sequencing_summary /media/susamr/lisa/SARS-CoV-2/sars-cov-2-analysis/nextflow_pipeline_check/002_basecalled_fast5_pass/sequencing_summary.txt
```

#TODO: Check the QC files


#Pangolin lineage assignment

When you are happy with your consensus.fasta file, you can run it through pangloin for lineage-assignment:

```
conda activate pangolin
pangolin --update
pangolin ./005_/consensus_file.fasta --outfile ./006_pangolin_lineage/lineage_report.csv
conda deactivate pangolin
```

# Nextclade
https://hub.docker.com/r/neherlab/nextclade
```
docker pull neherlab/nextclade:latest
docker run -it --rm -u 1001 --volume="{PWD}:/seq" neherlab/nextclade nextclade --input-fasta '/seq/sequences.fasta' --output-json '/seq/results.json'
```