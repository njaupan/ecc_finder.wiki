ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci using short and long reads.

## Long read assembly 

<img width="353" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Long_read_assembly.png">

### Usage 

```
usage: python ecc_finder.py asm-ont <query.fq> (option)

A tool to detect eccDNA loci using ONT sequencing

positional arguments:
  <query.fq>         query fastq file (uncompressed or bgzipped)

optional arguments:
  -h, --help         show this help message and exit

asm options:
  -t INT             number of CPU threads for asmping mode
  --five-prime STR   5' adapter sequence (sense strand) [NULL]
  --three-prime STR  3' adapter sequence (anti-sense strand) [NULL]

consensus options:
  -n INT             minimum copy number of tandem repeat in a long read [2]
  -e FLT             maximum allowed divergence rate between two consecutive repeats [0.25]
  -s INT             minimum period size of tandem repeat (>=2) [30]
  -c INT             minimum sequence identity for clustering [0.8]
  -l INT             minimum length of throw_away_sequences [200]
  -m INT             memory limit (in MB) for CD-hit clustering program [800]

output options:
  -o PATH            output directory [./eccFinder_asm_output]
  -w                 overwrite intermediate files
  -x X               add prefix to output [ecc.asm.ont]

** The query files are required **

```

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
|3  |int   |Reference end on original strand          |
|4  |int   |Circular read number at the locus         |
|5  |int   |Repeat units of all circular reads        |
|6  |int   |Read coverage at the locus                |
|7  |int   |EccDNA sequence length                    |

**ecc_finder.png**

>The Size distribution of detected eccDNA in png format.

<img width="353" alt="Size_distribution" src="https://github.com/njaupan/ecc_finder/blob/main/log/Size_distribution.png">
