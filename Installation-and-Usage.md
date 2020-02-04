# Installation and configuration

sgRNA Predictor does not require any installation besides downloading the script and putting it into your desirable folder. It may be helpful for the user, though, to turn the python script into an executable by executing the following command in a terminal:

$ chmod +x sgRNA_predictor.py

## Pre-requisites

Before running sgRNA Predictor, be sure to have all of the following softwares and Python packages installed.
* NCBI Blast + (v2.8 or higher). Keep in mind that the script will try to execute the Blastn binary that is in your $PATH.
* Python packages: argparse, os, re, sys
* Biopython (preferably its last version)

### Usage

After executing the script with the --help parameter, 