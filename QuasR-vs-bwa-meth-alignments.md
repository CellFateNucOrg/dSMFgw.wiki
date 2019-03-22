# Comparing QuasR and bwa-meth alignments of dSMF data

Using QuasR to align my dSMF data I found great variability in the number of mapped reads depending on the library. In some cases up to 90% of the reads were not aligned. For example, for two genome wide dSMF libraries of wildtype *C. elegans*, the QuasR QC showing similar metrics for the two library, such as the read quality:

However mapping efficiency differed hugely:

Most (87.5%) of the reads from the N2_dSMFv016gw library were not mapped!

As far as I can tell, QuasR uses RBowtie, which uses Bowtie1, this is a rather old aligner by today's standards. I decided to test a newer aligner: bwa-meth which is a wrapper around the bwa aligner that maps to bisulfite converted genomes (https://arxiv.org/abs/1401.1129). Note: I also briefly tested Bismark2 which uses Bowtie2 rather than Bowtie1, but did not find a great improvement in mapping, though I did not spend much time on it, as the initial results with bwa-meth seemed so much better.

Bwa-meth immediately aligned many more reads than QuasR for both libraries. But the bam files required several more cleanup steps:

1) PCR and optical duplicates were removed with Picard tools.
2) Only reads mapped as pairs in correct orientation (*either* read *or* mate mapped to reverse strand) and with a minimal Q score (Q30) were kept (orientation selection did not seem to work properly as wrongly oriented reads still remained).
3) Reads not mapped to same chromosome or with insert size=0 were discarded (that last condition removed the remaining misoriented reads).





