ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci by mapping to a reference genome.

## Long read mapping 

ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

To identify eccDNA loci by mapping to a reference genome.

### Algorithm overview.
<img width="453" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Long_read_pipeline.png">

### Usage 
Usage in details, click [map-ont](https://github.com/njaupan/ecc_finder/wiki/map-ont)

#### [map-ont](https://github.com/njaupan/ecc_finder/wiki/map-ont)

```
usage: ecc_finder.py map-ont <reference.idx> <query.fq> (option)

```

## Short read mapping 

### Algorithm overview.
<img width="453" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Short_read_pipeline.png">

### Usage 

```
usage: ecc_finder.py map-sr <reference.idx> <query.fq> (option)

```
## Long read assembly 
### Algorithm overview.
<img width="353" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Assembly.png">

### Usage 
[asm-ont](https://github.com/njaupan/ecc_finder/wiki/asm-ont)

```
usage: ecc_finder.py asm-ont <query.fq> (option)

```
## Short read assembly 
### Algorithm overview.
<img width="353" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Assembly.png">

### Usage 

```
usage: ecc_finder.py asm-sr <query.fq> (option)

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
|3  |int   |Reference start on original strand        |
|4  |int   |Circular read number at the locus         |
|5  |int   |Repeat units of all circular reads        |
|6  |int   |Read coverage at the locus                |
|7  |int   |EccDNA sequence length                    |
