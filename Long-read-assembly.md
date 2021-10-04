ecc_finder Version: [v1.0.0](https://github.com/njaupan/ecc_finder/tag/v1.0.0)

ecc_finder identifies eccDNA loci using short and long reads.

## Long read assembly 

<img width="353" alt="Long read pipeline algorithm overview" src="https://github.com/njaupan/ecc_finder/blob/main/log/Long_read_assembly.png">

### Usage 

```
usage: python ecc_finder.py asm-ont <query.fq> (option)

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
