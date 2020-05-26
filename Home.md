# Genome Analysis, VT2020
Genome Analysis, VT2020 project course at Uppsala University. Bioinformatics, MSc. The aims of this course is to utilize available bioinformatic tools and cloud resources to answer a scientific question that will require computationally heavy analyses. This project will be based on a [paper](https://www.nature.com/articles/ng.3972) about the draft genome of the tropical fruit durian (*Durio zibethinus*).

## Introduction
*Durio zibethinus*, other known as Durian, is a fruit indigenous to South East Asia and bears a dense nutrient profile of impressive vitamins and mineral contents, amongst other consitutients. This species, amongst other 30 subsumed species of the genus, is the most commonly appearing and consumed in SEA. It has a very distinct aroma and some might even describe it to be a combination of rotten onions and turpentine garnished with a gym sock. Separately, it is a lipid-rich fruit which describes its creamy texture and ability to taste like ice cream once stored in the freezer for an adequate time. The anatomy of a Durian interestingly resembles the spikey-ness of a hedgehog and the flesh of the fruit resembling a washboard stomach at its prime. Durian is most pungent when it has ripen and its at this point the shell becomes less rigid so it can be easier to be broken and consumed.

In the selected paper, the authors use various softwares to assemble and describe the major players in the draft genome of the aforementioned fruit. They observed upregulation in sulfur (pungent smell) production in durian fruit arils (fruit flesh), expansions in sulfur-related pathway gene families, and that the complexity of the aroma could potentially be linked to the fruit ripening. 

As durian becomes a more desirable fruit world-wide and its production is scaled globally, it would be imperative to draw focus on its contribution to biomass. The husk, locules (rind), and seed contributes to about 60% waste after the arils are harvested and consumed. Based on the available annotation and research performed on this fruit, I would like to find out if there is a functional gene that reduces the size of seeds or reducing the overall contribution to biomass.

## Data, data management, and softwares

### Estimate space required + how data will be organized
*Durio z.* has a total genome length of 715.23 megabases. The PacBio and Illumina SRA records are 27.4Gb and 83.3Gb respectively. As I only have roughly ~9 weeks to complete this project, it would be too tasking to analyze the entire genome thus, I arbitrarily chose contig 10 of the scaffold to analyze. I suspect I will still have to delete files after each step up until completing the analysis; e.g. cleaning out unnecessary data after aligning, assembly, etc. I will make sure I will have a clear + coherent directory tree and naming scheme for all steps and files. The genome information can be found [here](https://www.ncbi.nlm.nih.gov/genome/?term=Durio+zibethinus) and the RefSeq ftp page can be found using through the accession number ([GCF_002303985.1](https://www.ncbi.nlm.nih.gov/assembly/GCF_002303985.1/)).

<details>
  <summary>Transcriptomic data</summary>
  
  | Species | SRA record | Location of Extraction |
  | --- | --- | --- |
  | *Durio z.* Musang King | SRR6040092 | leaf |
  | *Durio z.* Musang King | SRR6040093 | root |
  | *Durio z.* Musang King | SRR6040094 | aril 2 |
  | *Durio z.* Musang King | SRR6040096 | stem |
  | *Durio z.* Musang King | SRR6040097 | aril 3 |
  | *Durio z.* Monthong | SRR6156066 | aril 2 |
  | *Durio z.* Monthong | SRR6156067 | aril 3 |
  | *Durio z.* Monthong | SRR6156069 | aril 1 |
</details>


<details>
  <summary>Softwares Used</summary>
  
  | Software | Analysis | Version | Run time with 4 cores |
  | --- | --- | --- | --- |
  | Canu | Long-read assembly | v2.0 | ~10h |
  | Pilon | Improve draft assembly by using short-reads (Illumina) | v1.22 | ~45 mins |
  | Trinity | Transcriptome assembly | v2.9.1 | ~5h 30 mins |
  | QUAST | Assembly Evaluation | v4.5.4 | ~30 mins |
  | MUMmer | Assembly Evaluation | v4.0.0beta2 | ~2h |
  | Maker2 | Annotation | v3.01.1-beta | ~24h |
  | BWA, STAR, Samtools | Aligners/Mappers | v0.7.17, v2.7.2b, v1.10 | ~2h |
  | HTseq | Read counting | v0.9.1 | ~1h |
  | Deseq2 | Differential Analysis | v1.28.1 | --- |
  | IGV | Genome visualizer | --- | --- |

</details>

## Methods

**Quality Check.** I used [FastQC](https://www.bioinformatics.babraham.ac.uk/projects/fastqc/) to assess the quality of my PacBio + Illumina reads. After running the program on them, it seems they satisfy the metrics as reliable data to use for further analysis (see Table 1a,b). Yay!

**Genome Assembly.** The genome of Durio z. is a whopping size of [715.23 Mb](https://www.ncbi.nlm.nih.gov/genome/?term=txid66656[orgn]) and would take too long to analyze in its entirety. Thus, I have taken [scaffold 10](https://www.ncbi.nlm.nih.gov/Traces/wgs/NSDW01?display=contigs) as a starting point for my analysis. This scaffold has 24,162,007 bases.
1. Assemble PacBio reads with [Canu](https://canu.readthedocs.io/en/latest/quick-start.html). Canu performs the correction and trimming step in addition to the assembly. The options used can be seen in the pacbio-canu.sh bash script.
2. Correct step 1 with Illumina reads using [Pilon](https://github.com/broadinstitute/pilon/wiki). The preprocessing steps to this entails using [bwa mem](http://bio-bwa.sourceforge.net/bwa.shtml) to align both the Canu produced assembly and paired Illumina reads. After the bwa step, which produced a SAM (sequence alignment map) file, I used [samtools](http://www.htslib.org/doc/samtools.html) to generate a binary version of the alignment map. The options used can be seen in the illumina-bwa.sh bash script.

**Assembly Evaluation.** I used QUAST to evaluate the corrected genome assembly produced by Pilon and used scaffold's 10 assembly as reference. The results show that the GC content is a bit higher than in the reference but it is not alarming (Table 2). There are two peaks in the reference where my assembly shows just one but their standard deviation is the same.

For an extra layer of evaluation, I used [MUMMER](http://mummer.sourceforge.net/manual/) to generate additional plots that may help me better understand the genome assemblies. The gap of about 4 Mbp in both Figures 1a and 1b tells me that there were probably some highly repetitive regions that the threw the assembler off and misplaced them which consequently produced a large gap between contigs. 

**Transcriptome Assembly.** As the above data shows, I have a total of 8 RNA-seq FASTQ files that correspond to my scaffold 10. Unfortunately, I only had 32GB of storage to work with and therefore couldn't possibly perform de novo assembly to output one concatenated assembly file. I took the following steps to assemble each 8 of them:
1. I indexed the Pilon assembly using [STAR](https://github.com/alexdobin/STAR) and the parameters could be found in rna-index-star.sh bash script.
```--runThreadN 8 \
    --runMode genomeGenerate \
    --genomeDir $dir/rna_star \
    --genomeSAindexNbases 12 \
    --genomeFastaFiles $dir/pilon_assembly/*.fasta 
```
2. From the indexed genome, I traversed through the 8 FASTQ files with STAR to produce respective BAM files.
3. Taking each BAM file, I used [Trinity's](https://github.com/trinityrnaseq/trinityrnaseq/wiki) guided genome option to perform de novo rna-seq assembly. This produced 8 assembly files in FASTA format.

EDIT: I have manually concatenated all Trinity output files using this one-liner:
```
ls | grep -Eo '\bSRR[0-9]{7}' | uniq | while read line; do cat $line*.fasta | sed -E "s/ len/_$line len/" ; done > Concat-Trinity-GG.fasta
```

**Annotation.** I used [Maker2](http://weatherby.genetics.utah.edu/MAKER/wiki/index.php/MAKER_Tutorial_for_WGS_Assembly_and_Annotation_Winter_School_2018) to perform de novo transcriptome assembly. In the second round of Maker2, I used the .gff output of the first run, a fasta file of 126 proteins from UniProt as protein homology evidence, and a trained SNAP HMM file. The files can be found [here](https://github.com/projectoriented/genome-analysis/tree/master/analyses/03_annotations).

**Differential Expression** Upon completion of the annotation step, I called two of Maker's script to convert the output files into a GFF file and a protein fasta file; e.g. `gff3_merge -d durioz.pilon_master_datastore_index.log` and `fasta_merge -d durioz.pilon_master_datastore_index.log`. I used the former file as input and BAM files from my STAR output for `htseq-count` found in the package [HTSeq](https://htseq.readthedocs.io/en/release_0.11.1/count.html). This counts how many reads map to each feature when given a file with aligned sequencing reads and a list of genomic features. I wrote a small script to convert the output into a table that could be readable by [DESeq2](http://bioconductor.org/packages/devel/bioc/vignettes/DESeq2/inst/doc/DESeq2.html), an R package. DESeq has a function that parses output from HTSeq but as I'm unfamiliar with it, I decided to make a table where the rows are features and the columns are replicates/samples and each element is a count produced by HTSeq. 

I ran several analyses in DESeq in addition to the differential expression analysis and produced multiple plots that could be found [here](https://github.com/projectoriented/genome-analysis/tree/master/analyses/03_annotations/deseq2) or below in Results from Figure 2 - 6.
## Results

<details>
  <summary>Table 1a: Illumina paired reads</summary> 

```
PASS	Basic Statistics
PASS	Per base sequence quality
PASS	Per sequence quality scores
WARN	Per base sequence content
WARN	Per sequence GC content
PASS	Per base N content
WARN	Sequence Length Distribution
PASS	Sequence Duplication Levels
PASS	Overrepresented sequences
PASS	Adapter Content
```
</details>

<details>
  <summary>Table 1b: PacBio reads</summary> 

```
PASS	Basic Statistics
FAIL	Per base sequence quality
FAIL	Per sequence quality scores
WARN	Per base sequence content
WARN	Per sequence GC content
PASS	Per base N content
WARN	Sequence Length Distribution
PASS	Sequence Duplication Levels
PASS	Overrepresented sequences
PASS	Adapter Content
```
</details>

<details>
  <summary>Table 2: Genome assembly evaluation with QUAST. Aligned to "NSDW01000010.1" of size 24162007 bp with 1 fragment and 33.51 % G+C</summary> 

| Genome statistics | durioz.pilon |
| --- | --- |
| Genome fraction (%) | 85.862 | 
| Duplication ratio | 1.208 | 
| Largest alignment | 2720121 | 
| Total aligned length | 25048671 | 
| NGA50  | 281398 | 
| LGA50  | 19 | 
| **Misassemblies** | --- | 
| # misassemblies | 168 | 
| Misassembled contigs length | 18564751 | 
| **Mismatches**    |  --- | 
| # mismatches per 100 kbp | 324.72 | 
| # indels per 100 kbp | 118.16 | 
| # N's per 100 kbp | 0 | 
| **Statistics without reference** | --- | 
| # contigs   | 756 | 
| Largest contig | 3001067 | 
| Total length | 29794825 | 
| Total length (>= 1000 bp) | 29794825 | 
| Total length (>= 10000 bp) | 28058760 | 
| Total length (>= 50000 bp) | 19856769 | 

</details>

<details>
  <summary>Figures</summary> 

Figure 1a. Canu assembly with mummerplot. The y-axis are the features aligned to the position in the reference genome assembly (scaffold 10).  
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/02_genome_assembly/mummer-evaluation/nucmer-canu_assembly.png|alt=canu-evaluation]]

Figure 1b. Pilon assembly with mummerplot. The y-axis are the features aligned to the position in the reference genome assembly (scaffold 10).
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/02_genome_assembly/mummer-evaluation/nucmer-pilon_assembly.png|alt=pilon-evaluation]]

Figure 2. MA-plot produced by DESeq2. It shows the log2 fold changes attributable to a given variable over the mean of normalized counts for all the samples in the DESeqDataSet.

[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/ma-plot.png|alt=ma-plot]]


Figure 3. Variance of transformed data across samples.
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/counts-hexplot.png|alt=hex-sd]]

Figure 4. A heatmap of the count matrix.
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/counts-heatmap.png|alt=counts-heatmap]]

Figure 5. A pca-plot that clusters the count matrix.
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/cluster-pca.png|alt=cluster-pca]]

Figure 6. A scatterplot of raw counts across the 8 samples.
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/raw-counts.png|alt=raw-counts]]


Figure 7. Volcano plot of the significant features.
[[https://github.com/projectoriented/genome-analysis/blob/master/analyses/03_annotations/deseq2/volcano.png|alt=volcano]]
</details>

## Discussion
**Preface:** I began the project with the expectation that I would uncover functional genes relating to the production of non-fruit organs: husk, seed, and the rind. As this is my first "complete" genome analysis project, I didn't have the slightest clue how I'd get to my goal but hope for the best in following the provided student manual and referencing the paper's methods/results as an anchor to quality check my own work. This project is more about hindsight learning by trial and error than the actual purpose of my project. Lastly, I could not analyze the entire genome but only one contig of 24Mbp and so it would be incredibly hard for me to locate the non-fruit organs I set out to search for, thus further derailing me from the real goal of my project.

**Assembly Evaluation.** On the bright side, I had a good basis for the project in terms of raw data. I had PacBio and Illumina reads for the genome and multiple replicates for the transcriptome reads- or at least Table 1a and b says so. I am a bit wary about the plot generated by mummer showing the near 4 Mpb gap in the genome assembly but this is also reflected in the table from QUAST as only ~85% of my assembly is aligned to the reference. I think this could be either a parameter in assembly problem or there appears to be an insertion/deletion in the reference. As this is the only data I had, I persisted and thought it wasn't that big of a deal. In hindsight, I should have made the parameters in the assembly run a bit more sensitive to gaps and repetitious regions. 

**Differential Expression.** It seems I have low expression counts across the samples and this can be seen in Figure 6. I suspect this has something to do with using a small protein database of 126 sequences found in Durio z. that I obtained them from UniProt. I probably would have a wider and varied spectrum of genes mapped to the reads if I used used a database of proteomes found in homologous species, cacao and cotton, like the authors in the paper. Regardless, the results served some insight and not completely in vain because the replicates cluster together as they're supposed to in Figure 5 with the exception of aril 2 in Durio z. Monthong. When looking at Figure 3, the highest counts are within 0 standard deviations from one another and the small counts are highly deviated- as we expect. The highly expressed are the arils, as shown in Figure 4. The heatplot shows something very interesting, the arils in addition to non-fruit organs maintain a relatively high expression level and I suspect the genes in these replicates are co-dependent.

Though, I was not able to find the functional genes relating to non-fruit organ production because I probably can't when working within a constrained part of the whole genome and that probably the non-fruit organs I'm interested aren't sequenced/included in the RNA-seq data. However, my results show that the assembly I was working with is quite reliable as expression counts in arils and non-fruit organs show similar expression patterns, respectively. If I had more time, I would definitely higher the sensitivity in the assembly part and revamp the annotation part.