* [Consensus calling via vcf2fq](#wiki-consensus-calling-via-vcf2fq)

### Consensus calling via vcf2fq 
samtools mpileup -uf ref.fa aln.bam  | bcftools call -c | vcfutils.pl vcf2fq > cns.fq
