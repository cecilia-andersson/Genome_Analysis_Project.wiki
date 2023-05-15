<h2>Date: 2023-14-04</h2>

<h3>Methods</h3>


<h3>Results</h3>

<h3>Discussion</h3>

To think about:
- <u>What information can you get from the plots and reports given by the assembler (if
you get any)?</u>

<i>Kronas final taxonomy chart: gave some preliminary information about species present in the ecosystem-- from the parts of sequences it could identify, it suggested the sequences could belong to the Synechococcus genus, which is a cyanobacteria. <br>  
Cumulative length plot: <br>
GC content plot: Shows that the contigs span a pretty wide range of GC content, with some as low as 20% and others as high as 80% GC, and most between 35%-60%. This could have implications for other analyses**? <br>  

 </i>

- <u>What intermediate steps generate informative output about the assembly?</u>

- <u>How many contigs do you expect? How many do you obtain?</u>

- <u>What is the difference between a ‘contig’ and a ‘unitig’?</u>
A <strong>contig</strong> is a series of overlapping reads which combine into an a continuous sequence longer than the individual reads themselves. Like a contig, a <strong>unitig</strong> is a series of overlapping read fragments, but one in which these overlaps are certain (ie. there are no alternate ways the reads may be overlapped). In this sense, a unitig can be understood as a correctly aligned part of a contig.

- <u>What is the difference between a ‘contig’ and a ‘scaffold’?</u>
A <strong>scaffold</strong> is a set of contigs assembled in part by identifying and lining up overlapping contigs. In some procedures, long read sequencing reads may alternatively be used as a scaffold, rather than an assembly of contigs from short read sequencing.

- <u>What are the k-mers? What k-mer(s) should you use? What are the problems and
benefits of choosing a small kmer? And a big k-mer?</u>
<strong>K-mers</strong> are base sequences of a particular (k) length; for example, 3-mers would be ATC, ATG, ATT, ATA, ACC, ACT, ACG, ACA, etc. The size of k-mer you use is determined by balancing 
Pros and cons of choosing a small kmer:
Pros and cons of choosing a big kmer:

-<u>Some assemblers can include a read-correction step before doing the assembly. What is this step doing?</u>

- <u>How different do different assemblers perform for the same data?</u>

- <u>Can you see any other letter apart from AGTC in your assembly? If so, what are
those?</u>

<h4>Quality measure using QUAST</h4>

To think about:
- <u>What do measures like N50, N90, etc. mean? How can they help you evaluate the
quality of your assembly? Which measure is the best to summarize the quality of
the assembly (N50, number of ORFs, completeness, total size, longest contig ...)</u>
- <u>How does your assembly compare with the reference assembly? What can have
caused the differences?</u>
- <u>Why do you think your assembly is better/worse than the public one?</u>
- <u>When running metaQuast for a metagenome, it may happen that very few contigs
map back to the reference genomes.</u>
- <u>Is this expected?</u>
- <u>Does that mean your assembly is bad? Why?</u>