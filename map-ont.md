ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci by mapping to a reference genome.

## Usage

```
usage: python eccFinder_map-ont.py <reference.idx> <query.fq> (options)

A tool to detect eccDNA loci using ONT sequencing

positional arguments:
  <reference.idx>    index file of reference genome
  <query.fq>         query fastq file (uncompressed or bgzipped)

optional arguments:
  -h, --help         show this help message and exit

map options:
  -t INT             number of CPU threads for mapping mode
  -m PATH            long read executable [minimap2]
  --mm2-params STR   minimap2 parameters ['-x map-ont']
  -q INT             minimum query length [200]
  -a INT             minimum alignment length [200]
  -g INT             maximum distance between significant site [100]

validation options:
  -r <reference.fa>  reference genome fasta (uncompressed or bgzipped)
  -c INT             minimum copy number of tandem repeat in a long read [2]
  -e FLT             maximum allowed divergence rate between two consecutive repeats [0.25]
  -p INT             minimum period size of tandem repeat (>=2) [30]
  -P INT             maximum period size of tandem repeat (<=4294967295) [100K], note capital P
  --min-read INT     filter locus by unique mapped read number [3]
  --min-bound FLT    filter locus at regions by boundary coverage [0.8]
  --min-cov FLT      filter locus at regions by raw read coverage [AUTO]

output options:
  -o PATH            output directory [./eccFinder_output]
  -w                 overwrite intermediate files
  -x X               add prefix to output [ecc.ont]
```

### mapping options
ecc_finder maps sequences in `<query.fa>` when they continously map to `<reference.idx>`. These files can be uncompressed or bgzipped. Use `-l` to set minimum alignment length for query. For each query sequence, syntenic alignments within `-g` bp of each other are merged into longer alignments, default 100bp. 


### input/output options
By default, ecc_finder places all output and intermediate files in a directory named `eccFinder_output `, but this can be changed with `-o`. ecc_finder will not overwrite intermediate files that already exist in the output directory. This is to save time producing expensive alignment files. Users can set `-w` to overwrite any preexisting files.

Use the `-x` option to add the "ecc.ont" prefix to each sequence in the output.
### mapping options
Use `-t` to set the number of threads Minimap2 uses for mapping. The `--mm2-params` options allow one to specify custom alignment parameters for Minimap2, such as --split-prefix=tmp for large genome

## Output
All output is in `eccFinder_output`, or whichever directory `-o` specifies.

**Ecc.ont.fasta**

>The eccDNA locus in FASTA format.

**Ecc.ont.csv**

>The eccDNA locus in csv format.


|Col|Type  |Description                               |
|--:|:----:|:-----------------------------------------|
|1  |string|Reference sequence name                   |
|2  |int   |Reference start on original strand        |
|3  |int   |Reference start on original strand        |
|4  |int   |circular read number at the locus         |
|5  |int   |repeat units of all circular reads        |
|6  |int   |read coverage at the locus                |
|7  |int   |eccDNA sequence length                    |

## Determining repeat unit boundary using Tidehunter
<img width="433" alt="Determining_repeat_unit_tidehunter" src="https://user-images.githubusercontent.com/8072119/130788739-9d5a5fe8-f971-47c6-926a-8b8e3d1716b4.png">