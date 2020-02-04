# Installation and configuration

sgRNA Predictor does not require any installation besides downloading the script and putting it into your desirable folder. It may be helpful for the user, though, to turn the python script into an executable by executing the following command in a terminal:

$ chmod +x sgRNA_predictor.py

## Pre-requisites

Before running sgRNA Predictor, be sure to have all of the following softwares and Python packages installed.
* NCBI Blast + (v2.8 or higher). Keep in mind that the script will try to execute the Blastn binary that is in your $PATH.
* Python packages: argparse, os, re, sys
* Biopython (preferably its last version)

### Usage

After executing the script with the --help parameter, the following screen containing the script commands will be shown.

usage: sgRNA_predictor.py [-h] --fasta FASTA [--genome GENOME]
                          [--outdir OUTDIR]

optional arguments:

  -h, --help            show this help message and exit

  --fasta FASTA, -f FASTA

                        Inform the fasta file containing your sequence(s) of
                        interest. If thesgRNA is going to be designed to
                        target an ORF, the genes present in thefasta file must
                        be on the non-template strand, 5' > 3'.

  --genome GENOME, -g GENOME

                        Inform the fasta file containing the genome of the
                        organism. It will beused to look for possible off-
                        targets. If not informed, the program willnot look for
                        any off-targets

  --outdir OUTDIR, -o OUTDIR
                        The output directory where your files will be stored.
                        By default, they willbe stored in CRISPRi directory.
