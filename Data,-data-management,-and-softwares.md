### Estimate space required + how data will be organized
*Durio z.* has a total genome length of 715.23 megabases. The PacBio and Illumina SRA records are 27.4Gb and 83.3Gb respectively. I suspect I will have to delete files after each step up until completing assembly; e.g. delete after aligning, and assembly. I will make sure I will have a clear + coherent directory tree and naming scheme for all steps and files.

<details>
  <summary>Transcriptomic data</summary>
  
  | Species | SRA record | Location of Extraction |
  | --- | --- | --- |
  | *Durio z.* Musang King | SRR6040092 | leaf |
  | *Durio z.* Musang King | SRR6040093 | root |
  | *Durio z.* Musang King | SRR6040094 | aril 2 |
  | *Durio z.* Musang King | SRR6040096 | stem |
  | *Durio z.* Musang King | SRR6040097 | aril 3 |
  | *Durio z.* Monthong | SRR6156066 | aril 2|
  | *Durio z.* Monthong | SRR6156067 | aril 3|
  | *Durio z.* Monthong | SRR6156069 | aril 1|
</details>

| Type of Data | Source | Details |
| --- | --- | --- |
| Annotation for *Durio Zibethinus* | NCBI Genome | [GCF_002303985.1](https://www.ncbi.nlm.nih.gov/assembly/GCF_002303985.1/) |

| Software | Analysis |
| --- | --- |
| Canu | Long-read assembly |
| Pilon | Improve draft assembly |
| Trinity | RNA-seq assembly |
| Maker2 | Annotation |
| BWA, STAR, Samtools | Aligner |
| HTseq, Deseq2 | Differential Analysis |
