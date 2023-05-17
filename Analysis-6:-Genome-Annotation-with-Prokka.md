<h3>Methods</h3>
As an input, I used the fasta file from each bin (1.fa, 2.fa, etc) to run in prokka using default parameters.

<h3>Results</h3>
Prokka outputs several files, including a .gff file of the sequences and annotations, a FASTA file (.faa) of protein coding genes, and a FASTA file of all genomic features (.ffn).

<h3>Discussion</h3>
-lots of coding sequences identified<br>  
-for each bin, it seems there's at least one or two named proteins predicted, sometimes having to do with metabolism<br>  
-for each bin, there are also at least one rRNA, tRNA, or tmRNA.<br>  

To think about:
- What types of features are detected by the software? Which ones are more reliable
a priori?
Coding sequences 
rRNA
tRNA
tmRNA

- How many features of each kind are detected in your contigs? Do you detect the
same number of features as the authors? How do they differ?

- Why is it more difficult to do the functional annotation in eukaryotic genomes?
- How many genes are annotated as ‘hypothetical protein’? Why is that so? How
would you tackle that problem?
- How can you evaluate the quality of the obtained functional annotation?
- How comparable are the results obtained from two different structural annotation
softwares?