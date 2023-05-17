## Setup

1. Ensure data to be processed/analysed is in the correct directory structure (see [Directory structure](https://github.com/ejh243/BrainFANS/wiki/General-Conventions#directory-structure)).
2. Create folder in `scripts/<path/to/modality>/logFiles/` with your username.
3. Read the READMEs - within each `scripts/<path/to/modality>` folder there is a README containing all the information for using the scripts. 

## Submission

Briefly, jobs should be submitted from the `scripts/sequencing-OR-array/` folder on the command line using the format:

    sbatch <path/to/job/submission/script> <data-modality>

If the job is an array, numbers should be zero-based: `--array=0-<number of batch jobs>`  

Please read the READMEs for more detailed, modality-specific instructions.

If you have any problems using the scripts, please see [Troubleshooting](https://github.com/ejh243/BrainFANS/wiki/Troubleshooting), contact j.m.shields@exeter.ac.uk or post an issue.