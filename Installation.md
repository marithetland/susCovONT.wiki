## Installations

#Artic
```
conda create -n artic
conda activate artic
conda install -c bioconda -c conda-forge artic
```

#Nextflow pipeline
```
cd ~/Programs
git clone https://github.com/connor-lab/ncov2019-artic-nf
sed -i.bak 's/artic=1.1.3/artic=1.2.1/g' ncov2019-artic-nf/environments/nanopore/environment.yml
```
First time you run the nextflow the necessary conda env will be created

#Pangolin
Install pangolin as per the github instructions found here: https://github.com/cov-lineages/pangolin

```
cd ~/Programs
git clone https://github.com/cov-lineages/pangolin.git
cd pangolin
conda env create -f environment.yml
conda activate pangolin
python setup.py install
```