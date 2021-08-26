ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci by mapping to a reference genome.

## Long read mapping 

ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

To identify eccDNA loci by mapping to a reference genome.

### Algorithm overview.
<img width="483" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/Long_read_pipeline.png">

### Usage

```
usage: ecc_finder.py map-ont <reference.idx> <query.fq> (option)

A tool to detect eccDNA loci using ONT sequencing

positional arguments:
  <reference.idx>       index file of reference genome
  <query.fq>            query fastq file (uncompressed or bgzipped)

optional arguments:
  -h, --help            show this help message and exit

map options:
  -t INT                number of CPU threads for mapping mode
  -mm2 PATH             long read executable [minimap2]
  --mm2-params STR      minimap2 parameters ['-x map-ont']
  -l INT                minimum query length [200]
  -a INT                minimum alignment length [200]
  -5 STR, --five-prime STR
                        5' adapter sequence (sense strand) [NULL]
  -3 STR, --three-prime STR
                        3' adapter sequence (anti-sense strand) [NULL]
  -f STR, --ada-mat-rat STR
                        minimum match ratio of adapter sequence [0.80]

peak-calling options:
  -k INT                minimum length of a peak [200]
  -d INT                maximum distance between signif. sites [1000]
  -p FLT                maximum p-value [0.01]
  -q FLT                maximum q-value (FDR-adjusted p-value) [1]

validation options:
  -r <reference.fa>     reference genome fasta (uncompressed or bgzipped)
  -n INT                minimum copy number of tandem repeat in a long read [2]
  -e FLT                maximum allowed divergence rate between two consecutive repeats [0.25]
  -s INT                minimum period size of tandem repeat (>=2) [30]
  -m INT, --min-read INT
                        filter locus by unique mapped read number [3]
  -b FLT, --min-bound FLT
                        filter locus at regions by boundary coverage (# aligned bases / boundary bases)[0.8]
  -c FLT, --min-cov FLT
                        filter locus at regions by raw read coverage (# aligned bases / total bases)

output options:
  -o PATH               output directory [./eccFinder_output]
  -w                    overwrite intermediate files
  -x X                  add prefix to output [ecc.ont]

** The reference idx and query files are required **
```

##### mapping options
ecc_finder maps sequences in `<query.fa>` when they continously map to `<reference.idx>`. These files can be uncompressed or bgzipped. Use `-l` to set minimum alignment length for query. For each query sequence, syntenic alignments within `-g` bp of each other are merged into longer alignments, default 100bp. 


#### input/output options
By default, ecc_finder places all output and intermediate files in a directory named `eccFinder_output `, but this can be changed with `-o`. ecc_finder will not overwrite intermediate files that already exist in the output directory. This is to save time producing expensive alignment files. Users can set `-w` to overwrite any preexisting files.

Use the `-x` option to add the "ecc.ont" prefix to each sequence in the output.
#### mapping options
Use `-t` to set the number of threads Minimap2 uses for mapping. The `--mm2-params` options allow one to specify custom alignment parameters for Minimap2, such as --split-prefix=tmp for large genome

### Output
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
|4  |int   |Circular read number at the locus         |
|5  |int   |Repeat units of all circular reads        |
|6  |int   |Read coverage at the locus                |
|7  |int   |EccDNA sequence length                    |

## Short read mapping 
[map-sr](https://github.com/njaupan/ecc_finder/map-sr) 
## Long read assembly 
[asm-ont](https://github.com/njaupan/ecc_finder/wiki/asm-ont)
## Short read assembly 
[asm-sr](https://github.com/njaupan/ecc_finder/asm-sr) 

## Output
All output is in `eccFinder_output`, or whichever directory `-o` specifies.
**eccDNA.fasta**

>The eccDNA locus in FASTA format.

**eccDNA.csv**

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
