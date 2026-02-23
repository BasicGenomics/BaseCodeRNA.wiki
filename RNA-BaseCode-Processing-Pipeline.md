# Introduction
The BaseCode Processing Pipeline will process your RNA BaseCode sample from unmapped reads (FASTQ file format) from a compatible sequencer (e.g. DNBSEQ-G99, DNBSEQ-G400) to BaseCode Synthetic Long Reads.
The FASTQ files obtained from the sequencer are used as input to the BaseCode Processing Pipeline.
The BaseCode Processing Pipeline will produce BaseCode Synthetic Long Reads mapped to the reference genome (BAM file format), quality control metrics related to overall assay quality, and BaseCode synthetic long read reconstruction performance.
The final output of the BaseCode Processing Pipeline can then be used for further downstream analysis (e.g. IsoQuant or SQUANTI).

# Preparation
## System Requirements
Minimum Specifications
CPU: 12 physical cores (e.g. AMD Ryzen 9 5900X, Intel Xeon Silver 4310)
Memory (RAM): 
64 GB DDR4 or DDR5
Storage:
Primary Drive: 1 TB NVMe SSD
Secondary Drive (Optional): 2 TB HDD for additional storage
Operating System:
Linux (e.g., Ubuntu 22.04 LTS or compatible distribution)
Recommended Specifications
CPU: 
24 physical cores
Example: AMD Threadripper PRO 5975WX, Intel Xeon Gold 6338
Memory (RAM): 
128 GB DDR4 or DDR5
Storage:
Primary Drive: 2 TB NVMe Gen4 SSD
Secondary Drive (Optional): 4 TB SSD or HDD (RAID 1 optional for redundancy)
Operating System: 
Linux (e.g., Ubuntu 22.04 LTS or compatible distribution)


