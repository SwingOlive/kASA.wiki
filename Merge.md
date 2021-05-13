
##### Context 
This mode merges two indices into one.

Both indices must have been created with the same bit size (64 or 128). The content files are also merged. You cannot overwrite indices this way.

##### Necessary paramameters
* `-c (--content) <file>`: Content file that already contains all taxa of both indices (if you have it already, for example). Default: none.
* `-c1 <file>`: Content file of the first index. Default: <index>_content.txt
* `-c2 <file>`: Content file of the second index. Default: Same as above.
* `-co <file>`: Content file in which the two will be merged. Default: Same as above.
* `-d (--database) <file>`: First index.
* `-i (--input) <file>`: Second index.
* `-o (--outgoing) <file>`: Resulting merged index. Default: None.

##### Example call
``` 
<path to kASA>/kASA merge -c <content file> -d <path and name of the first index file> -i <path and name of the second index> -o <path and name of the new index>
or
<path to kASA>/kASA merge -co <resulting content file> -c1 <content file of first index> -c2 <content file of second index> -d <path and name of the first index file> -i <path and name of the second index> -o <path and name of the new index>
e.g.: [weging@example:/kASA$] build/kASA merge -co example/work/content_merged.txt -c1 example/work/index/index_1_content.txt -c2 example/work/index/index_2_content.txt -d example/work/index/index_1 -i example/work/index/index_2 -o example/work/index/index_merged
``` 
