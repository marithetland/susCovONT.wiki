This page tells you how to install and update the tools used in the pipeline. Please also note certain assumptions are made (see below).

#  Installation

## Artic
Install the latest release of artic using [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html):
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
#TODO:Specify place.

On our machines, we have created a directory and ran the nextflow pipeline (with very little data or stop it when it has created the conda environment:
```
~/Programs/conda_for_covid/
<nextflow command>
#Remove anything in the directory which is NOT the "work" folder
```
Now you can run the pipeline which has the cache `--cache ~/Programs/conda_for_covid/` specified. You can edit this in the file if you want.

The file ~/Programs/ncov2019-artic-nf/conf/resources.config is by default set to 4 threads (cpus = 4). If you have more CPU then you should increase this number to get faster results.

Offline mode: To run in offline mode, i.e. without downloading primer schemes each time, clone the repository and give its path in the config file (./scripts/config.cfg):
```
git clone https://github.com/artic-network/primer-schemes.git
```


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

YOU CAN USE DOCKER OR NMP. Here using docker:

How to install docker and set it without sudo necessary (subpage for this and conda?)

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

#  Update
You should regularly check for updates of the artic tool 

Updating artic

Updating nf pipeline

Updating pangolin
```
conda activate pangolin
pangolin --update
```

Updating nextclade (This is done each time the pipeline is done)

#Guppy or MinKNOW software

# Assumptions 

* Location of ncov dir
* Changed config files
* Specify CPU properly


# Installing conda and docker (on Linux systems)

##Conda
[conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html)

##Docker

Install docker <insert_commands>

https://docs.docker.com/engine/install/linux-postinstall/ It this does not work, run: sudo chmod 666 /var/run/docker.sock

