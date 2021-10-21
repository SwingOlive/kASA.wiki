

This tool is designed to read genomic sequences (also called Reads) and identify known parts by exactly matching k-mers to a reference database.
In order to do this, you need to set kASA up locally (no admin account needed!), create an index out of the genomic reference (for now, we will not provide standard indices) and then put in a file containing Reads.

If you can't find a feature, please take a look at the [TODOS](#Todos-and-upcoming) down below before opening an Issue. It may very well be, that I'm already working on it.

Words like `<this>` are meant as placeholders to be filled with your specifics e.g. name, paths, ...

Folders and paths are recognized as such by letting a parameter end with a "/". 

It is possible to use a json file containing all parameters. Please use the "parameters.json" file on this git and configure it. Give this file to kASA with `--parameters <file>` and everything will be fetched from there.

k can range between 1 and 12 or 1 and 25. These values are determined by the bit size of the integers the k-mers are saved into (64 bit or 128 bit). The modes [build](#build) and [identify](#identify) determine this size by the maximum k you want to use so if you'd like to use a larger range of k's, the correct bit size is chosen. Choosing a k larger than 12 doubles the index size and impacts performance since 128 bit integers are not supported natively by current CPU architectures (two 64 bit integers substitute one 128 sized integer). Should you by accident try to use a larger k than supported (e.g. the index was built with 64 bit but you try to use 128/k=25 in `identify`), an error will be thrown.