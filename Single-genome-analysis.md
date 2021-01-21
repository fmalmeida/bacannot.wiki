# About

Welcome to the bacannot wiki. The goal of this wiki is to provide a walk-through to the pipeline showing how to execute and not to talk about all its parameters since we have a [bigger manual](https://bacannot.readthedocs.io/en/latest/) that describes it all. In this wiki page, we will show the user how to run the pipeline for a single genome.

# Inputs

The pipeline accepts two types of inputs:

1. Raw sequencing reads (from v2.3):

   * Short reads (Illumina)

   * Long reads (Pacbio or ONT)

   * Short + Long reads

2. Assembled genomes (FASTA)

# Annotating from raw reads

To run the pipeline with raw reads, the user must properly set the following parameters: 

* `--sreads_paired` (to set path to Illumina paired reads)

* `--sreads_single` (to set path to Illumina unpaired reads)

* `--lreads` (to set path to long reads)

* `--lreads_type` (set whether long reads are `pacbio` or `nanopore`.

The pipeline is capable of assembling the genome with only short reads (via [Unicycler](https://github.com/rrwick/Unicycler)), with only long reads (via [Flye](https://github.com/fenderglass/Flye)) or with both short and long reads (via [Unicycler](https://github.com/rrwick/Unicycler)).

For instance, using the [unicycler sample data](https://github.com/rrwick/Unicycler/tree/master/sample_data) user's could run the pipeline as follows:

```bash
# Short paired reads only
# Pay attention that the *{1,2}* notation is required to properly join read pairs
nextflow run fmalmeida/bacannot --sreads_paired "short_reads_{1,2}.fastq.gz" --prefix example_1 --outdir 00_ANNOTATION

# Long reads only
# Pay attention on the proper identification of reads with `--lreads_type`
nextflow run fmalmeida/bacannot --lreads long_reads_high_depth.fastq.gz --lreads_type nanopore --prefix example_2 --outdir 00_ANNOTATION

# Hybrid assembly
nextflow run fmalmeida/bacannot --sreads_paired "short_reads_{1,2}.fastq.gz" --lreads long_reads_high_depth.fastq.gz \
--lreads_type nanopore --prefix example_3 --outdir 00_ANNOTATION
```

> Obse: For users that want to have more control over the assembly process I recommend taking a look at our [multi-platform genome assembly pipeline (MpGAP)](https://github.com/fmalmeida/MpGAP) that is specific for the task and gives more flexibility to the user.

# Annotating an assembled genome

For users that already have assembled genomes, the execution is even simpler since the only requirement is the FASTA file. Here we show a minimal example using the [unicycler sample data](https://github.com/rrwick/Unicycler/tree/master/sample_data).

```bash
# Annotating an assembled genome
nextflow run fmalmeida/bacannot --genome reference.fasta --prefix example_4 --outdir 00_ANNOTATION
```

# Outputs

The output directory tree, the main results and the shiny parser for the results are explained at the [outputs page](https://github.com/fmalmeida/bacannot/wiki/Outputs).

# Custom blast database

Additionally, the pipeline enables that the user gives a custom (personal) database for annotation. The database must be a nucleotide FASTA and follow a few header rules that are explained at the [custom db page](https://github.com/fmalmeida/bacannot/wiki/Custom-db).
