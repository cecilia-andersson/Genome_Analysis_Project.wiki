<h3>Methods</h3>

Took the .gff file from the Prokka annotation for each bin, and after removing the FASTA sequences, I ran htseq-count using the mapped reads for each bin (for each location) and the annotation file.

<h3>Results & Discussion</h3>
For each gene in a bin, HTSeq counts the number of RNA reads mapped to that gene, which gives a rough idea about the expression for that organism in the given environment. In most bins, most genes had no expression, and those which were expressed were usually only expressed at appearingly low levels (1-10 reads per gene). Below is an example of the output for bin 10, which had generally low expression. A few bins had a much larger number of reads for each expressed gene, indicating that there may have been more individuals of belonging to these bins in the collected samples. One example is bin 43, also shown below. 
<br>  
<br>  

<img width="170" alt="Screen Shot 2023-05-17 at 11 42 35 AM" src="https://github.com/cecilia-andersson/Genome_Analysis_Project/assets/89799774/a021fbfb-1961-4e2c-80b3-a750575d3a42">
<img width="171" alt="Screen Shot 2023-05-17 at 11 42 25 AM" src="https://github.com/cecilia-andersson/Genome_Analysis_Project/assets/89799774/395b3b31-9974-4bef-b515-e57b1239ec07">

<br>
Above: bin 10, generally low expression
<br>  

<br>
<img width="239" alt="Screen Shot 2023-05-17 at 11 46 40 AM" src="https://github.com/cecilia-andersson/Genome_Analysis_Project/assets/89799774/2da6c787-d2a4-4b8c-bf4e-13607e942c0f">

Above: bin 43, generally more expression
<br>  
<br>  
To think about:
- What is the distribution of the counts per gene? Are most genes expressed? How
many counts would indicate that a gene is expressed? <br>  

<i>Distribution of counts per gene: Expressed genes have mostly a low number of counts per gene, ranging between 1 and 20 reads. However, some genes have over 1000 reads mapped to them. <br>  
Are most genes expressed: Most genes are not expressed in bins with low overall reads. However, in bins with a high volume of reads in general, it does seem that most genes are expressed at least at low levels. <br>  
How many counts would indicate that a gene is expressed: A single read means the gene is expressed at some very low level, but to determine whether a gene is expressed enough to perform a function is more difficult.

</i>

- In the metagenomics project, the data doesn’t offer enough statistical power for a
differential expression analysis. Why not? What can you still tell from the data only
from the read counts? <br>  

<i>The data doesn't offer enough statistical power for a differential expression analysis because, since the samples are a compilation of genetic sequences from dozens of different organisms, there are not enough reads for each individual species to be significant when comparing expression levels among the two (D1 and D3) populations. From only the read counts, you can still gain some understanding of the different genes being expressed in different environments, and they can be useful in further describing previously unknown species. </i>