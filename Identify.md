
##### Context
This mode compares sequencing data with the built index. 

You can input fasta or fastq files (depending on whether the first symbol is a `>` or `@`), gzipped or not. If you want to put in multiple files, move them to a folder and place the path next to `-i`. The string given in `-p` and `-q` will then serve as a prefix concatenated with `"_<filename without path>.<csv or json>"`.

kASA supports paired-end files which are synchronous.

Protein sequences are detected automatically. If you've used a custom alphabet for conversion, just use the same here by copying the `-a <file> <number>` part of your `build` call.

Since kASA uses k-mers, a `k` can be given to influence accuracy. You can set these bounds by yourself with the `-k` parameter, the default lower bound is 7, the upper 12.
Smaller `k`'s than 6 only make sense if your data is very noisy or you're working on amino acid level.
If your read length is smaller than ![equation](http://www.sciweavers.org/tex2img.php?eq=%24k_%7Blower%7D%20%5Ccdot%203%24&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0) on DNA/RNA level, it will be padded. 

If you want to optimise precision over sensitivity, you could use `k 12 12` and/or filter out low scoring reads (e.g. by ignoring everything below 0.4 (Relative Score)).

Another important thing here is the output. Or the output**s** if you want. kASA can give you two files, one contains the per-read information, which taxa were found (identification file, by default in json format) and the other a table of how much of each taxon was found (the profile, a csv file).
But because too much information isn't always nice, you can specify how much taxa with different score shall be shown for each read (e.g. `-b 5` shows best 5 hits). 

The per read error score ranges from 0 to 1 where 0 means a perfect match and 1 that almost nothing matched.

Note, that if you input a folder, file names are appended to your string given via `-p` or `-q`. If for example a folder contains two files named `example1.fq` and `example2.fasta` with `-p example/work/results/out_` as a parameter, then kASA will generate two output files named `out_example1.fq.csv` and `out_example2.fasta.csv`.

If a read cannot be identified, the array "Top hits" in json format is empty, and in tsv format "-" is printed in every column instead of taxa, names and scores. 
The "Top hits" array can contain multiple entries, especially if a k-mer Score is "close enough" to the highest score (all scores are normalized to [0,1] and everything with a score of more than 0.8 is considered a "Top hit"). Otherwise it contains the entry with the highest relative Score and all other hits are saved into the "Further hits" array.

The first line of the profile is always "not identified" followed by zeroes for the unique and non-unique frequencies but with values for the overall frequencies describing the fracture of the k-mers from the input, which could not be identified.

##### Necessary paramameters
* `-i (--input) <file/folder>`: Fastq or fasta file(s), can be gzipped. If you want to process multiple files at once, put them inside a folder and let the path end with `/`. No default.
* `-p (--profile) <file>`: Path and name of the profile that is put out.
* `-q (--rtt) <file>`: Path and name of the read ID to tax IDs output file. If not given, a profile-only version of kASA will be used which is much faster!
##### Optional paramameters
* `-r (--ram)`: Loads the index into primary memory. If you don't provide enough RAM for this, it will fall back to using secondary memory. Default: false.
* `-a (--alphabet) <file> <number>`: If you'd like to use a different translation alphabet formated in the NCBI compliant way, provide the file (gc.prt) and the id (can be a string). Please use only letters in the range ['A',']'] from the ASCII table for your custom alphabet. Default: Hardcoded translation table.
* `-k <upper> <lower>`: Bounds for `k`, all `k`'s in between will be evaluated as well. If your intuition is more like `<lower> <upper>` then that's okay too. Default: 12 7.
* `--kH <upper>`: Set only the upper bound. If the index has been built with 128 bit size, k can be up to 25.
* `--kL <lower>`: Set only the lower bound.
* `-b (--beasts) <number>`: Number of hit taxa shown for each read. Default: 3.
* `-e (--unique)`: Ignores duplicates of `k`-mers in every read. This helps removing bias from repeats but messes with error scores, so consider it BETA.
* `--json`: Sets the output format to json. Default.
* `--jsonl`: Sets the output format to json lines.
* `--tsv`: Sets the output format to a tab separated, per line format.
* `--kraken`: Sets the output format to a kraken like tsv format.
* `--threshold <float>`: Set a minimum relative score so that everything below it will not be included in the output. For not-so-noisy data and reads of length 100, we recommend a value of 0.4. Default: 0.0.
* `--six`: Use all six reading frames instead of three. Doubles number of input k-mers but avoids artifacts due to additional reverse complement DNA inside some genomes. Default: off.
* `--one`: Use only one reading frame instead of three. Speeds up the tool significantly but sacrifices robustness. Default: off.
* `-1`: First file in a paired-end pair.
* `-2`: Second file in a paired-end pair. Both `-1` and `-2` must be used and `-i` will be ignored for this call. Paired-end can only be files, no folders.
* `--coverage`: Appends total counts and coverage percentage to the profile. If for example a file contained a whole genome of a taxon, the count should be equal to the number of k-mers in the index and the coverage be 100%. Therefore: the higher the coverage, the more likely it is for that taxon to truly be inside the sequenced data. Input must be processed in one go and not in chunks so please provide enough RAM. Also, `--six` must be chosen as number of frames if the index was build with six frames. Default: off.
* `--filter <out for clean fastq/as> <out for contaminated fastq/as>`: See [filtering](#filtering) below. Default: no filtering.
* `--errorThreshold <float>`: Everything below this error threshold gets filtered out. Error means 1: no match, 0: perfect match. Default: 0.5.
* `--coherenceThreshold <float>`: Should the error threshold fail, everything with a coherence above or equal to this value is still filtered out. Default: 11.0.
* `--gzip`: Gzips the filtered outputs. Default: off.
* `--coherence`: See [filtering](#filtering) below. Default: off.
##### Example call
```
<path to kASA>/kASA identify -c <content file> -d <path and name of index file> -i <input file or folder> -p <path and name of profile output> -q <path and name of read wise analysis> -m <amount of available GB> -t <path to temporary directory> -k <highest k> <lowest k> -n <number of parallel threads>
e.g.: [weging@example:/kASA$] build/kASA identify -c example/work/content.txt -d  example/work/index/exampleIndex -i example/work/input/example.fastq.gz -p example/work/results/example.csv -q example/work/results/example.json -m 8 -t example/work/tmp/ -k 12 9 -n 2
```
#### Output
##### Normal:
###### Identification
```
[
{
	"Read number": 0,
	"Specifier from input file": "NZ_CP013542.1+NZ_JFYQ01000033.1",
	"Top hits": [
	{
		"tax ID": "396",
		"Name": "Rhizobium phaseoli",
		"k-mer Score": 33.32,
		"Relative Score": 1.03767e+00,
		"Error": 0.67
	}
	],
	"Further hits": [
	{
		"tax ID": "1270",
		"Name": "Micrococcus luteus",
		"k-mer Score": 31.42,
		"Relative Score": 9.71243e-01
		"Error": 0.69
	},
	{
		"tax ID": "2128",
		"Name": "Mycoplasma flocculare",
		"k-mer Score": 0.0833333,
		"Relative Score": 4.561024e-03,
		"Error": 0.99729
	}
	]
}
]
```

###### Profile
|#tax ID|Name|Unique counts k=12|Unique counts k=11|...|Unique rel. freq. k=12|...|Non-unique counts k=12|...|Non-unique rel. freq. k=12|...|Overall rel. freq. k=12| ... | Overall unique rel. freq. k=12| ... |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|9606,|Homo sapiens,|121252166,|111556464,|...|0.87,|...|2001658992,|...|0.79,|...|0.65,|...|0.83|...|

There are two relative frequencies because your index may be very ambigious (e.g. it only consists of E. Coli species) and thus has only few unique hits. 
To get a hint which one would be more relevant to you, check your index with a call to `redundancy` in the [Miscellaneous](#miscellaneous) section.

Relative frequencies in the human readable profile are given for the largest k. The "Overall (unique) relative frequency" is calculated by dividing the (non-)unique counts by the total number of k-mers from the input.
This is also printed in the verbose mode like: "OUT: Number of k-mers in input: ... of which ... % were identified." for the largest k.

###### Filtering
kASA can filter matched reads by the error score (`--errorThreshold <threshold>`) and put out two types of files: clean and contaminated fastq/fasta, depending on the input. File endings are generated automatically so you only need to specify the prefix, e.g. /some/path/clean. If one of the outputs is not desired, replace it with _. Supports paired-end input and output.

In addition, we implemented an optional post-processing which culminates in a "coherence score" available with `--coherence` that is printed alongside the other scores. It increases execution time and has a few restrictions: There is no paired-end support (as it was developed for very long reads), and supports only one taxon in the index.
The motivation is mainly the decontamination of long reads. This means that all undesired taxa are merged into one entry in the content file and the index is used to identify reads that should be filtered out. Because Nanopore and PacBio reads contain a lot of sequencing errors, it is not always easy to filter by error score. In this case, the coherence score can help. In short: the closer the value is to the maximum k used, the more likely it is, that this read should be filtered out. This means that a read with an error score of for example 0.8 can still have a coherence of 11.98 which shows that at least some parts of the read matched quite well to the reference (assuming a maximum k of 12). Filtering is therefore done with first the error score threshold and then with the coherence score threshold.

In more detail: The coherence score shows how long the longest overlap of k-mers was and how often it occured. An overlap means here the total number of amino acid-coded letters that matched the same position in the read. It can at most be maximum k - 1. If for example ABCDEFGHI was the translated read and the k-mers ABCDE and BCDEF matched it, the overlap is BCDE with a length of 4. Should furthermore the k-mers CDEFG and DEFGH match, the overlap is 4 each time so this overlap occured 3 times. The coherence score would thus be: 4.666666~ with the number in front the decimal point being the largest overlap and the numbers after the decimal point (x) showing how often it occured (can be calculated by 1/(1-0.x)). So should 12 be the maximum k, a read with a coherence score of 11.9999 would indicate that this read had 10000 matches with an overlap of length 11 each (which is the best possible length).