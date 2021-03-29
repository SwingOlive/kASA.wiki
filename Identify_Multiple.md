### Identify multiple
##### Context
This mode calls identify on multiple files at the same time.

On a single CPU system, using all available cores for one file after another is the usual use case. On HPCCs however, it makes more sense to utilize the many-cores-many-files architecture so that multiple files can be processed concurrently. This mode does just that.

If you e.g. provide 40 cores and have 30 files to process, the files will be sorted by file size and the largest 10 get two cores while the others get one. If we have e.g. 40 files and 30 cores, we first process 30 files with one core each and then the remaining 10. This way we approximate a solution to the job shop problem. It is implemented with a workqueue so no synchronisation apart from managing the queue is done.

The index and trie is loaded once in the beginning and then all threads access that index (in RAM or not). Furthermore, you need to have at least two files in the folder of inputs (calling this on one file makes no sense).

##### Necessary paramameters
* `-i (--input) <folder>`: Folder containing fastq or fasta files, can be gzipped. No default.
* `-p (--profile) <file>`: Path and prefix of the profiles which will be put out.
* `-q (--rtt) <file>`: Path and prefix of the read ID to tax IDs output files.
##### Optional paramameters
* `-r (--ram)`: Loads the index into primary memory. If you don't provide enough RAM for this, it will fall back to using secondary memory. Default: false.
* `-z (--translated)`: Tell kASA, that the input consists of protein sequences. Note, that the index must've been
 converted via the same alphabet to amino acids.
* `-a (--alphabet) <file> <number>`: If you'd like to use a different translation alphabet formated in the NCBI compliant way, provide the file (gc.prt) and the id (can be a string). Please use only letters in the range ['A',']'] from the ASCII table for your custom alphabet. Default: Hardcoded translation table.
* `-k <upper> <lower>`: Bounds for `k`, all `k`'s in between will be evaluated as well. If your intuition is more like `<lower> <upper>` then that's okay too. Default: 12 7.
* `--kH <upper>`: Set only the upper bound. If the index has been built with 128 bit size, k can be up to 25.
* `--kL <lower>`: Set only the lower bound
* `-b (--beasts) <number>`: Number of hit taxa shown for each read. Default: 3.
* `-e (--unique)`: Ignores duplicates of `k`-mers in every read. This helps removing bias from repeats but messes with error scores, so consider it BETA.
* `--json`: Sets the output format to json. Default.
* `--jsonl`: Sets the output format to json lines.
* `--tsv`: Sets the output format to a tab separated, per line format.
* `--kraken`: Sets the output format to a kraken like tsv format.
* `--threshold <float>:` Set a minimum relative score so that everything below it will not be included in the output. For not-so-noisy data and reads of length 100, we recommend a value of 0.4. Default: 0.0.
* `--six`: Use all six reading frames instead of three. Doubles number of input k-mers but avoids artifacts due to additional reverse complement DNA inside some genomes. Default: off.
* `--one`: Use only one reading frame instead of three. Speeds up the tool significantly but sacrifices robustness. Default: off.
##### Example call
```
<path to kASA>/kASA identify_multiple -c <content file> -d <path and name of index file> -i <folder> -p <path and prefix of profile outputs> -q <path and prefix of read wise analyses> -m <amount of available GB> -t <path to temporary directory> -k <highest k> <lowest k> -n <number of parallel threads>
e.g.: [weging@example:/kASA$] build/kASA identify_multiple -c example/work/content.txt -d  example/work/index/exampleIndex -i example/work/input/ -p example/work/results/example_ -q example/work/results/example_ -m 8 -t example/work/tmp/ -k 12 9 -n 4
```
