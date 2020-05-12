`├── 01_preprocessing`
`│   ├── correction_canu`
`│   │   ├── correction`
`│   │   │   └── durioz.loadCorrectedReads.log`
`│   │   ├── durioz.correctedReads.fasta.gz`
`│   │   ├── durioz.report`
`│   │   ├── durioz.trimmedReads.fasta.gz`
`│   │   └── trimming`
`│   │       └── 3-overlapbasedtrimming`
`│   │           ├── durioz.1.trimReads.stats`
`│   │           └── durioz.2.splitReads.stats`
`│   ├── illumina-bwa`
`│   │   ├── SRR6058604-aln-sorted.bam`
`│   │   └── SRR6058604-aln-sorted.bam.bai`
`│   ├── illumina-fastqc`
`│   │   ├── SRR6058604_scaffold_10.1P_fastqc`
`│   │   │   └── summary.txt`
`│   │   └── SRR6058604_scaffold_10.2P_fastqc`
`│   │       └── summary.txt`
`│   └── pacbio-fastqc`
`│       └── SRR6037732_scaffold_10_fastqc`
`│           └── summary.txt`
`├── 02_genome_assembly`
`│   ├── canu_assembly`
`│   │   ├── durioz.contigs.fasta`
`│   │   ├── durioz.contigs.fasta.amb`
`│   │   ├── durioz.contigs.fasta.ann`
`│   │   ├── durioz.contigs.fasta.bwt`
`│   │   ├── durioz.contigs.fasta.pac`
`│   │   ├── durioz.contigs.fasta.sa`
`│   │   ├── durioz.contigs.layout.readToTig`
`│   │   ├── durioz.contigs.layout.tigInfo`
`│   │   ├── durioz.report`
`│   │   ├── durioz.unassembled.fasta`
`│   │   ├── durioz.unitigs.bed`
`│   │   ├── durioz.unitigs.fasta`
`│   │   ├── durioz.unitigs.gfa`
`│   │   ├── durioz.unitigs.layout.readToTig`
`│   │   └── durioz.unitigs.layout.tigInfo`
`│   ├── pilon_assembly`
`│   │   ├── durioz.pilon.changes`
`│   │   └── durioz.pilon.fasta`
`│   ├── quast_evaluation`
`│   ├── rna_star`
`│   │   ├── chrLength.txt`
`│   │   ├── chrNameLength.txt`
`│   │   ├── chrName.txt`
`│   │   ├── chrStart.txt`
`│   │   ├── Genome`
`│   │   ├── genomeParameters.txt`
`│   │   ├── SA`
`│   │   ├── SAindex`
`│   │   ├── SRR6040092-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6040092-star.SJ.out.tab`
`│   │   ├── SRR6040093-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6040093-star.SJ.out.tab`
`│   │   ├── SRR6040094-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6040094-star.SJ.out.tab`
`│   │   ├── SRR6040096-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6040096-star.SJ.out.tab`
`│   │   ├── SRR6040097-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6040097-star.SJ.out.tab`
`│   │   ├── SRR6156066-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6156066-star.SJ.out.tab`
`│   │   ├── SRR6156067-star.Aligned.sortedByCoord.out.bam`
`│   │   ├── SRR6156067-star.SJ.out.tab`
`│   │   ├── SRR6156069-star.Aligned.sortedByCoord.out.bam`
`│   │   └── SRR6156069-star.SJ.out.tab`
`│   └── rna_trinity`
`│       ├── SRR6040092-Trinity-GG.fasta`
`│       ├── SRR6040092-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6040093-Trinity-GG.fasta`
`│       ├── SRR6040093-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6040094-Trinity-GG.fasta`
`│       ├── SRR6040094-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6040096-Trinity-GG.fasta`
`│       ├── SRR6040096-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6040097-Trinity-GG.fasta`
`│       ├── SRR6040097-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6156066-Trinity-GG.fasta`
`│       ├── SRR6156066-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6156067-Trinity-GG.fasta`
`│       ├── SRR6156067-Trinity-GG.fasta.gene_trans_map`
`│       ├── SRR6156069-Trinity-GG.fasta`
`│       └── SRR6156069-Trinity-GG.fasta.gene_trans_map`
`├── 03_annotations`
`│   ├── maker_bopts.ctl`
`│   ├── maker_evm.ctl`
`│   ├── maker_exe.ctl`
`│   ├── maker_opts.ctl`
`│   └── run-maker.sh`
`├── data`
`│   ├── NSDW01000010.1.fasta`
`│   ├── raw_data`
`│   │   ├── illumina_data -> /proj/g2020008/5_Tean_Teh_2017/illumina_data`
`│   │   ├── pacbio_data -> /proj/g2020008/5_Tean_Teh_2017/pacbio_data`
`│   │   └── transcriptome -> /proj/g2020008/5_Tean_Teh_2017/transcriptome`
`│   └── uniprot-durio+zibethinus.fasta`
`└── scripts`
    `├── dna-assembly-eval.sh`
    `├── illumina-bwa.sh`
    `├── pacbio-canu.sh`
    `├── reads-qc.sh`
    `├── rna-assembly.sh`
    `└── rna-index-star.sh`