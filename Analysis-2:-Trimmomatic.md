<h2>Date: 2023-14-04</h2>

<h3>Methods</h3>

<h3>Results</h3>

<h3>Discussion</h3>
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