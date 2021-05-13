This is the wiki to the official repository of kASA - <u>k</u>-Mer <u>A</u>nalysis of <u>S</u>equences based on <u>A</u>mino acid-like encoding.

Recent updates:
* 2021-05-13: Reworked algorithm for `build`. If your index was built after February 2021, you need to build it again (sorry!). Automatic detection of DNA and Protein sequences (`-z` is no longer needed!). Refactoring and bugfixes.

* 2021-04-19: generateCF now respects the memory boundary correctly, from now on content files need to be sorted in the second column (existing files can be sorted for example with `sort -t$'\t' -n -k2 <content file> > <sorted content file>`). Fix of compiler error (Issue #7).