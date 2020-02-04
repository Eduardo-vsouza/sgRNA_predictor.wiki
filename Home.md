# **Quick guide for whoever is in a hurry**

$ python3 sgRNA_predictor.py --fasta <cds_file.fasta> --genome <reference_genome.fasta> --outdir <output_directory>

DO NOT INCLUDE '<' OR '>'.

------------------------------------------------------------------------------------------------

## Intro

Greetings, 

The python Script 'sgRNA_predictor.py' was designed for predicting single guide RNAs (sgRNA) of a whole organism's genome and for designing their respective primers for CRISPR interference. It runs only on a Unix machine and is currently optimized for the _Mycobacterium_ genus, as the Protospacer adjacent motifs (PAMs) the script looks for and their respective fold repression values are all based on Rock et. al [1] findings. In spite of that, if the user wishes to execute the script in order to find possible sgRNAs for genes in other organisms, they may do so, after assuring these PAMs are just as effective for their organism as they are for Mycobacteria. The predictor executable file may also search for possible off-targets for the predicted sgRNAs. It does so by performing a Blastn search against a reference genome (or any genome provided by the user - it is possible to use a de novo assembled genome as well) and reporting any matches for the sgRNA query. Note that the target gene will also be reported as a match, so a result showing only 1 match means the sgRNA does not have any off-targets - at least by performing this preliminar search.

Currently, sgRNA Predictor is designed to work properly when the user provides a NCBI multi-fasta file containing all the coding sequences of an organism. This is important because the identifiers provided by NCBI are used to create directories for each gene and their respective sgRNAs, sgRNAs primers and off-targets. In the future, support to EMBL, Uniprot and other databases may be added as well. There are not any constraints for the Genome file, any fasta file containing a nucleotide sequence will work as the Subject for the Blastn search. 

Check the other wiki pages for more information about sgRNA Predictor.

References:

[1] Rock, Jeremy M., et al. "Programmable transcriptional repression in mycobacteria using an orthogonal CRISPR interference platform." Nature microbiology 2.4 (2017): 1-9.

