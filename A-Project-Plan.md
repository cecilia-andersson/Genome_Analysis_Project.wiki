<body>
<h1>Genome Analysis Project Plan</h1>
<h2> Paper: Metabolic Roles of Uncultivated Bacterioplankton Lineages in the Northern Gulf of Mexico “Dead Zone”     
</h2> 

<h3> Purpose of Study </h3>


Studying the factors which contribute to the seasonally occurring hypoxic "dead zone" in the northern Gulf of Mexico (nGOM) is integral to finding and proposing solutions to manage it. These seasonal "dead zones" occur when bacterioplankton and other small organisms use dissolved oxygen to metabolize the large amounts dead algae following an algal bloom, so it is important to characterize these (often unculturable) microorganisms, as well as their metabolic pathways contributing to this environmental depletion of dissolved oxygen (DO).
In order to do this, I will perform a metagenomic analysis on the microorganisms from two of the six collection site locations used in this 2017 paper -- I will assemble and bin genomes to identify distinct species, perform functional annotation on the sequences, and use transcriptome analyses to predict metabolic pathways.

<h3>Project Goals</h3>


<details>
<summary>
<h3> Data Overview </h3>
</summary>
<ul>
<li> <strong>SRA accession:</strong> SAMN05791315 to SAMN05791320 (DNA) and SAMN05791321 to SAMN05791326 (RNA)       
</li>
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
<h3> Main Steps of Study & Software </h3>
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
**Parameters:** Use “--kmin-1pass” to reduce memory usage or it will crash in UPPMAX   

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

**Purpose:** *To assess quality of bins, as well as genome quality by comparing to taxonomy/ref genome data*      
**Program:** CheckM (binning) [manual](https://github.com/Ecogenomics/CheckM/wiki/Overview)  
**Est. Time:** ~2h (2 cores)   
**Input Data:** Binned genes in fasta format (fna ending!)   
**Output Data:** Variety: output report and downloadable QC files [example](https://kbase.us/applist/apps/kb_Msuite/run_checkM_lineage_wf/release)  
**Parameters:**  

</details>

<details>
<summary>
<h4>Functional annotation</h4>
</summary>

**Purpose:** *"PROKKA automates the process of locating open reading frames (ORFs) and RNA regions on contigs, translating ORFs to protein sequences, searching for protein homologs and producing standard output files."* [source](https://metagenomics-workshop.readthedocs.io/en/2014-11-uppsala/functional-annotation/prokka.html)      
**Program:** Prokka [manual](https://github.com/tseemann/prokka)     
**Est. Time:** ~1h (2 cores)  
**Input Data:** Assembly data in fasta format  
**Output Data:** Tab-delimited file of genome annotations (GFF); Genbank file (GBK)   
**Parameters:**  

</details>

<details>
<summary>
<h4>RNA Mapping</h4>
</summary>

**Purpose:** *Mapping reads to reference genomes*      
**Program:** BWA [manual](https://github.com/lh3/bwa), [tutorial](https://bio-bwa.sourceforge.net/bwa.shtml#4)   
**Est. Time:** ~6h (2 cores)   
**Input Data:** Fasta format alignment file? Fastq format paired-end reads?  
**Output Data:** SAM file (sequence alignment map) [more info](https://samtools.sourceforge.net/)  
**Parameters:**  

</details>

<details>
<summary>
<h4>Phylogenetic placement of bins</h4>
</summary>

**Purpose:** *Reconstructing phylogenies of prokaryotes, "PhyloPhlAn can assign both genomes and metagenome-assembled genomes (MAGs) to species-level genome bins (SGBs)."*       
**Program:** PhyloPhlan [reference/manual](https://github.com/biobakery/phylophlan)  
**Est. Time:** ~6h (2 cores)  
**Input Data:** Assembly fasta files  
**Output Data:** Treefiles(?)  
**Parameters:**  

</details>

<details>
<summary>
<h4> Analysis of expression of different bins</h4>
</summary>

**Purpose:** *Counting and comparing mapped reads (Differential expression cannot be performed because the data will not have enough statistical power)*      
**Program:** HTseq [manual](https://htseq.readthedocs.io/en/master/)   
**Est. Time:** ?  
**Input Data:** GTF file [tutorial](https://htseq.readthedocs.io/en/master/counting.html#counting)  
**Output Data:** txt file  
**Parameters:**  

</details>



</details>


</body>

