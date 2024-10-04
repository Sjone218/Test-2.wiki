Welcome to the Test-2 wiki!

EPP622 2024 Test2

# A. Quality Control {fastqc}

Use these 4 datasets from the Solenopsis invicta study we used in class labs. They can be found in:

`ls /pickett_sphinx/teaching/EPP622_2024/test2/raw_data`

 * SRR6922141

* SRR6922185

* SRR6922187

* SRR6922236

 Go to personal folder in the analyses directory within the EPP 622 course directory:
`cd /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218`

**1. Create a new directory in the ‘analysis’ directory to run fastqc for this test:**

`mkdir Test2_fastqc`
`cd Test2_fastqc`

Create a soft link to the raw data:
`ln -s ../../../raw_data/solenopsis_invicta/SRR6922141.fastq .`
     
In this case I used the following loop to soft link all 4 subsets:

`for file in /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*.fastq; do`
    `ln -s "$file" /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_fastqc/`
`done`

**2. Load fastqc and run it:**

`spack load fastqc`
`fastqc SRR6922141.fastq`

In this case I used the following loop to run fastqc on all .fastq files:

`for file in *.fastq; do`
    `fastqc "$file" -o /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_fastqc/`
`done`

**3. Viewing files. Copy to a folder to easily find and open the html link**

`scp sjone218@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_fastqc/\*html .`

# B. Trimming {Skewer}
[Skewer] is a fast and accurate adapter trimmer for next-generation sequencing paired-end reads. It has several features such as detecting and removing adapter sequences, trimming sequences based on phred quality scores etc.

**1. create folder for trimmed sequences**

`cd /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218`
`mkdir Test2_skewer`
`cd Test2_skewer`

Soft link data using loop : 

`for file in /pickett_sphinx/teaching/EPP622_2024/test2/raw_data/*.fastq; do`
    `ln -s "$file" /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_skewer/`
`done`

**2. Run skewer for each subset (or use a loop)**

`/sphinx_local/software/skewer/skewer \`
    `-t 2 \`
    `-l 95 \`
    `-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \`
    `-Q 30 SRR6922236_1.fastq \`
    `-o SRR6922236_1.fastq`

`/sphinx_local/software/skewer/skewer \`
    `-t 2 \`
    `-l 95 \`
    `-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \`
    `-Q 30 SRR6922187_1.fastq \`
    `-o SRR6922187_1.fastq`

`/sphinx_local/software/skewer/skewer \`
    `-t 2 \`
    `-l 95 \`
    `-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \`
    `-Q 30 SRR6922185_1.fastq \`
    `-o SRR6922185_1.fastq`

`/sphinx_local/software/skewer/skewer \`
    `-t 2 \`
    `-l 95 \`
    `-x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG \`
    `-Q 30 SRR6922141_1.fastq \`
    `-o SRR6922141_1.fastq`

**3. Run Fastqc on trimmed files**

`for file in *.fastq; do`
    `fastqc "$file" -o /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_skewer/`
`done`

**4. Viewing files. Copy to a folder to easily find and open the html link**

`scp sjone218@sphinx.ag.utk.edu:/pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_skewer/\*html .`

# C. read mapping

**1. change into your personal directory and make a new directory titled 3_bwa**

`cd /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218`
`mkdir 3_bwa`
`cd 3_bwa`

link the S. invicta genome and index files to our working directories 

`mkdir solenopsis_genome_index`
`cd solenopsis_genome_index`
`ln -s ../../../../raw_data/genome/solenopsis_invicta_genome.fa.gz* .`

Reference genome found: `ls /pickett_sphinx/teaching/EPP622_2024/raw_data/genome`

change to 3_bwa directory and symbolically link trimmed fastq files
`cd ../`
`ln -s ../2_skewer/<your_assigned_read_set>-trimmed.fastq .`
 
Loop: 
`for file in /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/Test2_skewer/*.fastq; do`
    `ln -s "$file" /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/3_bwa`
`done`

**2. load bwa and samtools using spack. The output of your bwa run is a SAM file and we will need to convert it to a BAM file.**

`spack load bwa`
`spack load samtools@1.15.1`

`bwa mem -t 3 \`
`solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \`
`SRR6922141_1.fastq-trimmed.fastq \`
`| samtools sort -@ 3 -m 4G \`
`-o SRR6922141_sorted.bam `

`bwa mem -t 3 \`
`solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \`
`SRR6922185_1.fastq-trimmed.fastq \`
`| samtools sort -@ 3 -m 4G \`
`-o SRR6922185_sorted.bam` 

`bwa mem -t 3 \`
`solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \`
`SRR6922187_1.fastq-trimmed.fastq \`
`| samtools sort -@ 3 -m 4G \`
`-o SRR6922187_sorted.bam `

`bwa mem -t 3 \`
`solenopsis_genome_index/solenopsis_invicta_genome.fa.gz \`
`SRR6922236_1.fastq-trimmed.fastq \`
`| samtools sort -@ 3 -m 4G \`
`-o SRR6922236_sorted.bam` 

**3. Extract stats from your sorted.bam file using samtools flagstat and output to a separate file.**

`samtools flagstat SRR6922236_sorted.bam > SRR6922236_sorted.bam.stats`
`samtools flagstat SRR6922187_sorted.bam > SRR6922187_sorted.bam.stats`
`samtools flagstat SRR6922185_sorted.bam > SRR6922185_sorted.bam.stats`
`samtools flagstat SRR6922141_sorted.bam > SRR6922141_sorted.bam.stats`

**4. Open up your sorted.stats file using cat to view various statistics.**

`cat SRR6922236_sorted.bam.stats`
total reads = 922747

`cat SRR6922187_sorted.bam.stats`
total reads = 986550

`cat SRR6922185_sorted.bam.stats`
total reads = 1225387

`cat SRR6922141_sorted.bam.stats`
total reads = 1051908

`spack load bc%gcc@8.4.1`
`echo $(cat SRR6922236_1.fastq-trimmed.fastq | wc -l)/4 | bc`
=928913
`spack load bc%gcc@8.4.1`
`echo $(cat SRR6922187_1.fastq-trimmed.fastq | wc -l)/4 | bc`
=993372
`spack load bc%gcc@8.4.1`
`echo $(cat SRR6922185_1.fastq-trimmed.fastq | wc -l)/4 | bc`
=1254903
`spack load bc%gcc@8.4.1`
`echo $(cat SRR6922141_1.fastq-trimmed.fastq | wc -l)/4 | bc`
=1068311

% reads mapped = (total # of reads mapped from flagstat)/(total number of reads from bc command) * 100

# D. adding read groups
Read group data is metadata that gives more context to the alignments for downstream tools so they can do things like distinguish samples and detect errors.

**1. add read group (RG) information to perform our downstream analysis**

`cd /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/3_bwa`
`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`AddOrReplaceReadGroups \`
	`--INPUT SRR6922236_sorted.bam \`
	`--OUTPUT SRR6922236_sorted.RG.bam \`
	`--RGSM SRR6922236 \`
	`--RGLB SRR6922236 \`
	`--RGPL ILLUMINA \`
	`--RGPU SRR6922236`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`AddOrReplaceReadGroups \`
	`--INPUT SRR6922185_sorted.bam \`
	`--OUTPUT SRR6922185_sorted.RG.bam \`
	`--RGSM SRR6922185 \`
	`--RGLB SRR6922185 \`
	`--RGPL ILLUMINA \`
	`--RGPU SRR6922185`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`AddOrReplaceReadGroups \`
	`--INPUT SRR6922187_sorted.bam \`
	`--OUTPUT SRR6922187_sorted.RG.bam \`
	`--RGSM SRR6922187 \`
	`--RGLB SRR6922187 \`
	`--RGPL ILLUMINA \`
	`--RGPU SRR6922187`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`AddOrReplaceReadGroups \`
	`--INPUT SRR6922141_sorted.bam \`
	`--OUTPUT SRR6922141_sorted.RG.bam \`
	`--RGSM SRR6922141 \`
	`--RGLB SRR6922141 \`
	`--RGPL ILLUMINA \`
	`--RGPU SRR6922141`

**2. create an index with samtools index**

`spack load samtools@1.15.1`
`samtools index SRR6922141_sorted.RG.bam`

`spack load samtools@1.15.1`
`samtools index SRR6922187_sorted.RG.bam`

`spack load samtools@1.15.1`
`samtools index SRR6922185_sorted.RG.bam`

`spack load samtools@1.15.1`
`samtools index SRR6922236_sorted.RG.bam`

# E. calling variants per sample using GATK HaplotypeCaller

**1. Make a new folder to create symlinks to the files we're going to use.**

`mkdir 4_gatk`
`cd 4_gatk`

link the sorted RG BAM and its index
`ln -s $(readlink -e /pickett_sphinx/teaching/EPP622_2024/analyses/sjone218/3_bwa/*_sorted.RG.*) ./` 

`2. Variant calling on a single sample`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`--java-options "-Xmx4G" \`
	`HaplotypeCaller \`
	`-R solenopsis_invicta_genome.fa.gz \`
	`-I SRR6922141_sorted.RG.bam \`
	`-O SRR6922141_NC_052664.1.vcf \`
	`-bamout SRR6922141_sorted_NC_052664.1.RG.realigned.bam \`
	`-L NC_052664.1`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`--java-options "-Xmx4G" \`
	`HaplotypeCaller \`
	`-R solenopsis_invicta_genome.fa.gz \`
	`-I SRR6922185_sorted.RG.bam \`
	`-O SRR6922185_NC_052664.1.vcf \`
	`-bamout SRR6922141_sorted_NC_052664.1.RG.realigned.bam \`
	`-L NC_052664.1`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`--java-options "-Xmx4G" \`
	`HaplotypeCaller \`
	`-R solenopsis_invicta_genome.fa.gz \`
	`-I SRR6922187_sorted.RG.bam \`
	`-O SRR6922187_NC_052664.1.vcf \`
	`-bamout SRR6922141_sorted_NC_052664.1.RG.realigned.bam \`
	`-L NC_052664.1`

`/pickett_shared/software/gatk-4.2.6.1/gatk \`
	`--java-options "-Xmx4G" \`
	`HaplotypeCaller \`
	`-R solenopsis_invicta_genome.fa.gz \`
	`-I SRR6922236_sorted.RG.bam \`
	`-O SRR6922236_NC_052664.1.vcf \`
	`-bamout SRR6922141_sorted_NC_052664.1.RG.realigned.bam \`
	`-L NC_052664.1`

Use bcftools to see how many SNPs we got. 

`spack load bcftools`

`bcftools view -v snps SRR6922141_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v snps SRR6922187_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v snps SRR6922185_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v snps SRR6922236_NC_052664.1.vcf | grep -v "^#" | wc -l`

Count the number of indels

`bcftools view -v indels SRR6922141_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v indels SRR6922185_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v indels SRR6922187_NC_052664.1.vcf | grep -v "^#" | wc -l`
`bcftools view -v indels SRR6922236_NC_052664.1.vcf | grep -v "^#" | wc -l`


`tar -hczf igv_files.tar.gz solenopsis_invicta_genome.* SRR6922141_sorted* SRR6922141_NC_052664.1.vcf`

`readlink -e ./igv_files.tar.gz`

View in Online IGV App.

