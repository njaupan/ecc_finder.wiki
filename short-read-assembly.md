ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci using short and long reads.

<img width="353" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Assembly.png">

## Usage 

```
usage: ecc_finder.py asm-sr <query.fq1> <query.fq2> (option)

A tool to detect eccDNA loci using ONT sequencing

positional arguments:
  <query1.fq>  query forward fastq file (uncompressed or bgzipped)
  <query2.fq>  query reverse fastq file (uncompressed or bgzipped)

optional arguments:
  -h, --help   show this help message and exit

asm options:
  -t INT       number of CPU threads for mapping mode
  -l INT       minimum fasta length of assembly[100]

output options:
  -o PATH      output directory [./eccFinder_asm_output]
  -w           overwrite intermediate files
  -x X         add prefix to output [ecc.asm.sr]

** The paired end query files are required **
```

## Output
All output is in `eccFinder_asm_output`, or whichever directory `-o` specifies.

**Overview**

|Col|Type  |Description                                                        |
|--:|:----:|:------------------------------------------------------------------|
|1  |file  |Assembly FASTA file of the eccDNA sequence: ecc.asm.sr.fasta       |
|2  |file  |Assembly Graph file of the eccDNA sequence: ecc.asm.sr.gfa         |
|3  |file  |Read quality report file: ecc.asm.sr.html                          |
|4  |file  |Read fastq file after adapter removal: ecc.asm.sr.{R1,R2}.fastq.gz |

## Video
Run Example4: watch the video [Short-read-assembly_Video_example](https://www.youtube.com/watch?v=vCyjzNrAYXo) using the Arabidopsis eccDNA sequencing subsample in the folder test_samples.
