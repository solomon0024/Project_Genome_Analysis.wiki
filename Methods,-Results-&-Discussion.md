# This section will contain all the methods, results and short discussion for each analysis I have used in this project.
# GENOME ANALYSIS
## Reads Quality control and Reads Preprocessing
### FastQC
The FastQC tool is used to evaluate the quality of our raw high throughput sequencing data. This tool provides a set of analysis such as per base sequence quality, content, GC content, N content & per sequence quality scores and GC content, overrepresented sequences, sequence length distribution and sequence duplication levels. In this project, the paired end reads of our Illumina raw data were analyzed. The results of the summary report of both reads showed that all analysis were normal/correct with a slight difference in the per base sequence quality scores between the reads. In the per base sequence quality, one read had very good quality scores throughout the whole read whereas the second read had a good quality call in the beginning but a reasonable quality score towards the end of the read. This is expected as most sequencing platforms gradually degrade as the run proceeds.

Figure 1 a and b. FastQC results for the forward and reverse Illumina reads.
[fastqc1.pdf](https://github.com/solomon0024/Project_Genome_Analysis/files/15273115/fastqc1.pdf)
[fastqc2.pdf](https://github.com/solomon0024/Project_Genome_Analysis/files/15273117/fastqc2.pdf)

### Trimmomatic
This tool is used to trim and crop Illumina reads and also remove adapters.  In this project, the paired end Illumina reads were analyzed using trimmomatic and showed out of the 1,666,667 read pairs approximately 92.88% passed the quality filtering and trimming, 6.44% had only the forward read passed, 0.38% had only the reverse read survived/passed the quality criteria and 0.29% where both the forward and reverse reads failed to meet the quality criterion (Table 1).

Table 1. Output of reads statistics after trimmomatic.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/10/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/10/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl67
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl68
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl69
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl70
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl71
	{font-size:12.0pt;
	font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl72
	{font-size:12.0pt;
	font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl73
	{font-size:12.0pt;
	font-weight:700;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl74
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl75
	{font-size:12.0pt;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-size:12.0pt;
	border:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  | Read Pairs | %
-- | -- | --
Input Read Pairs | 1,666,667 |  
Both Surviving | 1,548,078 | 92,88
Forward Only   Surviving | 107,381 | 6,44
Reverse Only   Surviving | 6,331 | 0,38
Dropped | 4,877 | 0,29



</body>

</html>


## DNA Assembly
### Flye
Flye is a de novo assembler used for assembly of sequencing reads. In this project, PacBio reads were assembled using flye. The assembly statistics results from the flye analysis showed a total length of 3,193,811 with 12 contigs of which contig 1 and 2 had lengths of 1,414,624 and 1,362,711, respectively covering approximately 87% of the total length. It also showed an N50 value of 1,362,711 which is the same length as contig 2. A mean coverage of 130 was also observed where contig 10 had the highest coverage with 166 followed by contig 11, contig 1 and contig 2 with coverage of 157, 144 and 132, respectively (Table 2).

Table 2. Results of contig lengths and coverage after flye assembly.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/11/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/11/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;}
.xl66
	{font-size:12.0pt;
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl67
	{font-size:12.0pt;
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl68
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl69
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl70
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl71
	{font-size:12.0pt;
	text-align:right;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl72
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl73
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl74
	{font-size:12.0pt;
	font-weight:700;
	border:1.0pt solid windowtext;}
.xl75
	{color:black;
	font-size:12.0pt;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl76
	{color:black;
	font-size:12.0pt;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl77
	{color:black;
	font-size:12.0pt;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Contigs | Length | Coverage
-- | -- | --
contig_1 | 1,414,624 | 144
contig_2 | 1,362,711 | 132
contig_12 | 201,981 | 93
contig_5 | 65,554 | 28
contig_4 | 38,955 | 89
contig_11 | 32,424 | 157
contig_8 | 26,519 | 44
contig_13 | 18,631 | 31
contig_10 | 15,141 | 166
contig_9 | 10,869 | 39
contig_6 | 3,642 | 31
contig_3 | 2,760 | 87



</body>

</html>


## Mapping Reads
### BWA
The Burrows-Wheeler Aligner (BWA) was used for mapping short read sequences to long read sequences. In this project, the output from the flye assembly (assembly.fasta) was mapped against the Illumina short reads by using the bwa-mem algorithm. The results from BWA showed that there were a total of 3,334,544 reads of which 3,333,334 were primary reads. Out of the primary reads 98.89% were mapped correctly and 97.31% was properly paired (Table 3).

Table 3. Reads statistics after BWA.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/09/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/09/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;
	font-weight:700;
	border:1.0pt solid windowtext;}
.xl66
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl67
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl68
	{font-size:12.0pt;
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl69
	{font-size:12.0pt;
	text-align:right;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl70
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl71
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl72
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Reads | # of reads
-- | --
Total Reads | 3,334,544
Mapped Reads | 3,297,643 (98,89%)
Primary Reads | 3,333,334 (99,96%)
Primary Mapped   Reads | 3,296,433 (98,89%)
Properly   Paired Reads | 3,243,688 (97,31%)



</body>

</html>


## Assembly Polishing
### Pilon
Pilon is a bioinformatic tool used to improve draft assemblies by finding differences between an input file of an assembly and read aligned to the input file. In this project, the input for pilon was the assembly.fasta file from the flye assembly and the alignment file from the BWA analysis. The statistics from the pilon analysis reveals that out of the 3,193,902 reads 3,193,164 had no variations observed, 647 had single nucleotide polymorphisms (SNPs), 1 multi-nucleotide polymorphisms (MNPs) and 88 indels (Table 4).

Table 4. Results of different assessments of reads after pilon.
| Assessments   | # of reads        |
| ------------- | ----------------- |
| records       | 3,193,902         |
| no-ALTs       | 3,193,164         |
| SNPs          | 647               |
| MNPs          | 1                 |
| indels        | 88                |
| others        | 2                 |



## Assembly Evaluation
### QUAST
The quality assessment tool (QUAST) evaluates genome assemblies by measuring different metrics. The output from the pilon analysis was used for QUAST and the statistics showed that it had a total length of 3,193,783 which was slightly less than the flye output. As in the flye output, the QUAST statistics also revealed 12 contigs with the largest contig of length of 1,414,631 followed by 1,362,712 which is also the N50 and an L50 of 2 (Table 5 ).

Table 5. QUAST statistics for contigs and reads.
| Measurements                | # of contigs/reads |
| --------------------------- | ------------------ |
| # contigs (>= 0 bp)         | 12                 |
| # contigs (>= 1000 bp)      | 12                 |
| # contigs (>= 5000 bp)      | 10                 |
| # contigs (>= 10000 bp)     | 10                 |
| # contigs (>= 25000 bp)     | 7                  |
| # contigs (>= 50000 bp)     | 4                  |
| Total length (>= 0 bp)      | 3,193,783          |
| Total length (>= 1000 bp)   | 3,193,783          |
| Total length (>= 5000 bp)   | 3,187,381          |
| Total length (>= 10000 bp)  | 3,187,381          |
| Total length (>= 25000 bp)  | 3,142,736          |
| Total length (>= 50000 bp)  | 3,044,873          |
| # contigs                   | 12                 |
| Largest contig              | 1,414,631          |
| Total length                | 3,193,783          |
| GC (%)                      | 37.71              |
| N50                         | 1,362,712          |
| N75                         | 1,362,712          |
| L50                         | 2                  |
| L75                         | 2                  |
| # N's per 100 kbp           | 0                  |

### mummerplot
This tool uses the output from an alignment algorithm, in this case nucmer to generate a dot plot comparing the two aligned sequences. For this project, the assembled and improved pilon.fasta file was used as an input and aligned against an E.faecium 745 sequence data downloaded from NCBI using nucmer. The output was used to build a mummerplot which showed the first two contigs, contig 1 and 2 cover the whole of the genome. Contig 1 is a forward match and is displayed in red whereas contig 2 is a reverse match and is displayed in green (Figure 2).
![mummerplot](https://github.com/solomon0024/Project_Genome_Analysis/assets/164361592/eda07b4b-790b-48de-b711-188fe77343e6)

### Blastn
This tool was used for homology search of our assembly to a closely related genome. In this project, we used our output from pilon and downloaded the Enterococcus faecium E745 genome from NCBI and 
## Annotation
### Prokka
This tool is used to annotate all the relevant genomic features that are present in the contigs. The output from the pilon analysis (pilon.fasta) was used as an input in prokka and resulted in annotation files with different suffixies such as .gbk, .gff, .log, .txt and so on. The output showed that there are 12 contigs with 3,193,783 bases (similar to QUAST output) as expected and with coding sequences (CDs) of 3106, rRNA of 18, tRNA of 70 and tmRNA of 1 (Table 6).

Table 6. Output statistics after running Prokka.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/02/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/02/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl66
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl67
	{font-size:12.0pt;
	font-weight:700;
	border:1.0pt solid windowtext;}
.xl68
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl69
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl70
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl71
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl72
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl73
	{font-size:12.0pt;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Measurements | # of
-- | --
contigs | 12
bases | 3,193,783
CDS | 3,106
rRNA | 18
tRNA | 70
tmRNA | 1



</body>

</html>


# RNA-SEQ ANALYSIS
## RNA Mapping
### BWA
In the same manner as in the genome analysis section BWA was used for mapping RNA-seq reads. The bwa mem algorithm was again used with the pilon output (pilon.fasta) and the RNA-Seq data for both the serum and BH. These were run one by one and the resulting .sam files were converted into .bam files for further analysis. The output statistics from BWA show that for the RNA-Seq serum and the RNA-Seq BH all six paired reads had a >99% mapping rate (Table 7).
Table 7. BWA analysis for the BH and serum conditions.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/03/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/03/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{font-size:12.0pt;}
.xl66
	{font-size:12.0pt;
	text-align:right;}
.xl67
	{font-size:12.0pt;
	border:.5pt solid windowtext;}
.xl68
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl69
	{font-size:12.0pt;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl70
	{font-size:12.0pt;
	border:1.0pt solid windowtext;}
.xl71
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl72
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl73
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl74
	{font-size:12.0pt;
	font-weight:700;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl75
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl77
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl78
	{font-size:12.0pt;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl79
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl80
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl81
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl82
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl83
	{font-size:12.0pt;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl84
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl85
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl86
	{font-size:12.0pt;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl87
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  | RNA_Seq_BH1 | RNA_Seq_BH2 | RNA_Seq_BH3 | RNA_Seq_Serum1 | RNA_Seq_Serum2 | RNA_Seq_Serum3
-- | -- | -- | -- | -- | -- | --
Total Reads | 27,538,978 | 27419326 | 24850269 | 26174911 | 29426020 | 28114961
Mapped Reads | 27,283,267 (99.07%) | 27177868 (99.12%) | 24630386 (99.12%) | 25915057 (99.01%) | 29169206 (99.13%) | 27838375 (99.02%)
Primary Reads | 27,513,752 | 27395308 | 24827942 | 26141126 | 29385498 | 28077320
Primary Mapped   Reads | 27,258,041 (99.07%) | 27153850 (99.12%) | 24608059 (99.11%) | 25881272 (99.01%) | 29128684 (99.13%) | 27800734 (99.01%)
Properly   Paired Reads | 26,749,826 (97.22%) | 26650392 (97.28%) | 24155364 (97.29%) | 25301758 (96.79%) | 28499074 (96.98%) | 27259836 (97.09%)



</body>

</html>
 
## Read Counting
### HTSeq
The HTSeq tool is used to count reads that map on genomic features/ genes. For this purpose, we use the .gff file generated during prokka without the sequences and the .bam files from the BWA RNA-Seq analysis. The output from HTSeq includes an htseq counts table and statistics from HTSeq which included count reads for __no_feature (reads which could not be assigned any feature), __ambiguous (reads which could have been assigned to more than one feature), __too_low_aQual (reads which were skipped due to low alignment quality), __not_aligned (reads which were not aligned) and __alignment_not_unique (reads with more than one reported alignment). This statistics showed that the RNA-Seq serum had more count reads for the __no_feature and __too_low_aQual assessments where as the RNA-Seq BH had higher count reads for the __ambiguous assessment (Table 8).

Table 8. HTSeq analysis for the BH and serum conditions.
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/04/clip.htm">
<link rel=File-List
href="file:///C:/Users/User/AppData/Local/Temp/msohtmlclip1/04/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl66
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl67
	{color:black;
	font-size:12.0pt;
	font-weight:700;
	font-family:Aptos, sans-serif;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl68
	{font-size:12.0pt;
	text-align:right;
	border:.5pt solid windowtext;}
.xl69
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl70
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl71
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border:.5pt solid windowtext;}
.xl72
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl73
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl74
	{font-size:12.0pt;
	font-weight:700;
	text-align:center;
	border-top:1.0pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl75
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl76
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl77
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl78
	{font-size:12.0pt;
	text-align:right;
	border:1.0pt solid windowtext;}
.xl79
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl80
	{font-size:12.0pt;
	mso-number-format:"\#\,\#\#0";
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl81
	{font-size:12.0pt;
	text-align:right;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


  | RNA_Seq_BH1 | RNA_Seq_BH2 | RNA_Seq_BH3 | RNA_Seq_Serum1 | RNA_Seq_Serum2 | RNA_Seq_Serum3
-- | -- | -- | -- | -- | -- | --
__no_feature | 850,434 | 821,065 | 772,122 | 4,113,752 | 4,393,221 | 4,435,205
__ambiguous | 1,049,206 | 1,150,677 | 984,895 | 575,101 | 690,37 | 614,711
__too_low_aQual | 146,497 | 137,798 | 128,820 | 213,178 | 253,064 | 237,210
__not_aligned | 127,406 | 120,214 | 109,499 | 129,260 | 127,628 | 137,586
__alignment_not_unique | 0 | 0 | 0 | 0 | 0 | 0



</body>

</html>

## Differential Gene Expression
### DESeq
The DESeq tool is used to analyze count table, in this case from the HTSeq analysis, to search for differentially expressed genes between the serum and BH conditions. The HTSeq counts result table was used as input for DESeq and provided an output where we visualized the top 10 differentially expressed genes between the serum and BH conditions using a heatmap (Figure 3).

[Rplot.pdf](https://github.com/solomon0024/Project_Genome_Analysis/files/15273010/Rplot.pdf)
