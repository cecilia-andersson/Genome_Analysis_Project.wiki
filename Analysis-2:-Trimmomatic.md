<h2>Date: 2023-14-04</h2>

<h3>Methods</h3>
As inputs, I used both forward and reverse read files for each site (sites trimmed separately). The outputs I received were four trimmed fasta files for each location: D1 paired and unpaired (forward and reverse), and D3 paired and unpaired (forward and reverse). <br>  
<br>  
Parameters: <br>  
PE (selected for paired-end reads)<br>  
ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:keepbothreads (to trim Illumina-specific adapters and keep both reads)<br>  
LEADING: 3 <br>  
TRAILING: 3<br>  
MINLEN: 36<br>  

<h3>Results</h3>
FASTQC Analysis:
<br>
<br>
<img width="639" alt="Screen Shot 2023-05-16 at 4 14 49 PM" src="https://github.com/cecilia-andersson/Genome_Analysis_Project/assets/89799774/5937327c-030f-4a54-97e3-0c813b1205db">
<br>
D1 Paired forward
<br>
<br>
<img width="661" alt="Screen Shot 2023-05-16 at 4 14 20 PM" src="https://github.com/cecilia-andersson/Genome_Analysis_Project/assets/89799774/b19538ec-2aee-4b9b-bc1e-dfe4f80f12c3"><br>  

D3 Paired forward
<br>


<h3>Discussion</h3>
<i>After selecting to trim low quality reads and some adapter sequences, the overall per base sequence quality plots look much better for each site. (Only an example FASTQC output for the paired forward files are shown here, but this happened for all files) There are still flags for adapter sequences and overrepresented sequences in the files, but as explained in the preprocessing discussion, I will rely on BWA-MEM to take care of these adapter sequences, in the hopes of getting more robust expression analysis.
</i>
<br>  
<br>  


<ul>
<li><strong>How many reads have been discarded after trimming?</strong></li>
<em>In location D1: 3913 reads. Location D3: 3089 reads.</em>
<li><strong>How can this affect your future analyses and results?</strong></li>
<em>On the negative side, eliminating data can potentially reduce the amount of information you can draw from further analyses, especially if you can choose to sort out certain poor quality in these analyses themselves. On the positive side, eliminating sequences that are very likely to be faulty and may skew further analyses, is important to reduce amplified errors. </em>
<li><strong>How is the quality of your data after trimming?</strong></li>
<em>After trimming, the quality of the RNA data improved significantly according to FastQC's analyses. Per base sequence quality improved for all four (D1 forward, D1 reverse, D3 forward, D3 reverse) samples. </em>
<li><strong>What do the LEADING, TRAILING and SLIDINGWINDOW options do?</strong></li>
<em>The LEADING option trims bases below a chosen quality level at the beginning of the sequence, whereas the TRAILING option trims bases below a selected quality score level at the end of a sequence. The SLIDINGWINDOW option considers a window of several bases at a time, and removes parts of sequence when average quality within that span of bases falls below a chosen threshold.</em>
</ul>