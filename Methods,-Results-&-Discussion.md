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
The Burrows-Wheeler Aligner (BWA) is used for mapping short read sequences to long read sequences. In this project, the output from the flye assembly (assembly.fasta) was mapped against the Illumina short reads by using the bwa-mem algorithm. The results from BWA showed that there were a total of 3,334,544 reads of which 3,333,334 were primary reads. Out of the primary reads 98.89% were mapped correctly and 97.31% was properly paired (Table 3).
## Assembly Polishing
### Pilon
## Assembly Evaluation
### QUAST
## Annotation
### Prokka
# RNA-SEQ ANALYSIS
## RNA Mapping
### BWA
## Read Counting
### HTSeq
## Differential Gene Expression
### DESeq