# Required Inputs

The pipeline accepts two types of inputs:

1. Raw sequencing reads (from v2.3):

   * Short reads (Illumina)

   * Long reads (Pacbio or ONT)

   * Short + Long reads

2. Assembled genomes (FASTA)

# Optional inputs

* `--custom_db`

   * Nucleotide fastas (comma-separated) containing users' personal databases for annotation

* `--nanopolish_fastq_reads` and `nanopolish_fast5_dir`

   * ONT raw data in FAST5 format for methylation caling
