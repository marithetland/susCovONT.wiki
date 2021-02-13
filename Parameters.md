**This pipeline runs artic guppyplex and the artic minion pipeline using nanopolish.**

* For artic guppyplex, `--min-length 400 --max-length 700` are used (as default in the artic nextflow pipeline)
* For artic minion, normalising is enabled with value `--normalise 500` (default: `--normalise 100`)
  + We found that `500` produces better consensus sequences than `100` and does not add an unreasonable amount of running time
  + FHI also use `--normalise 500` 
* You can specify the version of artic that you want to use in the `scripts/config.cfg` file, otherwise the most recent release of artic will be used when installing
* Otherwise parameters are default as stated in the https://github.com/connor-lab/ncov2019-artic-nf/blob/master/conf/*.config files