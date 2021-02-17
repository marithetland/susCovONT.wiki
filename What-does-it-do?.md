# susCovONT

**Pipeline to generate consensus.fasta files and identify pangolin lineage and nextstrain clade of Sars-CoV-2 genomes from ONT sequencing.**

This pipeline runs artic guppyplex, artic minion (with nanopolish), pangolin and nextclade. Whilst these tools are easy to use and run by themselves, this pipeline puts them together and creates an output run report combining the results from all three programs. It also prepares the run folder structure for storing. This is so all ONT sequencing runs of Sars-CoV-2 will have the same folder structure and same format of the output reports - for each concatenation or collection of data.

This pipeline takes as input a folder with name <run_name> which contains the folders `fast5_pass` and `fastq_pass` from Sars-CoV-2 ONT sequencing together with a CSV-file which links barcode and sample name, and it [outputs consensus.fasta files](https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html) along with `<run_name>_report.csv` which includes [pangolin lineage](https://cov-lineages.org/pangolin.html), [nextstrain clade, mutations](https://clades.nextstrain.org/) and QC. 

For more information, please also see:
* [nCoV-2019 novel coronavirus bioinformatics protocol](https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html)
* [pangolin](https://github.com/cov-lineages/pangolin)
* [nextclade](https://clades.nextstrain.org/)
* [ONTs community pages](https://community.nanoporetech.com/)