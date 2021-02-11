In the output report the genomes will have QC_pass status of TRUE or FALSE.

For a genome to pass the QC, it must:
* Have at least 90% of bases confidently called
* A confident call = at least 20X per base
* No more than 3000 Ns (corresponds roughly to 90% confidently called bases)
* There must be a stretch of more than 10Kb of sequence without N 
* As a general rule we do not sequence genomes >30Ct

You can change these parameters as you wish in the file: qc.py (which is adapted from ncov2019-artic-nf/blob/master/bin/qc.py)
