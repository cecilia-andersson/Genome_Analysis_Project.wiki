<h3>Methods</h3>

I used BWA-MEM and SAMtools to map the RNA reads files from each location to each bin. After indexing the bins with BWA, I ran BWA-MEM using the bin's .fa file, mapping the forward and reverse RNA reads back to each bin iteratively. I did this separately for each location, ending up with two bam files of reads mapped to each bin. Again, I didn't want heavy .sam files, so I piped through to sort and index each with SAMtools, resulting in those aforementioned bam files.

<h3>Results</h3>

<h3>Discussion</h3>

To think about:
- What percentage of your reads map back to your contigs? Why do you think that
is?



- What potential issues can cause mRNA reads not to map properly to genes in the
chromosome? Do you expect this to differ between prokaryotic and eukaryotic
projects?
** LECTURES **

- What percentage of reads map to genes?

** HTSEQ **

- How many reads do not map to genes? What does that mean? How does that
relate to the type of sequencing data you are mapping?

- What do you interpret from your read coverage differences across the genome?
