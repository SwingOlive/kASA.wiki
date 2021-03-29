
## Useful scripts
- jsonToFrequencies.py: Creates a profile based on the most prominent taxa per read. Usage: `-i <kASA output> -o <result> (-t <threshold for rel. score>)`. Consumes a lot of memory because the json file is loaded into memory.
- jsonLToFrequencies.py: Same as above but with json lines as input format. Identification with kASA needs to be run with `--jsonl` in order to use this script. Much more lightweight on memory.
- tsvToFrequencies.py: Same as above but for `--tsv`.
- sumFreqsOnTaxLvl.py: Takes the output of any of the above scripts and sums them up on a specified level. Needs the NCBI taxonomy. Usage: `-i <kASA output> -o <result> -n <nodes.dmp> -m <names.dmp> -r <rank, e.g. species or genus>`.
- csvToCAMI.py: Converts a profiling output into the CAMI profile format. Needs the NCBI 'nodes.dmp' and 'names.dmp' file for upwards traversing of the taxonomic tree. Usage: `-i <kASA output> -o <result> -n <nodes.dmp> -m <names.dmp> -k <k value> -u <u: unique, o: overall, n: non-unique> (-t <threshold>)`.
- camiToKrona.py: Converts the CAMI profile to a file format readable by [Krona](https://github.com/marbl/Krona/wiki). Usage: `-i <cami file> -o <krona file>`.
- jsonToCAMIBin.py: Converts the json output file into the CAMI binning format. Usage: `-i <json file> -o <cami file>`.
- jsonToJsonL.py: Converts a json file to a json line formated file. Usage: `<json file> <json line file>`.
- getNotIdentified.py: Returns all reads which were not identified. Useful for further studies or bugfixing. Usage: `-i <json> -f <fastq or fasta> -o <output> -t <threshold>`.
- reconstructDNA.py: Algorithmic proof of our method. See supplemental file 1 from our paper. Usage: `<DNA sequence>`.
