## Specify basecalling and demultiplexing in MinKNOW
* Basecalling: High accuracy mode (HAC)
* Demultiplexing: 
  + Make sure the correct barcodes for your run has been chosen 
  + "require_barcodes_both_ends" = ON.
* No other parameters should be changed from their default settings. 

Reason: With the current ARTIC protocol it is essential to demultiplex using strict parameters to ensure barcodes are present at each end of the fragment (https://artic.network/ncov-2019/ncov2019-bioinformatics-sop.html).

## Install and run RAMPART for real time overview
Detailed information for how to install and use RAMPART with Docker can be found here: https://hub.docker.com/r/ontresearch/artic_rampart 
<Install Docker>

To run RAMPART on the GridION as sequencing is ongoing, open a terminal and type:
```
docker pull ontresearch/artic_rampart:latest #This will pull the latest image (version) of the program
docker run -it -e LOCAL_USER_ID=`id -u $USER` --mount type=bind,source="$(pwd)",target=/data -p 3000:3000 -p 3001:3001 ontresearch/artic_rampart:latest
```