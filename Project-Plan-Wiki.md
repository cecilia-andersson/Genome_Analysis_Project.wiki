<body>
<h1>Genome Analysis Project Plan</h1>
<h2>Paper: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”
<br>Name: Cecilia Andersson
</h2>


<h3> Purpose of Study </h3>


Studying the factors which contribute to the seasonally occurring hypoxic "dead zone" in the northern Gulf of Mexico (nGOM) is integral to finding and proposing solutions to manage it. These seasonal "dead zones" occur when bacterioplankton and other small organisms use dissolved oxygen to metabolize the large amounts dead algae following an algal bloom, so it is important to characterize these (often unculturable) microorganisms, as well as their metabolic pathways contributing to this environmental depletion of dissolved oxygen (DO).
In order to do this, we will perform a metagenomic analysis on the microorganisms -- assemble genomes to identify distinct species, annotate the genomes, and use transcriptome analyses to predict metabolic pathways.


<details>
<summary>
<h3> Data Overview </h3>
</summary>
<ul>
<li> <strong>Collection site background:</strong>  Precise location of sites, DO levels, and nutrient content will be included when I access site data.  
</li>
<li> <strong>Initial sample types:</strong> Genomic DNA and total RNA  
</li>
<li> <strong>Processed sample types:</strong> Genomic DNA and cDNA (from mRNA only)  
</li>
<li> <strong>Sample collection:</strong> Saltwater samples were collected from two sites (one with normal DO levels, one with low DO levels) in the northern Gulf of Mexico. From these samples, DNA and RNA were extracted and purified. DNA quantity was determined, and RNA quality was measured. RNA with RNA Integrity Number (16s/23s rRNA) less than 8 was discarded and ribosomal RNA was removed, leaving only mRNA. This mRNA was then reverse transcribed to cDNA prior to sequencing.  
</li>
<li> <strong>Illumina sequencing:</strong> Genomic DNA and cDNA sequenced separately, producing 100bp paired-end reads for fragments sized 180bp.  
</li>
</ul>
</details>

<details>
<summary>
<h3> Software Overview </h3>
</summary>
<ul style="list-style-type:square">
<li> <strong>FastQC:</strong> 
</li>
<li> <strong>Trimmomatic:</strong>
</li>
<li> <strong>Megahit:</strong>
</li>
<li> <strong>Metabat:</strong>
</li>
<li> <strong>CheckM / Quast:</strong>
</li>
<li> <strong>PhyloPhlan:</strong>
</li>
<li> <strong>Prokka:</strong>
</li>
<li> <strong>HtSeq / Dseq2:</strong>
</li>
</ul>
</details>

<details>
<summary>
<h3> Main Steps of Study </h3>
</summary>


<details>
<summary>
<h4 align="center">Reads quality check (pre-trimmed)</h4>
</summary>   

**Purpose:** *To assess quality of DNA and RNA reads, and identify low-quality reads for trimming*  
**Program:** FastQC [documentation](https://home.cc.umanitoba.ca/~psgendb/doc/fastqc.help), [help](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/)   
**Est. Time:** ~15 min  
**Input Data:** DNA and RNA sequence files (Illumina Fastq)  
**Output Data:** HTML file and .zip file [tutorial1](https://rtsf.natsci.msu.edu/genomics/tech-notes/fastqc-tutorial-and-faq.aspx), [tutorial2](https://hbctraining.github.io/Intro-to-rnaseq-hpc-salmon/lessons/qc_fastqc_assessment.html)    
**Parameters:**  
</details>

<details>
<summary>
<h4>Trimming</h4>
</summary>

**Purpose:** *To remove adapter sequences and low quality reads*   
**Program:** Trimmomatic [manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)  
**Est. Time:** ?  
**Input Data:** Illumina fastq files, including gzip (.gz) and bzip2 (.bz2) compressed files   
**Output Data:** Paired (fwd) fastq, Paired (rev) fastq, Unpaired (fwd) fastq, Unpaired (rev) fastq  
**Parameters:** 

</details>

<details>
<summary>
<h4>Reads quality check (post-trimming)</h4>
</summary>

**Purpose:** *To assess the quality of mRNA and DNA reads after trimming*      
**Program:** FastQC    
**Est. Time:** ~15 min  
**Input Data:** DNA and RNA sequence files (Illumina Fastq)  
**Output Data:** HTML file and .zip file  
**Parameters:**  

</details>

<details>
<summary>
<h4>Metagenome assembly</h4>
</summary>
  
**Purpose:** *To align sequences into contigs*      
**Program:** Megahit [info](https://www.metagenomics.wiki/tools/assembly/megahit), [manual](https://docs.csc.fi/apps/megahit/#manual)   
**Est. Time:** ~6h (2 cores)  
**Input Data:** Two paired-end fastq files (compressed .gz ok)  
**Output Data:** Assembled contigs in fasta file   
**Parameters:**  

</details>

<details>
<summary>
<h4> Quality check of assembly</h4>
</summary>

**Purpose:** *To identify misassemblies, quantify metrics (no. uncalled bases, mismatches, etc.)*      
**Program:** Quast [manual](https://quast.sourceforge.net/docs/manual.html)  
**Est. Time:** ~45 min (2cores)  
**Input Data:** Assembled contigs in fasta format (compressed file ok)  
**Output Data:** ~10 report files (including report plots pdf, summary txt, k-mer contig and reads-specific info)   
**Parameters:**  

</details>

<details>
<summary>
<h4>Binning</h4>
</summary>

**Purpose:** *To identify separate genomes*      
**Program:** Metabat [wiki](https://bitbucket.org/berkeleylab/metabat/wiki/Best%20Binning%20Practices), [tutorial](https://gensoft.pasteur.fr/docs/MetaBAT/2.15/)  
**Est. Time:** ~30 min (2 cores)  
**Input Data:** Assembly file in fasta format  
**Output Data:** Discovered bins saved in fasta format  
**Parameters:**  

</details>

<details>
<summary>
<h4> Quality check of binning</h4>
</summary>

**Purpose:**      
**Program:** CheckM (binning)  
**Est. Time:** ~2h (2 cores)   
**Input Data:**  
**Output Data:**  
**Parameters:**  

</details>

<details>
<summary>
<h4>Functional annotation</h4>
</summary>

**Purpose:**      
**Program:** Prokka     
**Est. Time:** ~1h (2 cores)  
**Input Data:**  
**Output Data:**  
**Parameters:**  

</details>

<details>
<summary>
<h4>RNA Mapping</h4>
</summary>

**Purpose:**      
**Program:** BWA   
**Est. Time:** ~6h (2 cores)  
**Input Data:**  
**Output Data:**  
**Parameters:**  

</details>

<details>
<summary>
<h4>Phylogenetic placement of bins</h4>
</summary>

**Purpose:**      
**Program:** PhyloPhlan   
**Est. Time:** ~6h (2 cores)  
**Input Data:**  
**Output Data:**  
**Parameters:**  

</details>

<details>
<summary>
<h4> Analysis of expression of different bins</h4>
</summary>

**Purpose:** *Counting mapped reads (Differential expression cannot be performed because the data will not have enough statistical power)*      
**Program:** HTseq   
**Est. Time:** ?  
**Input Data:**  
**Output Data:**  
**Parameters:**  

</details>



</details>


</body>
