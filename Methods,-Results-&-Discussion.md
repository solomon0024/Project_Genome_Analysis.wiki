# This section will contain all the methods, results and short discussion for each analysis I have used in this project.
# GENOME ANALYSIS
## Reads Quality control and Reads Preprocessing
### FastQC
The FastQC tool is used to evaluate the quality of our raw high throughput sequencing data. This tool provides a set of analysis such as per base sequence quality, content, GC content, N content & per sequence quality scores and GC content, overrepresented sequences, sequence length distribution and sequence duplication levels. In this project, the paired end reads of our Illumina raw data were analyzed. The results of the summary report of both reads showed that all analysis were normal/correct with a slight difference in the per base sequence quality scores between the reads. In the per base sequence quality, one read had very good quality scores throughout the whole read whereas the second read had a good quality call in the beginning but a reasonable quality score towards the end of the read. This is expected as most sequencing platforms gradually degrade as the run proceeds. 
### Trimmomatic
This tool is used to trim and crop Illumina reads and also remove adapters.  In this project, the paired end Illumina reads were analyzed using trimmomatic and showed out of the 1,666,667 read pairs approximately 92.88% passed the quality filtering and trimming, 6.44% had only the forward read passed, 0.38% had only the reverse read survived/passed the quality criteria and 0.29% where both the forward and reverse reads failed to meet the quality criterion (Table 1).
## DNA Assembly
### Flye
Flye is a de novo assembler used for assembly of sequencing reads. In this project, PacBio reads were assembled using flye. The assembly statistics results from the flye analysis showed a total length of 3,193,811 with 12 contigs of which contig 1 and 2 had lengths of 1,414,624 and 1,362,711, respectively covering approximately 87% of the total length. It also showed an N50 value of 1,362,711 which is the same length as contig 2. A mean coverage of 130 was also observed where contig 10 had the highest coverage with 166 followed by contig 11, contig 1 and contig 2 with coverage of 157, 144 and 132, respectively (Table 2).
## Mapping Reads
### BWA
The Burrows-Wheeler Aligner (BWA) was used for mapping short read sequences to long read sequences. In this project, the output from the flye assembly (assembly.fasta) was mapped against the Illumina short reads by using the bwa-mem algorithm. The results from BWA showed that there were a total of 3,334,544 reads of which 3,333,334 were primary reads. Out of the primary reads 98.89% were mapped correctly and 97.31% was properly paired (Table 3).
## Assembly Polishing
### Pilon
Pilon is a bioinformatic tool used to improve draft assemblies by finding differences between an input file of an assembly and read aligned to the input file. In this project, the input for pilon was the assembly.fasta file from the flye assembly and the alignment file from the BWA analysis. The statistics from the pilon analysis reveals that out of the 3,193,902 reads 3,193,164 had no variations observed, 647 had single nucleotide polymorphisms (SNPs), 1 multi-nucleotide polymorphisms (MNPs) and 88 indels (Table 4).
## Assembly Evaluation
### QUAST
The quality assessment tool (QUAST) evaluates genome assemblies by measuring different metrics. The output from the pilon analysis was used for QUAST and the statistics showed that it had a total length of 3,193,783 which was slightly less than the flye output. As in the flye output, the QUAST statistics also revealed 12 contigs with the largest contig of length of 1,414,631 followed by 1,362,712 which is also the N50 and an L50 of 2 (Table 5 ).
### mummerplot
This tool uses the output from an alignment algorithm, in this case nucmer to generate a dot plot comparing the two aligned sequences. For this project, the assembled and improved pilon.fasta file was used as an input and aligned against an E.faecium 745 sequence data downloaded from NCBI using nucmer. The output was used to build a mummerplot which showed the first two contigs, contig 1 and 2 cover the whole of the genome. Contig 1 is a forward match and is displayed in red whereas contig 2 is a reverse match and is displayed in green (Figure 1).
## Annotation
### Prokka
This tool is used to annotate all the relevant genomic features that are present in the contigs. The output from the pilon analysis (pilon.fasta) was used as an input in prokka and resulted in annotation files with different suffixies such as .gbk, .gff, .log, .txt and so on. The output showed that there are 12 contigs with 3,193,783 bases (similar to QUAST output) as expected and with coding sequences (CDs) of 3106, rRNA of 18, tRNA of 70 and tmRNA of 1 (Table 6).
# RNA-SEQ ANALYSIS
## RNA Mapping
### BWA
In the same manner as in the genome analysis section BWA was used for mapping RNA-seq reads. The bwa mem algorithm was again used with the pilon output (pilon.fasta) and the RNA-Seq data for both the serum and BH. These were run one by one and the resulting .sam files were converted into .bam files for further analysis. The output statistics from BWA show that for the RNA-Seq serum and the RNA-Seq BH all six paired reads had a >99% mapping rate (Table 7).
## Read Counting
### HTSeq
The HTSeq tool is used to count reads that map on genomic features/ genes. For this purpose, we use the .gff file generated during prokka without the sequences and the .bam files from the BWA RNA-Seq analysis. 
## Differential Gene Expression
### DESeq