```
├── 01_preprocessing
│   ├── correction_canu
│   │   ├── correction
│   │   │   └── durioz.loadCorrectedReads.log
│   │   ├── durioz.correctedReads.fasta.gz
│   │   ├── durioz.report
│   │   ├── durioz.trimmedReads.fasta.gz
│   │   └── trimming
│   │       └── 3-overlapbasedtrimming
│   │           ├── durioz.1.trimReads.stats
│   │           └── durioz.2.splitReads.stats
│   ├── illumina-bwa
│   │   ├── SRR6058604-aln-sorted.bam
│   │   └── SRR6058604-aln-sorted.bam.bai
│   ├── illumina-fastqc
│   │   ├── SRR6058604_scaffold_10.1P_fastqc
│   │   │   └── summary.txt
│   │   └── SRR6058604_scaffold_10.2P_fastqc
│   │       └── summary.txt
│   └── pacbio-fastqc
│       └── SRR6037732_scaffold_10_fastqc
│           └── summary.txt
├── 02_genome_assembly
│   ├── canu_assembly
│   │   ├── durioz.contigs.fasta
│   │   └── durioz.report
│   ├── pilon_assembly
│   │   ├── durioz.pilon.changes
│   │   └── durioz.pilon.fasta
│   ├── quast_evaluation
│   ├── rna_star
│   │   ├── Genome
│   │   ├── SAindex
│   │   ├── SRR6040092-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6040093-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6040094-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6040096-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6040097-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6156066-star.Aligned.sortedByCoord.out.bam
│   │   ├── SRR6156067-star.Aligned.sortedByCoord.out.bam
│   │   └── SRR6156069-star.Aligned.sortedByCoord.out.bam
│   └── rna_trinity
│       └── Concat-Trinity-GG.fasta
├── 03_annotations
│   ├── maker_bopts.ctl
│   ├── maker_evm.ctl
│   ├── maker_exe.ctl
│   ├── maker_opts.ctl
│   ├── counts-htseq
│   ├── deseq2
│   └── run-maker.sh
├── data
│   ├── NSDW01000010.1.fasta
│   ├── raw_data
│   │   ├── illumina_data -> /proj/g2020008/5_Tean_Teh_2017/illumina_data
│   │   ├── pacbio_data -> /proj/g2020008/5_Tean_Teh_2017/pacbio_data
│   │   └── transcriptome -> /proj/g2020008/5_Tean_Teh_2017/transcriptome
│   ├── uniprot-_durio+zibethinus_.fasta
│   ├── uniprot-_durio+zibethinus_.fasta.phr
│   ├── uniprot-_durio+zibethinus_.fasta.pin
│   └── uniprot-_durio+zibethinus_.fasta.psq
└── scripts
    ├── annot-htseq.sh
    ├── htseq2deseq.sh
    ├── illumina-bwa.sh
    ├── mum-eval.sh
    ├── pacbio-canu.sh
    ├── quast-eval.sh
    ├── reads-qc.sh
    ├── rerun-pilon.sh
    ├── rna-assembly_2.sh
    ├── rna-assembly.sh
    └── rna-index-star.sh
```