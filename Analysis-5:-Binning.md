<h3>Methods</h3>

First, I made a depth.txt file using BWA-MEM and samtools to use when binning with MetaBat. To do this, I first mapped the contigs from the assembly back to the DNA reads fasta file using BWA-MEM. I then sorted and indexed this using samtools, in a pipe to eliminate the memory-stealing SAM files. To create the actual depth text, I used the 'jgi_summarize_bam_contig_depths' call from MetaBat, which takes the contigs file from the assembly and the sorted mapped reads as inputs. <br>  
After creating the depth text, I was able to run MetaBat using the contigs and depth text.


<h3>Results</h3>



<h3>Discussion</h3>



To think about:
- Metabat uses information about the contig coverage and tetranucleotide frequency
to classify contigs into bins. What are they? Why are they suitable features to use?
<i>Contig coverage: The number of reads per base in a contig. This is a suitable feature to use to determine which bin a contig belongs to because, in theory, all the contigs in one bin should have the same coverage because they are all from the same organism, whose entire genome shows up in the sample at a consistent rate. For example, if one organism is very abundant in the sample, its bin's contigs will have a high coverage number when compared to contig coverage of a bin belonging to an organism that only appears once or twice in the sample. <br>  
Tetranucleotide frequency: The frequency of the same four-base pairs appearing within a contig. This is a suitable measure to use because different microbes have different biases towards particular tetranucleotide frequencies.</i>

- Check how many contigs you have in your metagenome assembly. And look at
how many contigs are in your bins.
<i>Contigs in assembly: <br>  
Contigs in bins: ranging between ** and **
</i>

- Do the numbers add up? Is this expected? What does it mean?
<i>The numbers do not quite add up, but this is expected. It's possible that some contigs do not properly fit into the bins, whether because the contigs themselves are chimeric or because there isn't a bin that the contig associates well with.</i>

To think about:
- How does CheckM estimate completeness of your genomes? And the
contamination values? Do you think this reflects the actual completeness and
contamination of your genomes?
<i>****</i>

- What is the difference between the estimates of “contamination” and
“heterogeneity”?
<i>*****</i>

- How precise are the taxonomic ID’s you initially got?
<i>Imprecise, at the *** level.</i>

- Is it useful to have a rough ID of your assembled genome? Why?
<i>Yes, because this information can give us the opportunity to perform more research on the traits of families identified (***)</i>

