Welcome to the dSMFgw wiki!

dSMF sequence reads need to be aligned with a bisulfite-conversion aware aligner. The pipeline used by Krebs **et al.** (2017, Mol Cell 67(3):411-422) uses read trimming with Trimmomatic and then QuasR for alignment and methylation calling. In my hands this pipeline has sometimes discarded up to 90% of the reads for no apparent reason. QuasR relies on Rbowtie, and as far as I can tell it is only the first version of Bowtie. This is now an old and not very good aligner. Therefore I have created a new pipeline based on bwa-meth. The pipeline contains several steps: 

1. Trimming fastq reads with Cutadapt then Trimmomatic

2. Aligning to a bisulfite converted genome with bwa-meth

3. Filtering duplicate reads with Picardtools

4. Using Bamtools filter to select only the primary alignment reads that have mapped as a pair with a Q score >=30, and that are in the FR or RF orientation (this last step does not seem to be 100% effective as many R1R2 or R2R1 reads get through).

5. Using samtools and awk to select only reads that are mapped to the same chromosome and that have an insert length >0 (this latter step removes all the extra R1R2 R2R1 mapped reads).

6. Cipping overlapping reads with Bamutil clipOverlap to avoid double counting of Cs in insert size is less than 2xread length - this produced soft clipped reads in the bam file.

These final bam files with the extension **.noOL.bam** are indexed and imported into QuasR for calling of C methylation, creating single molecule matrices and producing various plots. 

The pipeline includes QC plots of fastq files by fastq