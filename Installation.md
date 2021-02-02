#  Installations

## Artic
```
conda create -n artic
conda activate artic
conda install -c bioconda -c conda-forge artic
```

## Nextflow pipeline
```
cd ~/Programs
git clone https://github.com/connor-lab/ncov2019-artic-nf
sed -i.bak 's/artic=1.1.3/artic=1.2.1/g' ncov2019-artic-nf/environments/nanopore/environment.yml
```
First time you run the nextflow the necessary conda env will be created, and then you can re-use that environment when you run nextflow instead of creating a new environment every time, by passing the parameter `--cache /path/to/conda`


## Pangolin
Install pangolin as per the github instructions found here: https://github.com/cov-lineages/pangolin

```
cd ~/Programs
git clone https://github.com/cov-lineages/pangolin.git
cd pangolin
conda env create -f environment.yml
conda activate pangolin
python setup.py install
```

## Nextclade
Nextclade can be used online: https://clades.nextstrain.org/ or on the CLI:

### Docker
Docker is needed to install nextclade. Instructions for installing Docker are here:
https://docs.docker.com/engine/install/ubuntu/

### Nextclade
See: https://hub.docker.com/r/neherlab/nextclade
```
docker run -it --rm -u 1001 --volume="{PWD}:/seq" neherlab/nextclade nextclade --input-fasta '/seq/sequences.fasta' --output-json '/seq/results.json'
```


## RAMPART
If you want to run RAMPART on the GridION, download Docker and then rampart:
<Add instructions for download + running>

