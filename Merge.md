
### Merge
##### Context 
This mode merges two indices into one.

Both indices must have been created with the same bit size (64 or 128). The content files are also merged. You cannot overwrite indices this way.

##### Necessary paramameters
* `-c1 <file>`: Content file of the first index. Default: <index>_content.txt
* `-c2 <file>`: Content file of the second index. Default: Same as above.
* `-c (--content) <file>`: Content file in which the two will be merged. Default: Same as above.
* `-d (--database) <file>`: First index.
* `-i (--input) <file>`: Second index.
* `-o (--outgoing) <file>`: Resulting merged index. Default: None.

##### Example call
``` 
<path to kASA>/kASA merge -c <content file> -d <path and name of the first index file> -i <path and name of the second index> -o <path and name of the new index>
e.g.: [weging@example:/kASA$] build/kASA merge -c example/work/content_merged.txt -c1 example/work/index/index_1_content.txt -d example/work/index/index_1 -i example/work/index/index_2 -o example/work/index/index_merged
``` 
