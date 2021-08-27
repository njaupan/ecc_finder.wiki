Welcome to the ecc_finder wiki!

Extrachromosomal circular DNA (eccDNA) has been observed in different species for decades, and more and more evidence shows
that this specific type of DNA molecules may play an important role in rapid adaptation. Therefore, characterizing the full landscape of eccDNA has become critical, and there are several protocols for enriching eccDNAs and performing short-read or long-read sequencing. 

However, there is currently no available bioinformatic tool to identify eccDNAs from Nanopore reads. More importantly, the current tools based on Illumina short reads lack an efficient standardized pipeline notably to identify eccDNA originating from repeated loci and cannot be applied to very large genomes. Here we introduce a comprehensive tool to solve both of these two issues. 

ecc_finder works well on eccDNA-seq data (either mobilome-seq, Circle-Seq and CIDER-seq) from Arabidopsis, human, and wheat (with genome sizes ranging from 120 Mb to 17 Gb).

ecc_finder is dedicated to 
1) identify eccDNA from Nanopore reads; 
2) identify eccDNA from from Illumina paried end short reads; 
3) provide bona fide locus boundary of eccDNA-producing loci to investigate the origins of eccDNAs;

Validation 

1) To access ecc_finder accuracy for long read, the confidence score is assigned by tandem repeat pattern from read alignment. Except for satellites, when performing self-alignment, linear reads will not repeat itself while circular reads will be repeated two or more times because it goes through the rolling circle amplification experimentally. Therefore, the circular sequence will have a sub- read alignment in the same direction, and this sub-read alignment will be repeated two or more times on the same boundary. 

2) To access ecc_finder accuracy for short read, the confidence score for the eccDNA locus is assigned to the bona fide locus with an even distribution of split and discordant reads throughout their internal region.

<img width="433" alt="ecc_finder_pipeline" src="https://user-images.githubusercontent.com/8072119/130788739-9d5a5fe8-f971-47c6-926a-8b8e3d1716b4.png">


There are four modes to analyze eccDNA from different biotechnologies

## <a name="Long-read-mapping"></a>[Long-read-mapping](https://github.com/njaupan/ecc_finder/wiki/Long-read-mapping)

Algorithm and usage in details, please see the [Long-read-mapping](https://github.com/njaupan/ecc_finder/wiki/Long-read-mapping)

## <a name="Long-read-mapping"></a>Short-read-mapping

Algorithm and usage in details, please see the [Short-read-mapping](https://github.com/njaupan/ecc_finder/wiki/Short-read-mapping)

## <a name="Long-read-mapping"></a>Long-read-assembly

Algorithm and usage in details, please see the [Long-read-assembly](https://github.com/njaupan/ecc_finder/wiki/Long-read-assembly)

## <a name="Long-read-mapping"></a>Short-read-assembly

Algorithm and usage in details, please see the [Short-read-assembly](https://github.com/njaupan/ecc_finder/wiki/Short-read-assembly)
