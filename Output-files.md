A folder will be made for each gene present in the provided fasta file. The content of the 3 possible files present inside these folders will be further explained in this section.

## sgRNAs.fasta

A multi-fasta file containing all the sgRNAs predicted for each gene. Each entry, beginning with a '>', will contain the name of the gene used for predicting said sgRNA along with its number. Following the header, the user will find the sgRNA nucleotide sequence. This fasta file is the one used as query for finding off-targets during the Blastn search.

## primers.txt

A multi-fasta file containing the primers for each predicted sgRNA. The header carries information about its number, its Fold repression value, its gene's complementary sequence coordinates and, lastly, the gene's length. After the header, unlike a usual fasta file, there are always two lines corresponding to the primer's forward and reverse nucleotide sequence (always 5'-3'). After the first 4 nucleotides, the reverse primer sequence is the same as the one used for the sgRNA prediction. 

## off_targets.xlsx

A table containing information about each sgRNA target. The table contains six columns:

sgRNA_name: the number of each sgRNA - the same number as the one present in each header of the two text files.

sgRNA_Seq: the sgRNA nucleotide sequence.

Target_Seq: the nucleotide sequence of one possible match for the sgRNA.

Start: the start of the genome sequence where the sgRNA binds to.

End: the end of the genome sequence where the sgRNA binds to.

Off-target_number: the off-target number. If a sgRNA has only one off-target, it is not a off-target per se, just the gene it was generated from. If the same sgRNA has 2 or more off-targets, though, it may indicate that it might bind to an undesired region in the genome. These sgRNAs should be avoided, unless the researcher has a justifiable reason to use them.