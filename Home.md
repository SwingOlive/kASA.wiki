This is the wiki to the official repository of kASA - <u>k</u>-Mer <u>A</u>nalysis of <u>S</u>equences based on <u>A</u>mino acid-like encoding.

Recent updates:
* 2021-12-08: Fix of the error score, coherence score added, conda support added.

* 2021-11-02: Filtering during identification can be enabled. This splits the reads from the input fastq/fasta files into two groups: Those that match well enough, and those that don't.

* 2021-10-21: Coverages can now be added to the profile output. This comes at a price though as the input needs to be processed in one go and six translation frames are required in both the index as well as the input. A Warning will be printed if both requirements are not fulfilled.

* 2021-05-13: Reworked algorithm for `build`. If your index was built after February 2021, you need to build it again (sorry!). Automatic detection of DNA and Protein sequences (`-z` is no longer needed!). Refactoring and bugfixes.

* 2021-04-19: generateCF now respects the memory boundary correctly, from now on content files need to be sorted in the second column (existing files can be sorted for example with `sort -t$'\t' -n -k2 <content file> > <sorted content file>`). Fix of compiler error (Issue #7).